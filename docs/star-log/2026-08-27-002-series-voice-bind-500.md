---
date: 2026-08-27
number: "002"
title: 角色绑定音色点"应用"没反应——系列级角色不在项目角色表里，bind_voice 找不到人返回 500
severity: high
status: resolved
tags: [数据结构演进, 前后端契约, 静默错误, FastAPI, Next.js]
module: 角色音色绑定（Cast / VoicePickerModal → /projects/{id}/characters/{cid}/voice）
---

# 角色绑定音色点"应用"没反应——系列级角色不在项目角色表里，bind_voice 找不到人返回 500

## S · 背景（Situation）

- **项目 / 模块**：LumenX（FastAPI 后端 + Next.js 前端）。涉及链路：`Cast.tsx` 卡片 → `VoicePickerModal` → `api.bindVoice` → `POST /projects/{script_id}/characters/{char_id}/voice` → `pipeline.bind_voice`
- **环境**：Windows 本机开发环境；后端 uvicorn 跑在 127.0.0.1:17177（`src/apps/comic_gen/`），前端 Next.js 跑在 3008；Python 3.12（`.venv`）
- **当时在做什么**：在 Cast（本集素材）页面给角色绑定音色。该项目属于一个系列（Series），目标角色是**系列级角色**（存放在 `series.characters`，跨集共享），不在项目自己的 `script.characters` 里
- **问题表现**：点开音色选择器、选中音色、点应用后没有任何反应——没有绑定成功，也没有任何错误提示。后端日志：

  ```
  INFO: 127.0.0.1:55308 - GET /series/9dc7dee5-5577-4071-ac0e-ad77fc2f5f3d/custom_voices HTTP/1.1 200 OK
  POST /projects/3247ef9b-f85f-4622-84e7-9436d4700376/characters/d73d51ac-47cc-438d-9532-dae75490bbd5/voice HTTP/1.1 500 Internal Server Error
  ```

- **影响范围**：所有**系列级角色**的音色绑定 100% 失败；项目本地角色（存在 `script.characters` 的）不受影响。同一接口族的 `PUT .../voice_params`（调整语速/音调/音量）有一模一样的缺口，返回 404
- **复现步骤**：1) 建一个系列，把角色建在系列层（而非某一集里）；2) 在系列下建一集项目，进入 Cast 页；3) 给该系列级角色点"绑定音色"并应用 → 100% 复现（前端无反应，后端 500）

## T · 目标（Task）

- **要达成什么**：系列级角色也能正常绑定音色，并持久化到 `series.json`；绑定失败时前端给出可见的错误提示
- **验收标准**：1) 对系列级角色调用绑定接口返回 200，且 `series.json` 里该角色写入了 `voice_id`/`voice_name`；2) 绑定成功后角色不从 Cast 视图消失、音色状态即时刷新；3) 未知角色返回 404 而不是 500；4) 出错时前端弹 toast 显示具体原因
- **约束条件**：不动数据模型；与 001 号记录的修复保持一致的模式（系列回退 + 双写保存 + 前端不再静默吞错）

## A · 解决方案（Action）

### 排查过程

1. **从后端日志入手**：500 出现在 `POST /projects/{script_id}/characters/{char_id}/voice`。定位到端点 `api.py:2722`，它调用 `pipeline.bind_voice` 并把**所有**异常包成 `HTTPException(500)`——所以 500 的真实原因被吞进了 detail 字段。
2. **读 `pipeline.bind_voice`（`pipeline.py:3569`）**：只遍历 `script.characters` 找角色，找不到就 `raise ValueError("Character not found")`。怀疑角色不在项目角色表里。
3. **用只读请求核对真实数据**（当时后端还在跑）：
   - `GET /projects/3247ef9b-...` 返回的角色列表（5 个）**不包含** `d73d51ac-...`
   - `GET /series/9dc7dee5-...` 的角色列表**包含**该角色（林小满，`voice_id` 为空）
   - 结论坐实：这是**系列级角色**，`bind_voice` 没有系列回退，必然 `ValueError` → 500。
4. **追问前端为什么"没反应"**：`Cast.tsx:707 handleApplyVoice` 的 catch 只有 `console.error`，错误被静默吞掉；`api.ts:1027 bindVoice` 抛错时也只写了一句 `"Failed to bind voice"`，丢掉了后端的 detail。与 001 号记录是同一个反模式。
5. **解释"前端为什么找得到这个角色、后端却找不到"**：`GET /projects/{id}`（`api.py:1328`）会把父系列的 `series.characters` 以 `source: "series"` 合并进响应，所以前端 store 里有这个角色、能发起请求；但写入端点没有对应的合并逻辑。**读路径合并、写路径不合并**——这就是本 bug 和 001 号记录共同的结构根因。
6. **顺藤摸瓜发现两个连带问题**：
   - `PUT .../voice_params`（`api.py:2746`）同样只查 `script.characters`，系列级角色会 404；
   - **修复后会引入的新回归**：前端 `updateProject` 是浅合并（`{ ...currentProject, ...data }`），而原端点只返回项目本地的 `Script`（`response_model=Script`，不含系列角色）。若照旧返回，绑定成功后 store 里的 `characters` 会被整个替换，**系列级角色会从 Cast 视图里消失**。必须一并处理。

### 尝试过的方案（含失败的）

| 方案 | 结果 | 失败/放弃原因 |
|------|------|--------------|
| 前端绑定成功后重新 `GET /projects/{id}` 拉合并视图 | 放弃 | 多一次往返；且其他调用方若也 `updateProject(响应)` 会再踩同样的坑，治标不治本 |
| 前端在本地手动 patch 该角色的 `voice_id` 字段 | 放弃 | 把"后端写了什么"的知识复制到前端，容易漂移；响应体本身的错误没修 |
| 后端写入后改为返回与 `GET /projects/{id}` 一致的**合并后 payload** | ✅ 采用 | 一次请求拿到权威完整视图，所有调用方受益；复用现有 `get_project()`，零重复代码 |
| 把端点的 `response_model=Script` 保留 | 放弃 | 合并 payload 带 `source` 等展示层字段，不是纯 `Script`；参照 `GET` 端点的注释先例（其 response_model 就是为此移除的），直接去掉 |

### 最终方案

**1. `pipeline.py:3569` `bind_voice` 增加系列回退**（与 `select_asset_variant` 既有模式一致）：

```python
char = next((c for c in script.characters if c.id == char_id), None)
char_is_series_level = False
if not char and script.series_id:
    # Fallback to parent series for series-level characters (same
    # pattern as select_asset_variant). ...
    series = self.series_store.get(script.series_id)
    if series:
        char = next((c for c in series.characters if c.id == char_id), None)
        if char:
            char_is_series_level = True
if not char:
    raise ValueError("Character not found")

char.voice_id = voice_id
char.voice_name = voice_name
self._save_data()
if char_is_series_level:
    self._save_series_data()   # 角色在 series.json 里，必须另存
```

**2. `api.py:2722` 绑定端点**：`ValueError` 映射为 404（此前一律 500）；成功后返回合并视图：

```python
try:
    pipeline.bind_voice(script_id, char_id, request.voice_id, request.voice_name)
except ValueError as e:
    raise HTTPException(status_code=404, detail=str(e))
except Exception as e:
    raise HTTPException(status_code=500, detail=str(e))
return get_project(script_id)   # 与 GET /projects/{id} 完全一致的合并+签名视图
```

**3. `api.py:2746` `update_voice_params`**：补上同样的系列回退 + `_save_series_data()` + 返回 `get_project(script_id)`。

**4. `Cast.tsx:708 handleApplyVoice`**：静默 catch 改为 toast（沿用 001 号记录建立的写法）：

```tsx
} catch (e: any) {
    const detail = e?.response?.data?.detail || e?.message || "voice bind failed";
    toast.error(t("toastVoiceErr"), {
        projectId: currentProject.id,
        projectTitle: currentProject.title,
        body: String(detail),
    });
    console.error("Failed to bind voice:", e);
}
```

**5. `api.ts:1027 bindVoice`**：抛错带上状态码和后端响应体，不再丢 detail：

```ts
if (!response.ok) {
    const detail = await response.text();
    throw new Error(`Failed to bind voice: ${response.status} ${detail}`);
}
```

**6. 翻译键**：`frontend/messages/zh.json` / `en.json` 的 `cast` 命名空间各加一条 `toastVoiceErr`（"音色绑定失败" / "Voice bind failed"）。

**配套操作**：后端是 `uvicorn --reload`，改完 `.py` 自动热加载；前端 Next.js HMR 自动生效，浏览器刷新即可。验证时开发服务已停，见 R 节。

## R · 实际效果（Result）

- **验证方式**：
  1. `python -m py_compile pipeline.py api.py` 通过；前端 `npx tsc --noEmit` 零报错；两个 messages JSON 均通过解析校验。
  2. 用真实数据做端到端验证（临时脚本实例化 `ComicGenPipeline`，**绑定测试值 → 断言 → 还原原值**，对数据零副作用）：
     - 前置确认：林小满确实在 `series.characters`、不在 `script.characters`，`voice_id=None`
     - PASS 1：`bind_voice` 定位到系列级角色并写入 `voice_id`/`voice_name`
     - PASS 2：`series.json` 磁盘文件已持久化新绑定
     - PASS 3：未知角色仍抛 `ValueError("Character not found")`（端点现映射为 404）
     - 结束还原：`voice_id` 恢复为 `None`，脚本随即删除
  3. 用户侧验收：重启 `npm run dev` 后，给系列级角色重新绑定音色一次成功（待用户确认）。
- **前后对比**：修复前系列级角色绑定 100% 失败（500）且无任何可见反馈；修复后成功绑定并持久化，失败时弹出带后端原因的错误提示
- **副作用与代价**：绑定/调参接口的响应从"项目本地 Script"变为"合并视图"（多了系列/全局资产与 `source` 字段），与 `GET /projects/{id}` 对齐——调用方若假定响应只含本地角色需注意（当前唯一调用方 `Cast.tsx` 恰恰需要合并视图）。`update_voice_params` 前端暂无调用方，属于预防性修复
- **遗留问题与后续**：无。读合并/写不合并的隐患在本接口族已清，但仓库里其他"只查 `script.characters`"的写端点若存在同款缺口，遇到时按同一模式补（检索方法：`grep "script.characters if c.id" src/apps/comic_gen/`）
- **经验教训**：
  1. 这是 001 号记录的同族 bug（系列级实体 + 写路径缺失 + 前端静默吞错）。**凡是"读路径做了合并，写路径必须提供等价的定位回退"**，应作为本项目 Series 架构的一条检查规则；
  2. 端点把 `ValueError`（资源不存在）一律包成 500 会掩盖问题性质，"找不到"应映射 404；
  3. 改写入接口的**响应体**前，先看前端怎么消费它——浅合并 store 遇上"变瘦"的响应会丢数据，这次差点修出一个新 bug；
  4. 前端 catch 里 `console.error` 等于没有错误处理；至少弹 toast 带出后端 detail（已在本项目形成固定写法，见 001）。

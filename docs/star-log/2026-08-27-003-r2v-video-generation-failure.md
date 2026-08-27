---
date: 2026-08-27
number: "003"
title: R2V 视频生成失败——两层根因：Windows 反斜杠媒体引用无法分类 + wan2.7-r2v 请求体用错字段（input.media）
severity: high
status: resolved
tags: [媒体引用, DashScope, wan2.7-r2v, Windows路径, 请求体格式, 错误持久化]
module: comic_gen 视频生成管线（src/utils/media_refs.py、src/models/wanx.py、src/apps/comic_gen/pipeline.py）
---

# R2V 视频生成失败——两层根因：Windows 反斜杠媒体引用无法分类 + wan2.7-r2v 请求体用错字段（input.media）

## S · 背景（Situation）

- **项目 / 模块**：LumenX（FastAPI 后端 + Next.js 前端），漫画/视频生成管线；故障点在分镜台 R2V（参考图生视频）生成
- **环境**：Windows（路径分隔符为 `\`）；未配置 OSS；DashScope API；模型 `wan2.7-r2v`；后端 `uvicorn --reload`，日志 `C:\Users\夜月\.lumen-x\logs\app.log`
- **当时在做什么**：用户在分镜台对角色分镜发起 R2V 视频生成（workbench_tab=direct_r2v，项目 `3247ef9b-f85f-4622-84e7-9436d4700376`）
- **问题表现**：任务秒失败，UI 只显示笼统的"视频生成失败"。分两层暴露：

  **第一层**（本地即失败，请求没出后端），日志 15:45:29：

  ```
  src.models.wanx - ERROR - Error during generation: Unsupported media reference for DashScope image input: 'assets\characters\d73d51ac-47cc-438d-9532-dae75490bbd5_refsheet_77d509cd-3b85-4674-b7d2-09caafd0b5f7.png'
  ```

  堆栈：`pipeline.py:3402 process_video_task → wanx.py:352 generate → provider_media.py:337 resolve_media_inputs → provider_media.py:282 resolve_media_input → provider_media.py:142 raise ValueError`

  **第二层**（修好第一层后，请求到达 DashScope、任务创建成功，15 秒后异步校验失败），日志 16:33:05：

  ```
  src.models.wanx - INFO - Task 35dce6b5-2563-4ba5-be1f-43e8b8496d20 status: FAILED (elapsed: 15s)
  src.models.wanx - ERROR - Error during generation: wan2.7-r2v task failed: InvalidParameter - Field required: input.media
  RuntimeError: wan2.7-r2v task failed: InvalidParameter - Field required: input.media
  ```

  **伴随问题**：失败任务在 `output/projects.json` 中 `"error": null`——失败原因从未写回任务记录，UI/队列面板无任何细节可看。

- **影响范围**：该项目（以及任何未配置 OSS 的 Windows 部署）的所有 R2V 视频生成 100% 失败
- **复现步骤**：1) Windows 上生成过角色参考图（reference sheet，路径含反斜杠存入了数据）；2) 分镜台选中该角色参考图发起 R2V 生成；3) 必现

## T · 目标（Task）

- **要达成什么**：R2V 视频能正常生成；失败原因对用户可见
- **验收标准**：用户的失败任务重试成功出片；失败时任务记录带有具体错误文案
- **约束条件**：用户未配置 OSS（只能走本地文件 → base64 data-URI 兜底链路）；不改数据文件，兼容已存在的历史数据（引用已是反斜杠格式）

## A · 解决方案（Action）

### 排查过程

1. 从用户报的任务 ID 在 `output/projects.json` 里找到任务：`reference_image_urls: ["assets\\characters\\d73d51ac-..._refsheet_77d509cd-....png"]`（**相对路径 + 反斜杠**），`"error": null`
2. 在 `app.log` 找到逐字错误与堆栈，定位到 `provider_media.py:142` 的最终 raise
3. 读 `src/utils/media_refs.py`：`LOCAL_MEDIA_PREFIXES` 全部是正斜杠前缀（`"assets/"`…），而引用是 `assets\characters\...` → `startswith` 不命中 → 归类 `MEDIA_REF_UNKNOWN`
4. UNKNOWN 分支本有兜底（`provider_media.py:137`）：`os.path.isfile(ref)` 为真就当本地文件处理。但它按**进程工作目录**（仓库根）检查 `assets\characters\...`，而文件实际在 `output\assets\characters\` 下 → False → raise。兜底救不了
5. 确认文件真实存在：`Test-Path E:\aiv\lumenx\output\assets\characters\d73d51ac-..._refsheet_77d509cd-....png` → True。至此第一层根因闭环：**写入侧 `assets.py:102` 用 `os.path.relpath(sheet_path, "output")`，Windows 上产出反斜杠；读取侧只认正斜杠前缀**
6. 修完第一层重试，新错误 `Field required: input.media`：读 `wanx.py` 的 `_generate_wan_r2v_http`，发现 payload 用的是 `input.reference_image_urls`（wan2.7）/ `input.reference_video_urls`（wan2.6）。对照百炼官方 API（万相2.7-参考生视频 / 万相-参考生视频 2.6 legacy）：**两代字段名都不对**——2.7 要 `input.media`（type+url 对象数组），2.6 legacy 要 `input.reference_urls`（字符串数组）
7. 交叉印证：同文件 HappyHorse 路径（`wanx.py:491`、`:808`）对**同一端点** `/api/v1/services/aigc/video-generation/video-synthesis` 已在用 `input.media = [{"type": "reference_image", "url": ...}]` 统一格式；且 DashScope 异步任务"创建成功（返回 task_id、PENDING）≠ payload 合法"，校验在异步阶段才做

### 尝试过的方案（含失败的）

| 方案 | 结果 | 失败/放弃原因 |
|------|------|--------------|
| 指望 UNKNOWN 分支的 `os.path.isfile(ref)` 兜底 | 失败 | 按进程 CWD 解析相对路径，文件实际在 `output/` 下，永远 False |
| 逐个修改 16 处写入侧 `os.path.relpath(..., "output")` 调用（改为 posix 分隔符） | 放弃 | 改动面大、易漏；且修不了已经写进数据文件的存量反斜杠引用。改在读取侧单一收口点一次归一化，新旧数据全覆盖 |
| 直接打开阿里云官方文档页核对字段 | 失败 | 本环境 WebFetch 被网络策略拦截（help.aliyun.com 等域名不可达），改用：错误原文 + 检索结果摘要 + 代码内既有实现三方互证 |

### 最终方案

**提交 `4e09870`（第一层 + 错误持久化）：**

1. `src/utils/media_refs.py`：新增分隔符归一化，并在分类与路径解析两处接入：

   ```python
   def _normalize_separators(value: str) -> str:
       """Normalize path separators to POSIX style. ..."""
       return value.replace("\\", "/")
   ```

   - `classify_media_ref`：在 `data:` / `blob:` / `http(s)://` 早退之后、路径判定之前 `raw = _normalize_separators(raw)`
   - `resolve_local_media_path`：`raw = _normalize_separators(value.strip())`（使 `output\...` 前缀剥离与后续拼接同样生效）

2. `src/apps/comic_gen/pipeline.py` `process_video_task`：失败时 `task.error = str(e) or type(e).__name__`；成功时 `task.error = None`（避免重试成功后残留旧错误）。前端队列面板 `TaskQueuePanel.tsx` 本就渲染 `task.error`，无需前端改动

**提交 `3b43b3a`（第二层）：**

3. `src/models/wanx.py` `_generate_wan_r2v_http` payload 构造改为：

   ```python
   input_payload = {"prompt": prompt}
   if model_name.startswith("wan2.7-"):
       input_payload["media"] = [
           {"type": "reference_image", "url": url} for url in ref_video_urls
       ]
   else:
       input_payload["reference_urls"] = list(ref_video_urls)
   ```

   `parameters`（duration/audio/shot_type/ratio|size）保持不变——上次请求中它们未被告警，不引入额外变量

配套：后端 `--reload` 热加载，无需手动重启。

## R · 实际效果（Result）

- **验证方式**：
  - 第一层：用**失败任务里的原始引用字符串**跑完整解析链：`classify → local_path`、解析出 `E:\aiv\lumenx\output\assets\characters\d73d51ac-...png`（exists=True）、`resolve_media_input(backend="dashscope")` 返回 `data:image/png;base64,...`（长度 1,174,406）——即无 OSS 的 data-URI 兜底链路打通。另有 6 项回归断言（正斜杠引用、`https://`、`data:`、`blob:`、OSS object key、未知字符串、`output\` 前缀）全部通过
  - 第二层：monkeypatch `requests.post` 捕获实际发出的 payload 断言：wan2.7-r2v → `input.media` 为 `{"type": "reference_image", "url": ...}` 数组（含 data-URI 混合）；wan2.6-r2v → `input.reference_urls` 字符串数组；两个旧字段名不再出现
  - 最终验收：**用户重试，视频正常生成**（用户原话确认）
- **前后对比**：R2V 生成从 100% 失败到成功出片；失败任务从 `error: null` 变为带具体原因（队列面板可见）
- **副作用与代价**：无。data-URI 体积（本例 1.1MB 参考图）随请求体上传，大图参考时会增大请求体积——这是无 OSS 时的既定设计取舍，非本次引入
- **遗留问题与后续**：
  - 写入侧 16 处 `os.path.relpath(..., "output")` 仍会在 Windows 上产出反斜杠引用（读取侧已归一化，功能无损）；若要数据洁净可后续统一改为 posix，非必需
  - 若 DashScope 视频接口未来拒绝 data-URI 只收公网 URL，正解是配置 OSS（目前未发生）
  - 两个修复对 upstream（alibaba/lumenx）的 Windows 用户同样适用，PR 分支待用户决定
- **经验教训**：
  1. **跨平台持久化的路径一律用 POSIX 分隔符**——用 `os.path.relpath`/`os.path.join` 的结果直接入库是 Windows 专属 bug 的常见源头；至少要有一个读取侧收口点做归一化
  2. **DashScope 异步任务"创建成功"不代表 payload 合法**：任务先返回 task_id/PENDING，异步校验阶段才报 `InvalidParameter`。调试时别被"任务已创建"误导
  3. **每代模型的请求 schema 会变**（2.6 的 `reference_urls` → 2.7 的 `media` 对象数组）；对接多代模型的 provider 构造器，字段名必须以当前官方文档为准，旧代码里的字段名不可信
  4. **失败路径必须持久化错误文案**：`error: null` 让这次排查多绕了一圈（只能翻服务端日志）；本次已把 `task.error` 补齐

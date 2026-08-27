---
date: 2026-08-27
number: "001"
title: CastWorkbench 角色候选图点"收藏"星标无任何反应——新旧数据结构不同步 + 前端静默吞错
severity: medium
status: resolved
tags: [数据结构演进, 前后端契约, 静默错误, FastAPI, Next.js]
module: Studio 后端 (src/apps/comic_gen) + 角色工作台 (frontend cast)
---

# CastWorkbench 角色候选图点"收藏"星标无任何反应——新旧数据结构不同步 + 前端静默吞错

## S · 背景（Situation）

- **项目 / 模块**：LumenX（AI 原生漫剧/视频创作平台）的 Studio 模块。后端 FastAPI（`src/apps/comic_gen/`），前端 Next.js（`frontend/src/components/modules/cast/CastWorkbenchModal.tsx`）
- **环境**：Windows 11 本地开发；Python 3.12.13 venv + uvicorn（`--reload`，端口 17177）；Node 24 + Next.js dev（端口 3008）；代码来自 `https://github.com/ysz2580/lumenx.git` 当天克隆的默认分支
- **当时在做什么**：首次本地部署完成后试用产品功能——在角色工作台（CastWorkbench）生成人物图（候选图/variants），界面底部提示"点击候选图左上角星标收藏，方便后续精选"（i18n key `castWorkbench.favoritedHint`）
- **问题表现**：悬停候选图后点击左上角星标，**无任何反应**——星标不变色、无 toast、无浏览器报错。界面完全静默，看起来像是按钮没绑定事件。
- **影响范围**：CastWorkbench（R2V v2 新版工作台）中角色的三个变体操作全部受影响：
  1. **收藏**（用户报告）：点击无效
  2. **选择**（排查中发现）：点选候选图设为参考图静默无效（不报错也不生效）
  3. **删除**（排查中发现）：对 `reference_sheet` 中的变体无法删除
  
  旧版角色工作台（`CharacterWorkbench.tsx`，走 `full_body`/`three_view`/`headshot` 三资产结构）不受影响。
- **复现步骤**：1) 打开任一项目的角色工作台（CastWorkbench）；2) 生成至少一张候选图（变体写入 `character.reference_sheet.image_variants`）；3) 悬停候选图点击左上角星标；4) 100% 无反应。后端实际返回了 404，但前端把错误吞掉了，界面上看不到任何报错文本。

## T · 目标（Task）

- **要达成什么**：收藏/选择/删除在新版 `reference_sheet` 数据结构上正常工作，同时不破坏旧版三资产结构（老项目数据仍走旧结构）
- **验收标准**：
  1. 点击星标 → 星标变琥珀色、顶部"收藏 (N)"计数增加（前端状态来自后端返回值，后端必须真正改到数据）
  2. 点选候选图 → `selected_image_id` 更新、`image_url` 同步
  3. 旧结构（`full_body_asset` 等）回归测试不破坏
  4. 今后同类失败对用户可见（不再静默）
- **约束条件**：不改数据模型本身（`AssetUnit`/`ImageAsset` 并存是刻意的过渡期设计，`models.py` 注释明确写了 "[LEGACY → reference_sheet] … Will be deprecated in a future release"）；改动要能被运行中的 `uvicorn --reload` 和 Next.js HMR 直接热加载，用户无需重启

## A · 解决方案（Action）

### 排查过程

1. **定位文案**：前端源码搜"收藏"无结果 → 改搜 `frontend/messages/zh.json` 找到 `clickToFavorite`、`favoritedHint` 等 key，确认提示文案属于 `castWorkbench` 命名空间。
2. **定位组件**：由 i18n key 反查使用处，找到两条链路：
   - 旧版 `CharacterWorkbench.tsx` → `VariantSelector.tsx`（星标按钮 `title={t("clickToFavorite")}`，调用 `onFavorite`，传了明确的 `generationType`）
   - 新版 `CastWorkbenchModal.tsx`（画廊星标按钮 → `handleToggleFavorite`）
   用户用的是新版（新版才有"点击候选图左上角星标收藏"这条底部提示）。
3. **发现静默吞错**：`CastWorkbenchModal.tsx` 的 `handleToggleFavorite` 里是 `catch { /* silent — non-critical */ }`——任何后端错误都会被无声吞掉。这就是"没反应"的直接原因。
4. **追后端契约**：前端 `api.favoriteAssetVariant` → `POST /projects/{script_id}/assets/variant/favorite` → `api.py` 端点调用 `pipeline.toggle_variant_favorite`，找不到变体时 `raise ValueError(f"Variant {variant_id} not found")` → 转成 **HTTP 404**。即：后端确实拒绝了这个请求，只是前端没展示。
5. **找根因——数据结构不同步**：对比前后端对"角色变体在哪"的认知：
   - **前端** `readVariants`（CastWorkbenchModal.tsx）：优先读 `entity.reference_sheet.image_variants`（新），为空才回退 `entity.full_body_asset.variants`（旧）
   - **后端** `toggle_variant_favorite`（pipeline.py）：角色分支**只查** `full_body_asset` / `three_view_asset` / `headshot_asset`（全是旧结构），从不查 `reference_sheet`
   - 而新版生成流程写入的是 `reference_sheet`（`models.py`：`reference_sheet: Optional[AssetUnit]`，注释 "new code writes here"）→ 后端永远找不到这个变体 → 404。
6. **确认两种结构的字段差异**：`models.py` 中 `ImageAsset`（旧）是 `.variants` + `.selected_id`；`AssetUnit`（新）是 `.image_variants` + `.selected_image_id`。用 venv Python 实际验证了 `AssetUnit` 没有 `variants` 属性：
   ```
   >>> u = AssetUnit(image_variants=[ImageVariant(id='v1', url='x.png')])
   >>> hasattr(u, 'variants')
   False
   ```
   这还暴露了一个隐藏崩溃点：`select_asset_variant` 的 `generation_type == "reference_sheet"` 分支调用 `_select_variant_in_asset(reference_sheet, …)`，里面直接访问 `.variants` → 会 `AttributeError` → 500。
7. **横向排查**：确认 `select_asset_variant`（无 `generation_type` 时的兜底分支只查旧结构 → 静默无效）和 `delete_asset_variant`（只查旧结构）存在同样的缺口。

### 尝试过的方案（含失败的）

| 方案 | 结果 | 失败/放弃原因 |
|------|------|--------------|
| 前端调用收藏时显式传 `generation_type="reference_sheet"` | 放弃 | 同一个模态框里老项目的角色走的是旧结构（`readVariants` 有 legacy 回退），显式传死类型会让老数据的收藏失败；判断逻辑被推到前端，治标不治本 |
| 改数据模型，统一成单一结构 | 放弃 | `models.py` 注释表明双结构是过渡期刻意设计，牵一发动全身，超出本次修复范围 |
| 后端三个操作兼容双结构，查找时新结构优先、旧结构兜底 | 采用 | 改动集中在 3 个底层 helper + 3 个分支，前后端契约不变，新旧数据都能工作 |

### 最终方案

**1. 后端 `src/apps/comic_gen/pipeline.py`** — 新增双结构兼容的取值 helper，并改造三个底层方法（`git diff` 中 `@@ -3584` 起）：

```python
@staticmethod
def _variants_of(asset: Any):
    """Return the image variant list of a legacy ImageAsset (.variants) or
    an R2V v2 AssetUnit (.image_variants); None when the asset is missing."""
    if asset is None:
        return None
    return getattr(asset, "variants", None) or getattr(asset, "image_variants", None)
```

- `_select_variant_in_asset`：改用 `_variants_of`，选中时按结构写入 `selected_id`（旧）或 `selected_image_id`（新），用 `hasattr(image_asset, "selected_id")` 区分
- `_delete_variant_in_asset`：同样双结构兼容；删除的是已选中变体时，自动改选剩余最后一张或置空（两种字段各自处理）
- `_set_variant_favorite`：改用 `_variants_of` 遍历

**2. 后端三个业务分支补上 `reference_sheet`**：

- `toggle_variant_favorite` 角色分支：新增 `generation_type == "reference_sheet"`；无 `generation_type` 的兜底链改为 **reference_sheet → full_body → three_view → headshot**：

```python
found = self._set_variant_favorite(getattr(target_asset, "reference_sheet", None), variant_id, is_favorited) or \
        self._set_variant_favorite(target_asset.full_body_asset, variant_id, is_favorited) or \
        self._set_variant_favorite(target_asset.three_view_asset, variant_id, is_favorited) or \
        self._set_variant_favorite(target_asset.headshot_asset, variant_id, is_favorited)
```

- `select_asset_variant` 角色兜底分支：先查 `reference_sheet`（命中时同步 `target_asset.image_url`），再依次查三个旧资产。顺带修复了显式 `reference_sheet` 分支原本会 `AttributeError` → 500 的问题（helper 兼容后该分支恢复正常）
- `delete_asset_variant` 角色分支：先尝试从 `reference_sheet` 删除，命中时同步 `image_url`；未命中再走原有三个 `elif` 旧资产分支

**3. 前端 `frontend/src/components/modules/cast/CastWorkbenchModal.tsx`** — `handleToggleFavorite` 的静默 catch 改为错误提示：

```tsx
} catch (err: any) {
    // Non-critical operation, but surface the error instead of failing
    // silently — a silent catch made it look like the star was broken.
    const detail = err?.response?.data?.detail || err?.message || "favorite failed";
    toast.error(t("toastSelectErr"), {
        projectId: currentProject.id,
        projectTitle: currentProject.title,
        body: String(detail),
    });
}
```

**4. 配套操作**：无需重启——后端 `uvicorn --reload` 监听 `.py` 变更、Next.js dev 热更新 TSX，改动自动生效；浏览器刷新页面即可。

## R · 实际效果（Result）

- **验证方式**：编写临时脚本 `test_favorite_fix.py`（运行后已删除），用 `ComicGenPipeline.__new__` 构造内存实例（stub 掉 `_save_data`），直接驱动三个方法：
  ```
  new schema (reference_sheet): OK
  legacy schema (full_body_asset): OK
  not-found still raises ValueError: Variant nope not found
  ALL TESTS PASSED
  ```
  覆盖：新结构收藏（无/有 `generation_type` 两种调用形态）、选择（两种形态，其中显式 `reference_sheet` 此前会 AttributeError）、删除（含选中态清理）；旧结构同路径回归；变体不存在仍正确抛 `ValueError`（对应 HTTP 404）。另 `python -m py_compile src/apps/comic_gen/pipeline.py` 通过。
- **前后对比**：点击星标从"无任何反应（后端 404 被吞）"变为星标变琥珀色、收藏计数增加；选择/删除在新结构上从静默无效/找不到变为正常生效；后端报错以后会以 toast 形式展示给用户
- **副作用与代价**：无。旧结构路径行为不变（有回归用例覆盖）；`getattr(…, "reference_sheet", None)` 对旧数据返回空 `AssetUnit`（`default_factory`），`_variants_of` 对空列表返回 None，安全短路
- **遗留问题与后续**：
  - `CharacterWorkbench.tsx`（旧版工作台）的 `handleFavoriteVariant` 仍是 `console.error` 级别处理，未加 toast，风格不一致，可后续统一
  - 双结构是过渡设计，待 `reference_sheet` 完全取代旧三资产后，应删除兜底链简化代码（`models.py` 已标注 deprecation 意图）
  - 修复尚未提交（本地工作区改动），用户确认后可提交；如需回馈上游可发起 PR
- **经验教训**：
  1. **数据结构演进时，"展示路径"和"变更路径"要同步更新**——本次前端 `readVariants` 知道新结构，后端收藏/选择/删除三个变更端点却不知道，是典型的双结构漂移陷阱。以后 schema 迁移时应 grep 旧字段名（`full_body_asset`）清点所有调用点
  2. **`catch {}` 静默吞错会把后端契约问题伪装成"按钮坏了"**——非关键操作的降级处理至少应保留日志或 toast，否则排障时无从下手
  3. 排查"点了没反应"类问题，先找静默吞错点，再看网络请求实际返回，比盯着事件绑定找更快

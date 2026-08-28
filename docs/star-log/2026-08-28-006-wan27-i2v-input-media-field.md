---
date: 2026-08-28
number: "006"
title: wan2.7-i2v 视频生成失败——三代共用的 i2v 请求体仍发老字段 input.img_url，wan2.7 要求 input.media（first_frame / driving_audio）
severity: high
status: resolved
tags: [DashScope, wan2.7-i2v, 请求体格式, 多代模型兼容]
module: comic_gen 视频生成管线（src/models/wanx.py _generate_wan_i2v_http）
---

# wan2.7-i2v 视频生成失败——三代共用的 i2v 请求体仍发老字段 input.img_url，wan2.7 要求 input.media

## S · 背景（Situation）

- **项目 / 模块**：LumenX（FastAPI 后端 + Next.js 前端），漫画/视频生成管线；故障点在分镜台 I2V（图生视频/首帧生视频）生成
- **环境**：Windows；DashScope API；模型 `wan2.7-i2v`；后端 `uvicorn --reload`，日志 `C:\Users\夜月\.lumen-x\logs\app.log`
- **当时在做什么**：用户在分镜台发起 wan2.7-i2v 视频生成，UI 立即弹出"生成失败 / 未知错误，请重试"
- **问题表现**：任务创建成功（返回 task_id、PENDING），15 秒后异步校验失败。后端日志逐字：

  ```
  src.models.wanx - INFO - Call wan2.7-i2v HTTP API (async)...
  src.models.wanx - INFO - Payload: {'model': 'wan2.7-i2v', 'input': {'prompt': '...一阵秋风吹过，校园地图被风卷走...', 'img_url': 'oss://dashscope-instant/8201220c.../ab3fda9d-....png'}, 'parameters': {'duration': 5, 'prompt_extend': True, 'watermark': False, 'audio': True, 'shot_type': 'single'}}
  src.models.wanx - INFO - Create task response body: {"request_id":"fd0ae871-...","output":{"task_id":"e03ddece-...","task_status":"PENDING"}}
  src.models.wanx - INFO - Task e03ddece-... status: FAILED (elapsed: 15s)
  src.models.wanx - ERROR - Error during generation: wan2.7-i2v task failed: InvalidParameter - Field required: input.media
  ```

  堆栈：

  ```
  Traceback (most recent call last):
    File "E:\aiv\lumenx\src\apps\comic_gen\pipeline.py", line 3409, in process_video_task
      video_path, _ = self.video_generator.model.generate(
      File "E:\aiv\lumenx\src\models\wanx.py", line 324, in generate
        video_url = self._generate_wan_i2v_http(
      File "E:\aiv\lumenx\src\models\wanx.py", line 652, in _generate_wan_i2v_http
        raise RuntimeError(f"{model_name} task failed: {code} - {error_msg}")
  RuntimeError: wan2.7-i2v task failed: InvalidParameter - Field required: input.media
  ```

- **影响范围**：选择 wan2.7-i2v 的视频生成 100% 失败（用户前端只看到笼统"未知错误"）
- **复现步骤**：1) 分镜台使用 wan2.7-i2v 发起视频生成；2) 等 15 秒；3) 任务 FAILED，必现

> 同一时间段日志里还有另一条失败：`MULEROUTER_API_KEY not set in environment`（用户尝试过的 bytedance/seedance-2.0 第三方供应商路线）。那是环境变量缺失，不是代码 bug，本条不展开。

## T · 目标（Task）

- **要达成什么**：wan2.7-i2v 视频生成恢复可用；同时不破坏 2.5/2.6 老模型
- **验收标准**：请求体按 wan2.7 官方格式构造（`input.media`），老模型 `input.img_url` 语义不变；抓包验证通过
- **约束条件**：改动只影响 payload 构造，不触碰任务创建/轮询逻辑；后端热加载生效，无需重启（用户正在跑的后端不能被破坏）

## A · 解决方案（Action）

### 排查过程

1. 先确认后端存活：`Get-NetTCPConnection` 显示 17177 / 3008 均在监听——排除"后端挂了"
2. 日志定位到与昨天 003（wan2.7-r2v）**完全相同的错误指纹** `InvalidParameter - Field required: input.media`，只是模型变成了 i2v
3. 读 `wanx.py generate()`（`:277`）分支：i2v 的 wan2.7 只改动了 *resolution→ratio* 传参，媒体字段仍走共享的 `_generate_wan_i2v_http`（`:546`），该方法对 2.5/2.6/2.7 三代无条件发 `input.img_url`
4. 对照官方文档（万相2.7-图生视频API参考）：wan2.7-i2v 的 `input.media` 为 `{type, url}` 对象数组，type 取值 `first_frame`（必选）、`last_frame`、`driving_audio`；`input.img_url` 属 2.1–2.6 legacy 格式
5. 结论：与 003 同根因（每代模型 schema 变化，共享构造器没跟上），发生在 i2v 路径而非 r2v

### 尝试过的方案（含失败的）

| 方案 | 结果 | 失败/放弃原因 |
|------|------|--------------|
| 不修改，让用户用 2.6-i2v | 放弃 | 治标不治本，wan2.7 是新品，功能（含 `driving_audio` 音频驱动口型）不该被放弃 |
| 在 `generate()` 分支里另起炉灶改字段 | 放弃 | 字段集与共享方法强耦合（negative_prompt、audio、ratio/resolution 处理都在里面），分散改易漏、难回归 |
| 在共享方法内按 `model_name.startswith("wan2.7-")` 分支构造 input | 有效，采用 | 改动集中于一处，2.5/2.6 路径完全不变 |

### 最终方案

修改 `src/models/wanx.py` `_generate_wan_i2v_http` 的 payload 构造（文件：`src/models/wanx.py`）：

```python
input_payload = {"prompt": prompt}
is_wan27 = model_name.startswith("wan2.7-")
if is_wan27:
    # wan2.7 series uses the unified media array:
    # first_frame image, optionally a driving_audio track
    # (audio_url drives lip-sync / motion).
    media_items = [{"type": "first_frame", "url": img_url}]
    if audio_url:
        media_items.append({"type": "driving_audio", "url": audio_url})
    input_payload["media"] = media_items
else:
    input_payload["img_url"] = img_url

payload = {
    "model": model_name,
    "input": input_payload,
    "parameters": {...},  # 与修改前完全一致
}
...
if audio_url and not is_wan27:
    payload["input"]["audio_url"] = audio_url
    del payload["parameters"]["audio"]
```

关键点：

1. **wan2.7 → `input.media`**；`img_url` 在 2.7 分支不再出现
2. **`audio_url` 在 2.7 分支映射为 `driving_audio`**（官方"音频驱动视频生成/口型同步"入口）——这同时也是此前讨论"音频驱动口型"方案时提到的能力底座，本次顺带打通了 2.7 的驱动音频通道
3. **2.5/2.6 老路径逐字节不变**（`img_url`/`audio_url`，删 `parameters.audio` 的旧逻辑也只在非 2.7 分支生效）
4. `parameters`（duration/prompt_extend/watermark/audio/shot_type/ratio|resolution）与失败请求完全一致——上次失败只报 `input.media` 一处，不引入额外变量

## R · 实际效果（Result）

- **验证方式**：写临时脚本，monkeypatch `requests.post`/`requests.get` 捕获实际发出的 payload，三个用例全部断言通过返回 `ALL CHECKS PASSED`：
  1. wan2.7-i2v 无声：`input.media == [{"type": "first_frame", "url": "oss://..."}]`，input 里无 `img_url`
  2. wan2.7-i2v 带 `audio_url`：`input.media == [{"type": "first_frame", ...}, {"type": "driving_audio", ...}]`，无 legacy `audio_url`
  3. wan2.6-i2v：`input.img_url` / `input.audio_url` 原样，`media` 不出现（无回归）
- **前后对比**：请求体从"只发 `img_url` → 必被 2.7 异步校验拒绝"变为"符合官方 media 数组格式"；老模型无变化
- **副作用与代价**：无（`driving_audio` 仅在主动传 `audio_url` 时才会出现，当前管线 i2v 调用不传，行为与之前一致）
- **遗留问题与后续**：与 003 同构。用户最终"重试出片"的确认发生在记录之后（记录时尚未执行）；可选后续：给 `wan2.7-t2v`、视频编辑等共享构造器做同类巡检，确认没有其它模型仍走旧字段；给 i2v/r2v payload 构造补一个常驻抓包断言单测（本次验证脚本为一次性临时脚本）
- **经验教训**：
  1. **共享的请求体构造器跨多代模型是高风险面**——加入 wan2.7 时只改了「resolution→ratio」这类参数分流，忘了输入媒体字段换代，正是这种半改引起的
  2. wan2.7 全家族（r2v、i2v、t2v、视频编辑）统一走 `input.media` 数组；对 wan2.7 的 payload 报错先检查 input 里是否还是旧字段名（同 003 的经验，再次命中）
  3. "任务创建成功 + PENDING" ≠ payload 合法：异步校验要等 15 秒才报错，别被 task_id 迷惑（003 已有此结论，006 复现）
  4. 抓包式验证法（monkeypatch `requests.post` 断言发出体）对 provider 请求格式修正是低成本高置信的回归手段，值得固化成常驻测试
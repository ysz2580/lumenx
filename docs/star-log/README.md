# 开发问题日志（STAR）

> 记录本项目开发中遇到的问题及完整解决过程，每条记录遵循 STAR 框架：
> **S** 背景（Situation）· **T** 目标（Task）· **A** 解决方案（Action）· **R** 实际效果（Result）。
> 遇到类似问题先查下表，点链接看详情。

| 日期 | 编号 | 标题 | 标签 | 状态 |
|------|------|------|------|------|
| 2026-08-27 | 001 | [CastWorkbench 角色候选图点"收藏"星标无任何反应——新旧数据结构不同步 + 前端静默吞错](2026-08-27-001-variant-favorite-silent-fail.md) | `数据结构演进` `前后端契约` `静默错误` `FastAPI` `Next.js` | ✅ 已解决 |
| 2026-08-27 | 002 | [角色绑定音色点"应用"没反应——系列级角色不在项目角色表里，bind_voice 找不到人返回 500](2026-08-27-002-series-voice-bind-500.md) | `数据结构演进` `前后端契约` `静默错误` `FastAPI` `Next.js` | ✅ 已解决 |
| 2026-08-27 | 003 | [R2V 视频生成失败——两层根因：Windows 反斜杠媒体引用无法分类 + wan2.7-r2v 请求体用错字段（input.media）](2026-08-27-003-r2v-video-generation-failure.md) | `媒体引用` `DashScope` `wan2.7-r2v` `Windows路径` `请求体格式` `错误持久化` | ✅ 已解决 |
| 2026-08-27 | 004 | [生成视频时后端刷 N 个 GET /tasks/{videoTaskId} 404——前端拿视频任务 ID 轮询只认素材任务的端点](2026-08-27-004-tasks-endpoint-video-poll-404.md) | `前后端契约` `轮询` `404` `FastAPI` `Next.js` `死代码路径` | 🔴 未解决 |
| 2026-08-27 | 005 | [视频合并报 "FFmpeg is required" ——装到 %USERPROFILE%\ffmpeg 即被应用识别，无需 PATH、无需重启](2026-08-27-005-ffmpeg-not-found-video-merge.md) | `FFmpeg` `环境依赖` `Windows` `视频合并` | ✅ 已解决 |
| 2026-08-28 | 006 | [wan2.7-i2v 视频生成失败——三代共用的 i2v 请求体仍发老字段 input.img_url，wan2.7 要求 input.media（first_frame / driving_audio）](2026-08-28-006-wan27-i2v-input-media-field.md) | `DashScope` `wan2.7-i2v` `请求体格式` `多代模型兼容` | ✅ 已解决 |

状态图例：✅ 已解决 · 🔶 绕过 · 🔴 未解决 · 🔄 处理中

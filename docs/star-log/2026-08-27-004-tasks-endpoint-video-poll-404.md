---
date: 2026-08-27
number: "004"
title: 生成视频时后端刷 N 个 GET /tasks/{videoTaskId} 404——前端拿视频任务 ID 轮询只认素材任务的端点（诊断完成，暂缓修）
severity: low
status: open
tags: [前后端契约, 轮询, 404, FastAPI, Next.js, 死代码路径]
module: comic_gen 任务轮询（api.py /tasks、pipeline.get_asset_generation_task_status、StoryboardR2V.tsx）
---

# 生成视频时后端刷 N 个 GET /tasks/{videoTaskId} 404——前端拿视频任务 ID 轮询只认素材任务的端点（诊断完成，暂缓修）

## S · 背景（Situation）

- **项目 / 模块**：LumenX，分镜台视频生成与任务轮询
- **环境**：Windows；后端 `uvicorn --reload`；前端 Next.js
- **当时在做什么**：用户在分镜台同时生成 3 个分镜视频，后端日志每轮轮询出现 3 条 404
- **问题表现**：日志反复出现：

  ```
  INFO: 127.0.0.1:58942 - "GET /tasks/c60a6461-3df7-4f70-bec0-9ab1263ee12e HTTP/1.1" 404 Not Found
  INFO: 127.0.0.1:58942 - "GET /projects/3247ef9b-f85f-4622-84e7-9436d4700376 HTTP/1.1" 200 OK
  ```

  404 数量与正在生成的视频数一一对应（3 个视频 = 每轮 3 条 404）。
- **影响范围**：功能无影响（见 R）；仅后端日志噪音 + 每 5 秒每任务一个无效请求
- **复现步骤**：1) 分镜台发起任意数量视频生成；2) 观察后端日志；3) 每个 pending/processing 视频每轮轮询一条 404，100% 复现

## T · 目标（Task）

- **要达成什么**：定位 404 根因，判断是否影响使用、是否需要修
- **验收标准**：给出明确结论与修复选项；用户明确要求"先不用改，不要破坏当前跑的后端"——故本条只诊断
- **约束条件**：只读排查，不改代码、不重启后端

## A · 解决方案（Action）

### 排查过程

1. 最初假设是"旧任务残留轮询"——被用户实验推翻：3 个视频恰好 3 条 404，说明与提交一一对应，不是残留
2. 读前端 `frontend/src/components/modules/StoryboardR2V.tsx:1270-1311`：每个 pending/processing 分镜的轮询循环调用 `api.getTaskStatus(shot.videoTaskId)` → `GET /tasks/{videoTaskId}`
3. 读后端 `api.py:2391 get_task_status` → `pipeline.get_asset_generation_task_status`（`pipeline.py:835`）：只查两个**内存字典** `asset_generation_tasks` / `video_generation_tasks`，查不到即 404
4. 全仓搜这两个字典的写入点：只有 `pipeline.py:722`（角色/场景图片生成）、`:866`（动作参考任务）、`:4916`（系列素材生成）——全是**素材生成**流程
5. 分镜视频走的是另一条路：`POST /projects/{id}/video_tasks`（`api.py:2302`）→ `pipeline.create_video_task` 把任务存进 `script.video_tasks`（projects.json 持久化）→ 后台 `process_video_task`——**从不写入那两个内存字典**
6. 结论：视频任务 ID 在 `/tasks/` 端点里永远查不到 → 必然 404
7. 补充证据（这条轮询对视频是死路）：前端完成分支取 `status.video_url`（`StoryboardR2V.tsx:1276`），但 `get_asset_generation_task_status` 的返回结构里**没有** `video_url` 字段——即使任务注册上了，该分支也永远走不通

### 为什么功能不受影响（两条兜底都在）

1. 前端 `:1308` 的 catch 把轮询错误吞掉（仅写 console），UI 无报错
2. 另有独立的 5 秒 `GET /projects/{id}` 轮询（`StoryboardR2V.tsx:1250-1258`）拉取完整项目状态，UI 的视频完成/出片全靠它——所以视频正常生成、正常显示

## R · 实际效果（Result）

- **验证方式**：静态代码追踪闭环（前端调用点 → 端点 → 内存字典写入点全集），无需运行期改动
- **结论**：确认为前后端契约不匹配（前端拿视频任务 ID 打素材任务端点），非环境问题；对使用无影响
- **修复选项（待用户决定，未实施）**：
  - **方案 A（前端，最小）**：删掉 `StoryboardR2V.tsx` 视频分支的 `/tasks/` 轮询，完全依赖现有 `/projects/` 轮询——404 消失，行为不变
  - **方案 B（后端，更优）**：`GET /tasks/{id}` 查不到内存字典时回退查 `script.video_tasks`，返回状态 + `video_url`——前端现有代码直接变活，出片感知比 5 秒项目轮询更及时
- **遗留问题与后续**：用户暂缓修复；选定方案后实施。若选 B，注意保持 `/tasks/` 对素材任务的既有语义不变
- **经验教训**：1) 一个"状态轮询端点"服务多种任务类型时，要么所有任务类型都注册进同一张表，要么端点显式聚合多个来源；半注册状态必然产生 404 噪音。2) 前端"看起来在工作"不代表轮询路径有效——本例真正驱动 UI 的是另一条项目级轮询，逐任务轮询是死的。3) 日志中的稳定 404 值得追一次根因，而不是默认"前端残留"

---
date: 2026-08-27
number: "005"
title: 视频合并报 "FFmpeg is required for video merging but was not found"——装到 %USERPROFILE%\ffmpeg 即被应用识别，无需 PATH、无需重启
severity: medium
status: resolved
tags: [FFmpeg, 环境依赖, Windows, 视频合并]
module: comic_gen 视频合并（merge_videos）、src/utils/system_check.py
---

# 视频合并报 "FFmpeg is required for video merging but was not found"——装到 %USERPROFILE%\ffmpeg 即被应用识别，无需 PATH、无需重启

## S · 背景（Situation）

- **项目 / 模块**：LumenX，视频合并（Step 5b `merge_videos`）
- **环境**：Windows；FFmpeg 未安装（不在 PATH，也不在任何常见目录）
- **当时在做什么**：用户在合成阶段点击合并视频
- **问题表现**：前端弹出提示，后端抛错：

  ```
  FFmpeg is required for video merging but was not found.

  FFmpeg Installation (Windows):
  1. Download from: https://www.gyan.dev/ffmpeg/builds/
  2. Extract the downloaded file
  3. Add the 'bin' folder to your system PATH
  4. Restart the application

  Alternatively, download from: https://ffmpeg.org/download.html

  After installation, restart the application.
  ```

- **影响范围**：所有需要合并视频的项目在该机器上全部阻塞
- **复现步骤**：未安装 FFmpeg 的机器上点"合并视频"，必现

## T · 目标（Task）

- **要达成什么**：合并功能恢复可用
- **验收标准**：应用自己的检测函数能找到 ffmpeg 并读到版本
- **约束条件**：尽量不动系统 PATH、不重启正在跑的后端

## A · 解决方案（Action）

### 排查过程

1. `Get-Command ffmpeg` → 不在 PATH；常见目录（WinGet Links、C:\ffmpeg 等）也没有 → 确认是**未安装**，不是代码 bug
2. 读检测逻辑 `src/utils/system_check.py:13 get_ffmpeg_path()`，关键点：
   - 非打包运行时先查 `shutil.which("ffmpeg")`（PATH）
   - **Windows 上还会逐个检查一批常见目录**（`:50-69`），其中包含 `os.path.join(USERPROFILE, "ffmpeg", "bin", "ffmpeg.exe")`——即 `C:\Users\夜月\ffmpeg\bin\ffmpeg.exe`
   - 该检测在**每次合并时实时执行**（`pipeline.py:2875`），不是启动时缓存 → 放对位置后无需重启后端
3. 结论：把 FFmpeg 解压到 `%USERPROFILE%\ffmpeg` 即可，**免配 PATH、免重启**

### 最终方案

1. 下载官方 essentials 构建：

   ```powershell
   Invoke-WebRequest -Uri "https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.zip" -OutFile "$env:USERPROFILE\Downloads\ffmpeg-essentials.zip" -UseBasicParsing
   ```

   （106.1 MB）

2. 解压并把内层目录搬到 `%USERPROFILE%\ffmpeg`：

   ```powershell
   Expand-Archive -Path "$env:USERPROFILE\Downloads\ffmpeg-essentials.zip" -DestinationPath "$env:USERPROFILE\Downloads\ffmpeg-extract" -Force
   $inner = Get-ChildItem "$env:USERPROFILE\Downloads\ffmpeg-extract" -Directory | Select-Object -First 1
   Move-Item $inner.FullName "$env:USERPROFILE\ffmpeg"
   ```

   得到 `C:\Users\夜月\ffmpeg\bin\{ffmpeg.exe, ffplay.exe, ffprobe.exe}`

3. 用应用自己的检测函数验证（不碰跑着的后端）：

   ```powershell
   python -c "from src.utils.system_check import check_ffmpeg; print(check_ffmpeg())"
   ```

## R · 实际效果（Result）

- **验证方式**：`check_ffmpeg()` 返回：

  ```
  True
  Found at C:\Users\夜月\ffmpeg\bin\ffmpeg.exe: ffmpeg version 9.0.1-essentials_build-www.gyan.dev Copyright (c) 2000-2026 the FFmpeg developers
  ```

- **前后对比**：合并从必失败到可用；无需重启后端、未改系统 PATH
- **副作用与代价**：安装包 `下载\ffmpeg-essentials.zip`（106MB）留置，用户可自行删除
- **遗留问题与后续**：无
- **经验教训**：1) 报"缺依赖"先分清是**未安装**还是**装了找不到**（后者查 PATH/检测逻辑，前者直接装）。2) 本项目 `get_ffmpeg_path()` 对 Windows 常见目录做了兜底扫描，**装到 `%USERPROFILE%\ffmpeg` 是零配置方案**——比改系统 PATH 干净，且无需重启进程。3) 检测函数若是每次调用实时扫描（而非启动缓存），装完依赖可立即生效，不必重启

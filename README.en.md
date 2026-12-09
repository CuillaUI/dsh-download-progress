---
display_name: Download Progress Bar
display_name_en: Download Progress Bar
description_zh: 在 DeepSeek Harness 里为下载与加载任务显示实时进度、速度和百分比的毛玻璃浮层。
description_en: A frosted-glass overlay that shows real-time progress, speed and percentage for downloads and loading tasks in DeepSeek Harness.
author: CuillaUI
homepage: cuillaui.github.io
---

# dsh-download-progress

简体中文 · [English](README.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A frosted-glass progress overlay for [DeepSeek Harness](https://github.com/DeepSeek-AI/DeepSeek-Harness) (DSH). When an agent starts a download or a long-running loading task, a bar floats at the top of the window showing the downloaded size, total size, live speed and percentage. It refreshes once per second while idle and every 0.4 seconds while a task is running.

> **Maintenance note**: the original repository is [Sama05/dsh-download-progress](https://github.com/Sama05/dsh-download-progress), last updated 2026-10-28. This fork ([CuillaUI/dsh-download-progress](https://github.com/CuillaUI/dsh-download-progress)) took over maintenance on 2026-11-23, including the fix for progress bars not appearing after a host upgrade (`ops_bash` added to the shell-tool allowlist). Credit to the original author Sama05 (MIT license, attribution retained).

## What it solves

Agents often run slow commands such as `curl -L -o file.zip` or `pnpm add` in the background, while the host only emits two events (start and end). This plugin turns "the file is growing" into a visible progress bar.

## Features

- **Real progress** for downloads that write to disk (`curl`, `wget`, `aria2c`, `git clone`, `Invoke-WebRequest -OutFile`).
- **Elapsed-time cards** for plugin installs, web fetches, searches and package-manager commands.
- **Background rows** for jobs, subagents and workflows.
- **Multiple views**: floating cards, an inline bar in the composer row, or both.
- **Themes**: follow system, light, dark, plus custom `--ddp-*` token themes.
- **Per-session grouping**, drag-to-reposition, 11 entrance animations.

## Install

```bash
dsh plugin --profile web add github:CuillaUI/dsh-download-progress
```

Or install from the DSH plugin market by searching for "下载进度条" / "Download Progress Bar".

Configuration lives under Settings → Plugins → Download Progress Bar and is stored in browser `localStorage`, so it survives upgrades.

### Real-world test: model repository downloads (2026-12-09)

Downloading the same 988,097,824-byte weight file (`Qwen/Qwen2.5-0.5B-Instruct/model.safetensors`) with `curl -L --limit-rate 1M -o ...` from two repositories, observed in inline-bar mode:

| Source | Response header | Snapshot | UI shape |
| --- | --- | --- | --- |
| ModelScope `www.modelscope.cn/.../resolve/master/...` | `resolve` returns no `Content-Length` | `total=null`, `bytes` growing (50→53 MB), `speed≈802 KB/s` | **Ring** (`ddp-mx--ring`) — no ratio available; spinning arc with the live speed shown inline (details on hover) |
| hf-mirror `hf-mirror.com/.../resolve/main/...` | 302 → 200, `Content-Length: 988097824` | `total=988097824`, `bytes=2.5 MB`, `speed≈243 KB/s` | **Bar** (`ddp-mx--bar`, 201px) — ratio available, thin bar with speed and hover percentage |

The shape-by-data rule is verified on two real repositories: same file, same command, only the presence of `Content-Length` changes the bar from ring to line.

## Authorizes

This project authorizes [DSH Plugin](https://dsh-plugin.org/) to list this repository and display its plugin information.

## License

[MIT](LICENSE)

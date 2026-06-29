# Repository Guidelines

## Project Structure & Module Organization

This repository is a design-report delivery folder for the smart experimental water flume project. The source reference document is `蛇形明满混合实验水槽_书架盘绕_设计方案.docx`. Generated visual assets are stored at the repository root as PNG files.

Use these naming patterns:

- `flume_3d_*.png` for three-dimensional flume assembly images.
- `water_flume_*page.png` for UI page mockups.
- `water_flume_realtime_monitor_*.png` for real-time monitoring dashboard variants.

Keep final deliverables in the root directory unless a future package structure is introduced.

## Build, Test, and Development Commands

There is no application build system in this folder. Work is currently asset-based.

Helpful local checks:

```powershell
rg --files
Get-ChildItem -Filter *.png
Get-Item .\AGENTS.md
```

Use `rg --files` to audit repository contents and `Get-ChildItem` to verify generated image outputs.

## Coding Style & Naming Conventions

When creating helper scripts or generated assets, use clear English filenames with stable prefixes. Prefer lowercase words separated by underscores, for example `water_flume_alarm_data_page.png`. Preserve Chinese text inside documents and images when it is part of the deliverable.

Do not overwrite earlier design iterations unless explicitly requested. Create a new filename for meaningful layout or content changes, such as `*_optimized.png` or `*_final.png`.

## Testing Guidelines

No automated tests are configured. Validate deliverables manually:

- Open each PNG and check for cropped text, overlapping panels, and incorrect labels.
- Confirm UI terminology matches the latest requirements, especially `水深`, `控制设备`, and `智能水槽管控系统`.
- Verify navigation labels are consistent across pages: `实时监控`, `仿真模拟`, `历史数据`, `报警数据`.

## Commit & Pull Request Guidelines

This folder has no visible Git history, so no project-specific commit convention is established. If version control is added, use concise imperative commits, for example:

```text
Update realtime monitoring dashboard layout
Add alarm data page mockup
```

Pull requests should include a short change summary, affected filenames, before/after screenshots for visual changes, and any assumptions about wording or layout.

## Agent-Specific Instructions

Treat existing images and documents as user-owned deliverables. Avoid destructive cleanup. Before changing assets, inspect current files and preserve prior versions unless the user asks for replacement.

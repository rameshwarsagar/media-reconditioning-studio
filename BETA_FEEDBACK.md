# Beta Feedback Guide

Thanks for testing **Media Reconditioning Studio v0.1.0-beta1**! Your feedback
shapes the 1.0 release. This guide tells you what to test and how to report
what you find.

## How to report

Open an issue: <https://github.com/rameshwarsagar/media-reconditioning-studio/issues>
(use the **Bug report** or **Feature request** form). Every report should include:

1. **Your setup** — Windows version, and whether you ran the release zip or from source.
2. **FFmpeg status** — what **Help → Check FFmpeg Status** reports (or "not installed").
3. **Steps** — what you clicked/loaded, in order.
4. **Expected vs. actual** — what you expected to happen, what happened instead.
5. **Screenshot or screen recording** if something looks wrong visually.

The app shows error dialogs with details — if one appears, paste its text into
the report; it usually contains exactly what went wrong.

## Suggested test plan

Work through the workspaces and try to break them:

| Area | Try this |
| ---- | -------- |
| **Image Processing** | Load a large photo (>20 MP), resize/crop/color, undo/redo repeatedly, zoom & pan |
| **Text Overlay** | Multi-line and curved text, fonts/colors/shadows, drag layers around |
| **GIF Studio** | Import a GIF, re-time/resize/re-encode, export and compare quality/size |
| **Video Studio** | Import video, apply reconditioning, add titles, export H.264 / H.265 / VP9 |
| **Batch Queue** | Queue a folder of mixed images, run, check per-item results and errors |
| **Background & Canvas** | Swap backgrounds, composite, export |
| **Export History & Presets** | Save/edit/delete presets, export a project recipe, re-apply it later |
| **Help** | Open every topic (F1); check screenshots match the current UI |
| **Edge cases** | Non-ASCII filenames, very long paths, corrupt/unsupported files, cancel a running export mid-way, close the app during a batch |

## Known limitations (not bugs)

- Windows x64 only; no macOS/Linux builds yet.
- The executable is unsigned → SmartScreen warning on first launch.
- FFmpeg must be on `PATH` for GIF/video/batch export (image editing works without it).
- Export history and presets live in `%APPDATA%\MediaReconditioningStudio\` —
  deleting that folder resets them.

## What helps most

- Reports of things that **crash or lose data** (top priority).
- Exports that produce wrong output (wrong size, broken audio, garbled frames).
- UI confusion — if you had to guess what a button does, say so.
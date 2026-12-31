# Media Reconditioning Studio

Desktop app for reconditioning **images, GIFs and video** — built with
PySide6 + Pillow/OpenCV + FFmpeg. Eight workspaces (Image Processing, Text
Overlay, GIF Studio, Video Studio, Batch Queue, Background & Canvas, Export
History & Presets, Help) keep their editing state when you switch between
them; every export is logged and every workspace can be saved as a reusable
preset or project recipe.

> This repository is the **public beta page**: it hosts downloads and issue
> tracking. The application source is private; access can be granted
> individually to contributors.

## Download & run (30 seconds)

1. Grab the latest **Windows zip** from the
   [Releases page](https://github.com/rameshwarsagar/media-reconditioning-studio/releases).
2. Extract it anywhere (e.g. `C:\Tools\`).
3. Run `MediaReconditioningStudio\MediaReconditioningStudio.exe`.

No installer, nothing to configure — user presets and the export history are
stored in `%APPDATA%\MediaReconditioningStudio\`.

> **Prerequisite for GIF / video / batch export:** FFmpeg must be on `PATH`.
> Easiest way on Windows: `winget install Gyan.FFmpeg` (then restart the app),
> or download a build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) and
> add its `bin\` folder to `PATH`. Verify with **Help → Check FFmpeg Status**.
> Image, text-overlay and canvas editing work **without** FFmpeg.

> ⚠️ The executable is **unsigned**, so Windows SmartScreen may show a warning
> on first launch — click **More info → Run anyway**. Check the file against
> the SHA-256 listed in the release notes.

## What you get

| # | Workspace | Scope |
| - | --------- | ----- |
| 1 | Image Processing | canvas, crop/resize/color, undo stack |
| 2 | Text Overlay | multiline, curved, styled text layers |
| 3 | GIF Studio | high-quality palette-based GIF export |
| 4 | Video Studio | reconditioning, titles, H.264/H.265/VP9 export |
| 5 | Batch Queue | folder/file batching for images + video |
| 6 | Background & Canvas | canvas backgrounds, compositing |
| 7 | Export History & Presets | export log, built-in/user presets, project recipes |
| 8 | Help | built-in How to Use guide with screenshots (F1) |

## Changelog

### v0.1.0-beta4 (2026-12-31) — beta-test bug fixes

**Image Processing:**

- **Fixed:** tool-pane controls no longer overflow or clip on smaller
  windows; every tool's controls fit and scroll cleanly.
- **Fixed:** pending (unapplied) edits in a tool pane are no longer
  silently dropped on export — they are committed as a single undoable
  step before the export runs.

**Text Overlay:**

- **Fixed:** rotated text now looks identical on the canvas and in the
  export — the view no longer double-rotates rotated layers.

**GIF Studio:**

- **New:** the Export panel shows a projected file size (e.g.
  `~14.3 MB`) before you export, updating live as you change trim, FPS,
  max width, colors or dithering — and a hint to lower **Max width**
  when the projection exceeds 25 MB. No more surprise 100 MB+ GIFs from
  noisy footage.

### v0.1.0-beta3 (2026-12-25) — Video Studio fixes + playback

**Video Studio:**

- **Fixed:** exporting with a pad/letterbox preset (e.g. 16:9) failed with
  a broken output file — the canvas was computed smaller than the frame
  instead of containing it.
- **Fixed:** a failed or cancelled export no longer leaves a partial
  output file behind (existing files are never touched).
- **New:** interactive crop box — drag to move, 8 handles to resize,
  rubber-band for a fresh selection; fully undoable (Ctrl+Z), matching
  Image Processing.
- **New:** playback — press ▶ to play the trimmed range on the canvas
  (preview decode, no audio), pause with ❚❚, drag the seek bar to scrub
  while paused or during playback. The crop box follows playback frames.
- **New:** Scale & Pad — with "Lock aspect ratio" checked, editing Width
  or Height auto-adjusts the other to the selected pad ratio (or the
  source ratio); changing the pad ratio refits the pair. The export info
  line now shows the output resolution, so scale/pad results are visible
  before exporting.

**Image Processing:**

- **New:** Fine Rotate in Transform — ±45° in 0.1° steps with live
  preview while you drag the slider; Apply commits an undoable step.
- **Fixed:** Color & Tone "Reset" left a stale preview; the panel now has
  a single "Cancel" that restores the committed image.

**Text Overlay:**

- **Fixed:** dragging a selected text layer no longer leaves a dotted-line
  trail along the drag path (the selection outline is now inside the
  item's repaint region).
- **Fixed:** curved text (arc up/down) no longer shifts left or clips its
  left edge at high bend angles — the ink is now centered on the layer
  position.
- **Fixed:** the background pill no longer distorts or gets clipped at
  high Padding / Corner Radius slider values.

**GIF Studio:**

- **Fixed:** the wide dead gap between the tool pane and the frame viewer
  at small window sizes — the splitter now opens exactly at the pane width.
- **Fixed:** long file paths / FFmpeg info no longer spill out of the tool
  pane on the Source tab; the informative labels wrap inside it instead of
  forcing a horizontal scrollbar.
- **Changed:** trimming is now frame-based — set the start/end frame with
  integer fields, or select a frame in the viewer and press **Set Start «**
  / **» Set End** instead of typing timestamps.
- **Changed:** removed the redundant Speed (%) slider — Target FPS alone
  controls playback speed (they multiplied into one frame delay anyway).
- **New:** Open Frames Folder… — build an animation from a folder of
  sequentially named frame images (natural numeric sort, e.g.
  frame_2.png before frame_10.png).
- **New:** Export Trimmed Frames… — save the frames inside the trim range
  as sequentially named PNGs (frame_0001.png, …) for external editing,
  then re-import the folder to rebuild the GIF (round trip).

### v0.1.0-beta2 (2026-12-25) — interactive crop box

**Image Processing:**

- Drag the crop selection box to move it (clamped to the picture).
- Drag any of the **8 handles** — 4 corners + 4 edge midpoints — to resize
  the box visually.
- X/Y/W/H fields stay in sync with the box in both directions, live while
  dragging.
- Aspect-ratio presets (1:1, 4:5, 16:9, …) lock the box while you drag.
- Proper hover cursors (move / horizontal / vertical / diagonal resize).
- Crop mode stays active after a rubber-band selection for immediate
  fine-tuning.

### v0.1.0-beta1 (2026-12-25) — first public beta

- All eight workspaces, undo stacks, presets and project recipes.
- Standalone Windows build (PyInstaller onedir), FFmpeg installed separately.

## Known limitations (beta)

- Windows x64 only; no macOS/Linux builds yet.
- Unsigned build → SmartScreen warning on first launch.
- FFmpeg required on `PATH` for GIF/video/batch export.

## Reporting feedback

Found a bug or have an idea? Open an issue — the
[Bug report](https://github.com/rameshwarsagar/media-reconditioning-studio/issues/new?template=bug_report.yml)
and [Feature request](https://github.com/rameshwarsagar/media-reconditioning-studio/issues/new?template=feature_request.yml)
forms guide you. See [`BETA_FEEDBACK.md`](BETA_FEEDBACK.md) for a suggested
test plan, or start a [Discussion](https://github.com/rameshwarsagar/media-reconditioning-studio/discussions).

## License

The application code is licensed under the MIT License — see
[`LICENSE`](LICENSE). The standalone build does not bundle FFmpeg; testers
install FFmpeg separately under its own license.
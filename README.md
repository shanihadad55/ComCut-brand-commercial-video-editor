<h1 align="center">Vince Video Editor</h1>

<p align="center"><strong>A browser-based editor for turning AI-generated clips into a branded video.</strong></p>

<p align="center">
  Frame-based timeline · Direct layer editing · MP4 export
</p>

<img src="media/editor.jpg" alt="Vince Video Editor with a selected logo, corner resize handles, and separate caption, video, and audio tracks" width="1280">

## Why I built it

A generated clip can be close to what you want and still need a shorter beat, a smaller logo, or one line of copy fixed. I built an editor that makes those specific changes possible after generation. The first project I used it on was the launch video for [Vince](https://github.com/shanihadad55/vince-showcase), an Israeli parking and driving assistant.

## What you can edit

- **Clips.** Reorder them on the timeline, trim by dragging an edge, split at the playhead, or remove a whole clip.
- **Captions.** Move them or change their duration on a dedicated track. Edit text with manual line breaks, apply brand colors, and resize or reposition it in the preview.
- **Graphic layers.** Select a logo or another prepared layer on the canvas and drag it or resize it from a corner. Raster footage is editable as a single clip. Individual elements inside it are editable when the project supplies them as separate layers.
- **Drafts.** Add notes tied to clips, undo and redo changes, and save the current edit locally before exporting an MP4.

## An edit in practice

<img src="media/resize-and-recolor.gif" alt="Side-by-side footage from the Vince title card before and after editing its logo size, line breaks, and text color" width="444">

Original render on the left. On the right, the logo is smaller and repositioned, the caption uses two lines, and the wordmark is yellow. The revised frame comes from a test MP4 exported by the editor.

## How it works

The project tracks source frame ranges for clips and stores captions and layer properties as editable data. A drag translates pixels on the timeline into frames. Dragging a resize handle changes the selected layer’s scale and position. The browser preview and the export use the same React layer components.

```mermaid
flowchart LR
  media["Source video"] --> canvas["Browser preview"]
  edits["Timeline and layer edits"] --> state["Project state"]
  state --> canvas
  state --> server["Local Node.js server"]
  media --> cuts["FFmpeg selects and joins clips"]
  server --> cuts
  cuts --> render["Remotion renders layers per frame"]
  server --> render
  render --> mux["FFmpeg combines picture and audio"]
  mux --> export["MP4 export"]
```

- **JavaScript, HTML, CSS and Canvas** handle interaction, the timeline, and the video preview.
- **React and Remotion** draw the graphics and captions for preview and export.
- **Node.js and esbuild** serve the local app, save project data, and bundle the preview.
- **FFmpeg and ffprobe** assemble clips, combine video and audio, and verify export duration and dimensions.

## Source code

The editor runs locally and the project source is kept private. This repository contains the project walkthrough and demo media.

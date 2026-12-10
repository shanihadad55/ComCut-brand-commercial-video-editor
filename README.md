<h1 align="center">Brand Commercial Video Editor</h1>

<p align="center"><strong>A browser-based video editor with frame-accurate editing and AI-generated motion graphics that match the brand.</strong></p>

<p align="center">
  Editable AI screens · Frame-based timeline · Direct layer editing · MP4 export
</p>

<p align="center">
  <img src="media/editor.jpg" alt="Brand Commercial Video Editor showing a generated bus card with grouped artwork and Hebrew text above the caption, video, and music tracks" width="1280">
</p>

## Why I built it

A generated clip can be close to what you want and still need a shorter beat, a smaller logo, or one line of copy fixed. I built an editor that lets me make those changes and generate new, editable motion graphics inside the same project. The first project I used it on was the launch video for [Vince](https://github.com/shanihadad55/vince-showcase), an Israeli parking and driving assistant.

## Generate an animated screen

Open **Add Screen** at the playhead, enter the exact caption and duration, and describe the look and movement in Hebrew or English. The local model chooses a layout, artwork, colors, and animation from the Vince brand assets and motion styles. The editor inserts the result as a clip with a separate text layer and selectable artwork, so you can revise the wording, move or resize the artwork, and trim or reorder the clip.

<p align="center">
  <img src="media/generation-dialog.png" alt="Add Screen dialog with a Hebrew caption, a duration of 2.5 seconds, and a prompt for a yellow bus sliding in from the right" width="380">
  <img src="media/brand-screen.gif" alt="The exported screen shows a yellow bus and Hebrew title sliding in from the right over a blue background with road markings" width="216">
</p>

I asked for a yellow bus to slide in from the right over a blue background with road markings. The animation shown here comes from the editor’s MP4 export.

## What you can edit

- **Timeline.** Drag the divider to give more space to the timeline or the video preview. Reorder clips, trim either edge, split at the playhead, remove a clip, or insert a title card of a specified duration. The editor also supports swapping frames, swapping captions, and realigning captions to clips.
- **Captions.** Move them or change their duration on a dedicated track. Use Enter to add a line break and Backspace at the start of a line to join it with the previous line. Apply the Vince palette, including green and red, or restore the original color. Use a shadow, outline, soft dark backdrop, or solid dark backing to improve contrast.
- **Canvas.** Drag or resize text, logos, and prepared artwork. Use Ctrl or Cmd to select multiple layers, scale them together, or group them. A vertical guide shows when the selection snaps to the center. The horizontal centering button keeps the selection at its current height. Individual elements in the footage are editable when the project supplies them as separate layers.
- **Logo motion.** Choose a wink, pop-in, glide, or hop for a supported Vince logo layer, and preview it on the canvas.
- **Drafts.** Add notes tied to clips, undo and redo changes, and save the current edit locally before exporting an MP4.

## An edit in practice

<p align="center">
  <img src="media/resize-and-recolor.gif" alt="Side-by-side footage from the Vince title card before and after editing its logo size, line breaks, and text color" width="444">
</p>

Original render on the left. On the right, the logo is smaller and repositioned, the caption uses two lines, and the wordmark is yellow. The revised frame comes from a test MP4 exported by the editor.

## How it works

The project stores frame ranges, captions, layer properties, and generated screen settings as editable data. A timeline drag translates pixels into frames. The local model returns structured design settings, and the browser preview and MP4 export use the same React components to draw the scene at each frame.

```mermaid
flowchart LR
  media["Source video"] --> canvas["Browser preview"]
  edits["Timeline and layer edits"] --> state["Project state"]
  prompt["Caption, duration and visual brief"] --> model["Local model"]
  model --> state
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
- **Qwen3 and llama.cpp** generate structured design settings locally.
- **FFmpeg and ffprobe** assemble clips, combine video and audio, and verify export duration and dimensions.

## Source code

The editor runs locally and the project source lives in a private project. This public repository contains the walkthrough and demo media.

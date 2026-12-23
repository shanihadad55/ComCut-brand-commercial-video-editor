<h1 align="center">
  <img src="media/comcut-banner.png" alt="ComCut" width="1280">
</h1>

<p align="center"><strong>A browser-based video editor for any brand.</strong></p>

<p align="center">
  Editable AI screens · Frame-based timeline · Direct layer editing · MP4 export
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=U-7Ho6c6L10"><strong>Watch a video made with ComCut</strong></a>
</p>

## Demo

https://github.com/user-attachments/assets/edc06171-5576-4ad5-9758-5486dfa1520a

## Why I built it

A generated clip can be close to what you want and still need a shorter beat, a smaller logo, or one line of copy fixed. I built ComCut to make those changes and create editable motion graphics in the same timeline.

## Example project — Vince launch video

The first project I edited in ComCut was the launch video for Vince, an Israeli parking and driving assistant. The walkthrough below uses that project’s footage, Hebrew captions, and brand assets.

**[Watch the finished launch video on YouTube](https://www.youtube.com/watch?v=U-7Ho6c6L10)** | [Explore the Vince project](https://github.com/shanihadad55/vince-showcase)

<p align="center">
  <img src="media/editor.jpg" alt="The Vince launch video project in ComCut, with a generated bus card and its Hebrew text selected as a group above the timeline" width="1280">
</p>

## Generate an animated screen

Open **Add Screen** at the playhead, enter the exact caption and duration, and describe the look and movement in Hebrew or English. A local model chooses the layout, artwork, colors, and animation. The demo uses Vince’s palette, illustrations, and motion styles. ComCut inserts the result as a clip with a separate text layer and selectable artwork, so you can revise the wording, move or resize the artwork, and trim or reorder the clip.

<p align="center">
  <img src="media/generation-dialog.png" alt="Add Screen dialog with a Hebrew caption, a duration of 2.5 seconds, and a prompt for a yellow bus sliding in from the right" width="380">
  <img src="media/brand-screen.gif" alt="The exported screen shows a yellow bus and Hebrew title sliding in from the right over a blue background with road markings" width="216">
</p>

I asked for a yellow bus to slide in from the right over a blue background with road markings. The animation shown here comes from the editor’s MP4 export.

## What you can edit

- **Timeline.** Drag the divider to give more space to the timeline or the video preview. Reorder clips, trim either edge, split at the playhead, remove a clip, or insert a title card of a specified duration. The editor also supports swapping frames, swapping captions, and realigning captions to clips.
- **Captions.** Move them or change their duration on a dedicated track. Use Enter to add a line break and Backspace at the start of a line to join it with the previous line. Apply a color from the project palette or restore the original color. Use a shadow, outline, soft dark backdrop, or solid dark backing to improve contrast.
- **Canvas.** Drag or resize text, logos, and prepared artwork. Use Ctrl or Cmd to select multiple layers, scale them together, or group them. A vertical guide shows when the selection snaps to the center. The horizontal centering button keeps the selection at its current height. Individual elements in the footage are editable when the project supplies them as separate layers.
- **Logo motion.** Preview a wink, pop-in, glide, or hop on supported logo layers. The demo uses the Vince mascot.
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

---
layout: default
title: FAQ
permalink: /metasnap/faq/
---

[Overview](/metasnap/) · [Installation](/metasnap/installation/) · [Usage](/metasnap/usage/) · [Settings](/metasnap/settings/) · [FAQ](/metasnap/faq/)

# FAQ

## Does MetaSnap end up in my game?

No. Its single module is declared as an **Editor** module, so it compiles into the Unreal
Editor only. It is never linked into a game target, contributes nothing to cooked or
packaged builds, and adds no content, no assets and no config entries to your project.

## Which platforms are supported?

Windows (Win64) and Linux (x86_64). The plugin's `PlatformAllowList` lists exactly those
two, so the editor on any other platform simply ignores the plugin.

## What geometry can I snap to?

Vertex positions are read from:

- **static meshes** — LOD0 render data,
- **skeletal meshes** — LOD0 render data,
- **BSP brushes** — the polygon vertices of the brush.

Landscape, spline meshes and procedurally generated geometry are not captured. An asset
that does not keep LOD0 render data in the editor produces no markers. An instanced static
mesh component contributes its base mesh at the component's own transform; per-instance
transforms are not expanded.

Actors qualify only when one of those components is actually rendered in a viewport
right now, so hidden actors, actors outside every viewport's view and streamed-out levels do
not compete for the marker budget. Of those actors, the **100 nearest the cursor** are
scanned.

## I get no markers at all. What do I check?

1. That a MetaSnap mode is actually active — the segmented **MetaSnap** toolbar toggle is
   lit, and the log category **MetaSnap** reports the mode state and the first capture
   count in the Output Log.
2. That you are not expecting **2D** in a perspective viewport — 2D only runs in
   orthographic viewports.
3. The distance cull: **Check Max Vertex Distance** with **Max Vertex Distance From Camera**
   (20000 units by default). Turn the check off to capture at any range.
4. The marker budget: **Highlighted Vertices Limit** (3500 by default) caps how many
   markers are drawn, nearest-first.
5. That the meshes are visible in the viewport — an actor culled from every view is not
   scanned.

## Why is the 2D button unavailable?

2D mode is tied to orthographic viewports, and it is never available while a game viewport
(PIE) is open. Switch the viewport to an orthographic view, or close the game viewport.
If a 2D viewport is switched back to perspective, the mode converts to 3D rather than
dropping out.

## Can I change the shortcuts?

Yes. **MetaSnap 3D** (`Alt+Shift+3`) and **MetaSnap 2D** (`Alt+Shift+2`) are ordinary editor
commands in a **MetaSnap** context under **Edit → Editor Preferences → Keyboard
Shortcuts**. The toolbar buttons work whatever you bind, or don't bind.

## Does it get in the way of normal editing?

MetaSnap is a mode, not a replacement for your selection or gizmo behaviour. Selection,
gizmo drags and camera movement work as they do with the mode off; hold **Alt** while
dragging to hand the drag entirely to the engine. The mode only reacts to left-clicks on
captured vertices or on an actor, and to the snap modifiers (**Ctrl+Alt**, **Ctrl+Shift**).

## Does MetaSnap change my level data?

Only when you tell it to. While the mode is active it can move the transform gizmo to an
anchor using a *temporary* pivot offset; that offset is restored when you deselect, pick a
new anchor, or leave the mode, and it is never saved into your level. The one action that
does write is **Set Pivot Point As Default**, which commits the current anchor as the
default pivot of every selected actor — as a single undoable operation, like any other
editor edit.

## Can I undo a snap?

Yes. Every MetaSnap action is a transaction: *MetaSnap: Pick Anchor Vertex*,
*MetaSnap: Snap to Vertex*, *MetaSnap: Snap to Vertex (Duplicate)* and
*MetaSnap: Set Default Pivot*. **Ctrl+Z** reverts the move along with the selection and
pivot changes the tool made with it.

## Where are the settings stored?

In **Edit → Project Settings → Plugins → MetaSnap**. They are saved as per-user editor
settings for your project rather than in your level or content, so they are local to your
machine and they do not travel with the project or appear in your content diffs.

## How is this different from the engine's built-in vertex snapping?

The engine's snapping moves what you already have selected, against the vertices of that
same actor or gizmo. MetaSnap captures the vertices of the surrounding level instead: you
pick an anchor on one mesh, preview your whole selection against a target vertex on another,
and commit an exact coordinate match. That is what makes seams close without rounding drift,
and it comes with the duplicate-and-snap and pivot-setting behaviour described on the
[usage page](/metasnap/usage/).

## Will snapping break at high coordinates?

MetaSnap works in world-space vertex coordinates and applies an exact delta, so the snap
itself does not introduce error. Very large world positions are still limited by Unreal
Engine's own single-precision transform handling — if a level is laid out far enough out
that the editor already jitters, snapping inherits that jitter rather than fixing it.

## Does it need any other plugin, or third-party assets?

No. All dependencies are engine modules. The marker graphics are generated by the plugin;
the optional **Marker Texture** is a setting you can point at one of your own assets, and
the plugin's own marker image lives in its `Resources` folder.

## How do I get support?

Support details are on the product's Fab page. Please include your engine version and the
**MetaSnap** log output from the Output Log when describing a problem.

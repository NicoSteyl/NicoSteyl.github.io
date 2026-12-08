---
layout: default
title: MetaSnap
permalink: /metasnap/
---

[Overview](/metasnap/) · [Installation](/metasnap/installation/) · [Usage](/metasnap/usage/) · [Settings](/metasnap/settings/) · [FAQ](/metasnap/faq/)

# MetaSnap — Vertex Snapping for the Unreal Engine Level Editor

![MetaSnap]({{ "/metasnap/assets/metasnap-icon.png" | relative_url }})

**Copyright Metatek Group (Pty) Ltd. All Rights Reserved.**

MetaSnap adds precise vertex snapping to the Unreal Engine level editor. Instead of
fighting the grid or nudging actors by eye, you pick an anchor vertex on your selection
and drop it exactly onto any other vertex in the level — static meshes, brushes and
skeletal meshes, at any zoom, in perspective or orthographic viewports.

It is a toggleable editor mode, not a separate tool palette: your normal selection,
gizmo and viewport behaviour keeps working while it is on.

## What it does

- **Vertex-to-vertex placement** — the anchor coordinate is matched to the target
  coordinate, so seams close with no floating-point drift.
- **Vertex markers** — markers appear on visible geometry near the cursor, nearest
  first, on static meshes (LOD0 render data), brushes and skeletal meshes.
- **Anchor and snap** — click a highlighted vertex to set the anchor; hold the snap
  modifier and click a target to move the whole selection onto it.
- **Duplicate and snap** — hold the duplicate modifier to copy the selection first,
  then snap the copies.
- **Wireframe placement preview** — a ghost of your selection's meshes at the target
  position, plus an anchor line from the cursor to the anchor while you hold a modifier.
- **Gizmo follows the anchor** — picking an anchor moves the transform gizmo there, so
  ordinary gizmo drags snap-move the selection too.
- **Temporary pivot offsets** — the gizmo can sit on a vertex without writing anything
  to your level; revert on deselect or mode exit, or commit it permanently from the
  right-click menu.
- **2D mode** — in orthographic viewports, snapping is constrained to the plane facing
  the viewer.
- **Full undo** — snaps, anchor moves, selection changes made by the tool and pivot
  commits all run in named editor transactions, so **Ctrl+Z** reverts them cleanly.
- **Project settings** — capture distance, marker count and size, marker texture,
  colors and preview options, saved as per-user editor settings for your project.

## Sixty-second start

1. In a level editor viewport, click the **3D** button in the **MetaSnap** toolbar
   toggle (or press **Alt+Shift+3**).
2. Left-click a highlighted vertex to set the anchor.
3. Hold **Ctrl+Alt** and left-click the vertex you want to snap onto.
4. **Ctrl+Z** undoes the snap.

Continue with the [usage guide](/metasnap/usage/) for the full control list.

## Contents

| Page | Covers |
|---|---|
| [Installation](/metasnap/installation/) | Engine and platform support, installing and enabling the plugin |
| [Usage](/metasnap/usage/) | Toolbar toggle, controls, anchoring, snapping, duplicating, pivots, 2D mode, undo |
| [Settings](/metasnap/settings/) | Every Project Settings option, category and default value |
| [FAQ](/metasnap/faq/) | Common questions about engine versions, packaged games, markers and pivots |

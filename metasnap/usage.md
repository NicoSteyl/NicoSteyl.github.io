---
layout: default
title: Usage
permalink: /metasnap/usage/
---

[Overview](/metasnap/) · [Installation](/metasnap/installation/) · [Usage](/metasnap/usage/) · [Settings](/metasnap/settings/) · [FAQ](/metasnap/faq/)

# Usage

## Turning the mode on

MetaSnap is an editor *mode*, so it lives next to the other mode toggles and leaves your
normal selection, gizmo and viewport behaviour working.

| Action | Control |
|---|---|
| Enable **3D** snapping | **3D** button in the **MetaSnap** viewport-toolbar toggle, or **Alt+Shift+3** |
| Enable **2D** snapping | **2D** button in the same toggle, or **Alt+Shift+2** (orthographic viewports only) |
| Turn it off | Click the active button again, or press the same chord |

The toolbar toggle is a single segmented control labelled **MetaSnap** whose tooltip reads
*MetaSnap vertex snapping: 3D or 2D*. The mode also appears in the viewport's mode dropdown
as **MetaSnap Vertex Snapping**.

The two commands are registered in MetaSnap's own command list, so you can re-bind them
under **Edit → Editor Preferences → Keyboard Shortcuts** in the **MetaSnap** context. The
toolbar buttons work regardless of any key binding.

## Controls

| Action | Control |
|---|---|
| Set the anchor on a vertex | Left-click a highlighted vertex marker |
| Set the anchor on an actor's pivot | Left-click the actor itself |
| Snap the selection onto a vertex | Hold **Ctrl+Alt**, left-click the target vertex |
| Duplicate the selection and snap the copies | Hold **Ctrl+Shift**, left-click the target vertex |
| Make the current anchor the actor's permanent pivot | Right-click a vertex → **MetaSnap → Set Pivot Point As Default** |
| Leave a gizmo drag to the engine | Hold **Alt** while dragging |

Everything else — selection, gizmo drags, camera movement, click-through to the engine —
behaves as it does with the mode off.

## The workflow

1. **Pick an anchor.** Left-click a highlighted vertex. The transform gizmo jumps to that
   vertex, and an anchor line runs from the cursor to the anchor while a snap modifier is
   held. The undo entry is *MetaSnap: Pick Anchor Vertex*.
2. **Preview the target.** Hold **Ctrl+Alt** (or **Ctrl+Shift** for duplicate) and move the
   cursor over the vertex you want to snap to. A wireframe ghost shows your selection's
   meshes at the target position before you commit.
3. **Commit.** Left-click. The whole selection moves so the anchor coordinate equals the
   target coordinate exactly — no rounding drift, so seams close. The undo entries are
   *MetaSnap: Snap to Vertex* and *MetaSnap: Snap to Vertex (Duplicate)*.
4. **Undo freely.** **Ctrl+Z** reverts the snap, and with it the selection and pivot
   changes the tool made along the way.

Because the gizmo sits on the anchor after step 1, an ordinary gizmo drag also becomes a
snap-move — which is often the fastest way to line something up once the anchor is set.

## Which vertices you get

- Markers are captured from **visible** static meshes (LOD0 render data), **brushes** and
  **skeletal meshes**.
- The **100 actors nearest the cursor** are scanned, and markers are drawn nearest-first, so
  the pick list stays relevant in large levels even when the marker budget is reached.
- Vertices beyond the camera distance limit (20000 units by default) are culled. See
  [Settings](/metasnap/settings/) to change or disable that.
- On Unreal Engine 5.8 the engine sprite material used for world-space sprite drawing is no
  longer available, so each marker is drawn as a world-space point with a view-aligned
  diamond ring in the marker color. Setting a **Marker Texture** draws your own texture over
  each captured vertex instead.

## Pivots

While the mode is active, MetaSnap can move the gizmo to the anchor with a *temporary* pivot
offset. Nothing is written to your level:

- Temporary offsets are restored when you deselect, leave the mode, or pick a new anchor.
- To keep a pivot, right-click a vertex and choose **Set Pivot Point As Default**. This
  commits the anchor as the default pivot of every selected actor as a single undoable
  operation (*MetaSnap: Set Default Pivot*).

Components attached with pivot behaviour follow the actor's pivot, so a temporary offset
shifts them until it is restored.

## 2D mode

2D mode is available only in an orthographic viewport and is never available while a game
viewport (PIE) exists. Snapping is constrained to the plane facing the viewer:

| View | Ignored axis |
|---|---|
| Top, Bottom | Z |
| Front, Back | Y |
| Left, Right | X |
| Angled orthographic view | the axis facing the viewer |

If you switch an active 2D viewport back to perspective, the mode converts to 3D instead of
dropping out.

## Troubleshooting the mode

MetaSnap logs to the **MetaSnap** category in the Output Log: mode state, marker texture
loading and the first capture count. If markers look missing, check that the viewport is
orthographic before expecting **2D**, and check the distance-culling settings.

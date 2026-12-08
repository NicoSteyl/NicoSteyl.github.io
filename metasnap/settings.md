---
layout: default
title: Settings
permalink: /metasnap/settings/
---

[Overview](/metasnap/) · [Installation](/metasnap/installation/) · [Usage](/metasnap/usage/) · [Settings](/metasnap/settings/) · [FAQ](/metasnap/faq/)

# Settings

Open **Edit → Project Settings → Plugins → MetaSnap**. The section is titled **MetaSnap**
with the description *Precise vertex snapping for the level editor*.

Values are stored in your project's `EditorPerProjectUserSettings.ini`, so they are local to
your machine and project — they do not travel with the project file to another workstation.

## Vertex Capture

| Option | Default | What it does |
|---|---|---|
| **Check Max Vertex Distance** | `true` | Culls captured vertices that are farther from the camera than the limit below. |
| **Max Vertex Distance From Camera** | `20000` (cm, minimum `1`) | Vertices farther than this from the camera are not captured. |

## Vertex Markers

| Option | Default | What it does |
|---|---|---|
| **Highlighted Vertices Limit** | `3500` (minimum `1`) | Maximum number of vertex markers drawn per viewport frame. |
| **Marker Size** | `10` (minimum `1`) | Marker size in world units at unit screen scale. |
| **Snap Marker Color 3D** | azure blue `(0, 127, 255)` | Colour of vertex markers in 3D mode. |
| **Snap Marker Color 2D** | green | Colour of vertex markers in 2D mode. |
| **Marker Texture** | none | Optional texture drawn over each captured vertex instead of the built-in ring marker. |

## Placement Preview

| Option | Default | What it does |
|---|---|---|
| **Enable Preview Actors** | `true` | Draws the wireframe placement preview while a snap modifier is held. |
| **Preview Line Thickness** | `3` (minimum `0.1`) | Thickness of the wireframe preview lines. |
| **Preview Vertices Limit** | `25000` (minimum `1`) | Maximum number of wireframe line vertices drawn per frame. |

## Anchor Line

| Option | Default | What it does |
|---|---|---|
| **Snap Line Color** | azure blue `(0, 127, 255)` | Colour of the anchor-to-cursor line while snapping. |
| **Snap With Duplicate Line Color** | violet `(130, 60, 255)` | Colour of that line while snapping with duplication. |
| **Snap Line Thickness** | `5` (minimum `0.1`) | Thickness of the anchor-to-cursor line. |

## Tuning notes

- **Large levels.** Lower **Highlighted Vertices Limit** and **Preview Vertices Limit**, or
  tighten **Max Vertex Distance From Camera**, if you want a lighter viewport. Markers are
  drawn nearest-first, so reducing the budget drops the distant ones first.
- **Working close up.** Raise or disable distance culling so vertices right in front of the
  camera are always available, and increase **Marker Size** for easier picking.
- **Your own marker art.** **Marker Texture** takes any `Texture2D`. Because UE 5.8 no longer
  provides the engine sprite material for world-space sprite drawing, markers are otherwise
  drawn as a point plus a diamond ring in the marker color.
- **Turn the ghosts off.** **Enable Preview Actors** off keeps the anchor line and the snap
  itself, but hides the wireframe placement preview.

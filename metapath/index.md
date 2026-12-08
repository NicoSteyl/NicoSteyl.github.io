---
layout: default
title: MetaPath
permalink: /metapath/
---

[Overview](/metapath/) · [Installation](/metapath/installation/) · [User guide](/metapath/user-guide/) · [Editing tools](/metapath/editing-tools/) · [Events](/metapath/events/) · [Blueprint API](/metapath/blueprint-api/)

# MetaPath — Spline Traversal Toolkit for Unreal Engine 5

![MetaPath]({{ "/metapath/assets/metapath-icon.png" | relative_url }})

**Copyright Metatek Group (Pty) Ltd. All Rights Reserved.**

MetaPath moves actors along spline paths with configurable speed, easing, banking and
event triggers — plus a full in-viewport editing toolset. Add a spline component to an
actor and shape the path, then add a mover component to any other actor and point it at
that path. Everything about the journey — speed, bank angles, easing, repeat behaviour
and named events — is authored on the path itself and edited by clicking the keys
directly in the level viewport.

## What it does

- **Movement** — constant speed, a speed curve (distance→speed, or time→distance), or a
  fixed journey duration shaped by one of thirteen easing profiles.
- **Repeat behaviour** — `Rewind`, `Restart` and `Bounce`, with additive or multiply
  modulation over a base value.
- **Orientation, decoupled from translation** — follow the spline tangent, drive from an
  auto-generated bank curve, look at a target actor, or let other components receive
  location, rotation and roll updates separately.
- **Runtime control** — pause, resume, reverse, jump to a distance, reduced tick
  interval, and physics teleport for simulated actors.
- **Auto-banking** — bank keys generated from the spline geometry, with clamping and
  five interpolation styles (`Constant`, `Linear`, `QuatLerp`, `Cubic`, `Cubic Flat`).
- **Events** — named points at a distance, filtered by travel direction and fire count,
  with optional payload objects and bindable Blueprint delegates.
- **In-viewport editing** — select, drag, rotate and delete bank, speed and event keys in
  the level viewport; generate the bank curve from a details panel button.
- **Mirrored paths** — optional X-mirroring with mirrored position helpers in the API.

## Modules

| Module | Type | Purpose |
|---|---|---|
| `MetaPath` | Runtime | Components, curves, events, movement logic |
| `MetaPathEditor` | Editor | Visualizer, details tools, curve editor tab, shortcuts |

## Core classes

- **`UMetaPathSplineComponent`** — a `USplineComponent` with editor drawing, optional
  X-mirroring, and per-path bank/speed/event data.
- **`UMetaPathMoverComponent`** — drives an actor along a path: constant or eased speed,
  speed curves, rotation following / bank curves / look-at, repeat modes, event
  triggers, tick-period control, physics teleport and the Blueprint API.
- **`FMetaPathBankCurve`** — auto-bank key curve with tangent-based angle measurement,
  clamping and five interpolation styles.
- **`FMetaPathEventTriggerList`** — named distance triggers with direction and fire-count
  filters and bindable `UMetaPathEventDelegate` objects.

## Sixty-second start

1. Add a **MetaPath Spline** component to an actor and shape it.
2. Add a **MetaPath Mover** component to any other actor.
3. On the mover, set *Path Owner* to the actor holding the spline.
4. Press Play — the actor travels the path.

Continue with the [user guide](/metapath/user-guide/) for the full workflow.

## Contents

| Page | Covers |
|---|---|
| [Installation](/metapath/installation/) | Engine and platform support, installing and enabling the plugin |
| [User guide](/metapath/user-guide/) | Path and mover setup, speed, easing, banking, orientation, repeat modes |
| [Editing tools](/metapath/editing-tools/) | Viewport manipulation, MetaPath Tools, curve editor, shortcuts, display settings |
| [Events](/metapath/events/) | Event points, direction and fire-count filters, payload objects, binding in Blueprint |
| [Blueprint API](/metapath/blueprint-api/) | Every Blueprint-visible node, delegate and enum |

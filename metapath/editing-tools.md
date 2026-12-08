---
layout: default
title: Editing tools
permalink: /metapath/editing-tools/
---

[Overview](/metapath/) · [Installation](/metapath/installation/) · [User guide](/metapath/user-guide/) · [Editing tools](/metapath/editing-tools/) · [Events](/metapath/events/) · [Blueprint API](/metapath/blueprint-api/)

# Editing tools

The `MetaPathEditor` module exists so you never have to type a distance number into a
text field. Bank keys, speed keys and event points are drawn on the path in the level
viewport and manipulated directly.

## Working with keys in the viewport

Select the actor holding the **mover** component, and:

- **Click** a bank key, speed key or event point to select it. Selected keys draw in the
  *selected* colour.
- **Drag** to move a key along the path.
- **Rotate** a bank key to change its angle by eye.
- **Right-click** for numeric entry and **Delete**.

> The keys belong to whichever side owns the data. While the *path* actor is selected you
> edit the path's own curve; while the *mover* is selected you edit that mover's override
> curve (when **Override Bank Curve** / **Own Speed Curve** / **Override Events** is on).
> Only one side can be edited at a time.

## MetaPath Tools

The **MetaPath Tools** category in the details panel offers:

| Control | Effect |
|---|---|
| **Follow Path** | Combo listing every spline on the path actor — pick the path this mover follows without hunting for the property |
| **Add Event Point** | Inserts an event point 10 units along the path |
| **Add Speed Key** | Inserts a speed key at one fifth of the path length |
| **Add Bank Key** | Inserts a bank key at one fifth of the path length |
| **Generate Bank Curve** | Recomputes every bank key from the current path shape. Turns **Follow Rotation** off and **Use Bank Curve** on |
| **Curve Editor** | Opens the interactive speed and bank curve editor in its own tab |
| **Keep curve editor open** toggle | Re-opens the curve editor automatically whenever this mover is selected |

`Generate Bank Curve` regenerates the whole curve, so any keys you placed by hand are
removed. That is why automatic regeneration is opt-in: **Auto Recalculate Bank** if you
want it, and **Keep Bank Keys Relative** to preserve hand-authored keys when the path
shape changes.

## Curve editor

Speed and bank curves are ordinary editable curve keys, in a tab of their own rather than
buried in the details panel. Journey-time labels (the red time-above-path markers) show
when each key is reached on the current speed settings; **Hide Journey Info** turns them
off.

## Shortcuts

| Shortcut | Effect |
|---|---|
| **Alt+P** | Pin the current actor selection, so the selection does not move out from under you while clicking keys |
| **Alt+O** | Select the mover component of the currently selected actor |

Both are registered as commands, so you can rebind them in
**Editor Preferences → Keyboard Shortcuts** under the MetaPath entries.

## Display settings

Every data set has its own display struct, so you can tune how much is drawn without
affecting the others.

**Path** (`MetaPath|Display`) — visible when selected / unselected, path colour, point
colour, line thickness, point size.

**Bank** (`MetaPath|Bank`) — hide keys, key colour, selected colour, axes scale, hit proxy
size.

**Speed** (`MetaPath|Speed`) — hide keys, hide labels, key colour, hit proxy size, an
optional sprite texture drawn instead of a plain point, and **Colour Code By Speed**, which
tints the path line between a slow colour and a fast colour so the speed profile is
visible at a glance.

**Events** (`MetaPath|Events`) — hide points, hide labels, point colour, hit proxy size,
optional sprite texture.

The plugin installs no content into your project, so all marker drawing is generated
geometry. If you prefer icon markers, plug any `UTexture` into the sprite fields.

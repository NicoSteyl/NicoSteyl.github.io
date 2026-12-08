---
layout: default
title: Installation
permalink: /proceduralgait/installation/
---

[Overview](/proceduralgait/) · [Installation](/proceduralgait/installation/) · [Usage](/proceduralgait/usage/) · [Node Reference](/proceduralgait/node-reference/) · [FAQ](/proceduralgait/faq/)

# Installation

## Requirements

| | |
|---|---|
| **Engine** | Unreal Engine 5.8 |
| **Platforms** | Windows (Win64), Linux (x86_64) |
| **Dependencies** | Engine modules only — no other plugins, no third-party code or assets |
| **Language** | C++ plugin, full source included |
| **Content** | Installs no content into your project |

Procedural Gait has two modules:

- **`ProceduralGait`** (type `Runtime`) — the solver and the AnimGraph node. This is the part
  that runs in a packaged game, so it is compiled into your game targets, not just the editor.
- **`ProceduralGaitEditor`** (type `UncookedOnly`) — the AnimGraphNode and its compile-time
  validation. It lives in the editor and uncooked builds only; it adds nothing to a cooked or
  shipping build.

Both modules declare a `PlatformAllowList` of Windows (Win64) and Linux, so the editor on any
other platform simply ignores the plugin.

## Install

1. Copy the `ProceduralGait` folder into your project's `Plugins` directory:

   ```
   <YourProject>/Plugins/ProceduralGait/
       ProceduralGait.uplugin
       Resources/
       Source/
       Config/
   ```

   Alternatively place it in an engine-level `Engine/Plugins` directory to make it available
   to every project.

2. Open your project in the editor and go to **Edit → Plugins**. Procedural Gait appears in
   the **Animation** category, enabled by default. If it is not picked up automatically, add
   the entry to your `.uproject`:

   ```json
   "Plugins": [
       { "Name": "ProceduralGait", "Enabled": true }
   ]
   ```

3. Restart the editor when prompted.

4. The plugin ships as source, so the editor compiles it on first load. Its only dependencies
   are engine modules — `Core`, `Engine` and `AnimGraphRuntime` for the runtime module (plus
   `CoreUObject`), and `AnimGraph`, `BlueprintGraph` and `UnrealEd` for the editor module.

## Verify the install

- **Edit → Plugins** shows **Procedural Gait** as enabled under *Animation*.
- In an AnimBlueprint, the **Add** menu's search finds **Procedural Gait** (try *gait*, *walk*,
  *feet*, *quadruped*); it is a skeletal control node you can drop before **Output Pose**.
- The **Output Log** has a **LogProceduralGait** category, which the node writes to when it
  builds and when it warns about a setup problem.

## Uninstall

Disable the plugin in **Edit → Plugins**, restart the editor, then delete the
`Plugins/ProceduralGait` folder. Procedural Gait writes nothing into your project's content or
config, so removing it leaves no residue behind.

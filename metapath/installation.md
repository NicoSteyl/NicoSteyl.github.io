---
layout: default
title: Installation
permalink: /metapath/installation/
---

[Overview](/metapath/) · [Installation](/metapath/installation/) · [User guide](/metapath/user-guide/) · [Editing tools](/metapath/editing-tools/) · [Events](/metapath/events/) · [Blueprint API](/metapath/blueprint-api/)

# Installation

## Requirements

| | |
|---|---|
| **Engine** | Unreal Engine 5.8 |
| **Platforms** | Windows (Win64), Linux (x86_64), Android (arm64 and x64) |
| **Dependencies** | Engine modules only — no other plugins, no third-party code or assets |
| **Language** | C++ plugin, fully usable from Blueprint |
| **Content** | Installs no content into your project |

The `MetaPath` runtime module compiles for Win64 (editor and game targets, Development
and Shipping), Linux x86_64 (game targets, Development and Shipping) and Android
(arm64 and x64 game targets). `MetaPathEditor` is declared for Windows and Linux;
Android has no editor target, so the runtime module is the complete picture there.

## Install

1. Copy the `MetaPath` folder into your project's `Plugins` directory:

   ```
   <YourProject>/Plugins/MetaPath/
       MetaPath.uplugin
       Resources/
       Source/
   ```

   Alternatively place it in an engine-level `Engine/Plugins` directory to make it
   available to every project.

2. Open your project in the editor and go to **Edit → Plugins**. MetaPath appears in the
   **Movement** category. Make sure it is enabled.

3. Restart the editor when prompted.

4. Because the plugin ships as source, the editor builds it on first load. If you build
   for a packaged target, the normal build handles it — no extra steps.

## Verify the install

- **Edit → Plugins** shows **MetaPath** as enabled under *Movement*.
- The **Components** panel offers **MetaPath Spline** and **MetaPath Mover** when adding a
  component to an actor.
- The Blueprint palette offers a **MetaPath** category with the nodes listed in the
  [API reference](/metapath/blueprint-api/).

## Uninstall

Disable the plugin in **Edit → Plugins** and restart the editor, then delete the
`Plugins/MetaPath` folder. The plugin writes nothing into your project's content, so
there is nothing else to clean up — except any actors that reference its components,
which you will want to remove first.

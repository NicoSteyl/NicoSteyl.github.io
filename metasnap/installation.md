---
layout: default
title: Installation
permalink: /metasnap/installation/
---

[Overview](/metasnap/) · [Installation](/metasnap/installation/) · [Usage](/metasnap/usage/) · [Settings](/metasnap/settings/) · [FAQ](/metasnap/faq/)

# Installation

## Requirements

| | |
|---|---|
| **Engine** | Unreal Engine 5.8 |
| **Platforms** | Windows (Win64), Linux (x86_64) |
| **Dependencies** | Engine modules only — no other plugins, no third-party code or assets |
| **Language** | C++ plugin, full source included |
| **Content** | Installs no content into your project |

MetaSnap has a single module, `MetaSnap`, of type `Editor`, declared for Windows (Win64)
and Linux. It compiles into the Unreal Editor only: it is never linked into a game or
packaged target, so it adds nothing to your cooked or packaged builds.

## Install

1. Copy the `MetaSnap` folder into your project's `Plugins` directory:

   ```
   <YourProject>/Plugins/MetaSnap/
       MetaSnap.uplugin
       Resources/
       Source/
   ```

   Alternatively place it in an engine-level `Engine/Plugins` directory to make it
   available to every project.

2. Open your project in the editor and go to **Edit → Plugins**. MetaSnap appears in the
   **Editor** category, enabled by default.

3. Restart the editor when prompted.

4. The plugin ships as source, so the editor compiles it on first load. That first
   compile takes a moment; after it, no further build steps are needed.

## Verify the install

- **Edit → Plugins** shows **MetaSnap** as enabled under *Editor*.
- The level editor viewport toolbar shows a segmented **MetaSnap** toggle with **3D** and
  **2D** buttons. Its tooltip reads *MetaSnap vertex snapping: 3D or 2D*.
- **Edit → Editor Preferences → Keyboard Shortcuts** contains a **MetaSnap** context with
  **MetaSnap 3D** and **MetaSnap 2D**.
- **Edit → Project Settings → Plugins → MetaSnap** shows the options listed on the
  [settings page](/metasnap/settings/).

## Uninstall

Disable the plugin in **Edit → Plugins** and restart the editor, then delete the
`Plugins/MetaSnap` folder. MetaSnap writes nothing into your project's content and its
temporary pivot offsets are never saved to your level, so there is nothing else to clean
up.

# ha-pixel-retro-theme
Retro pixel-style theme for Home Assistant. A crisp retro-pixel & monospace theme for **Home Assistant**, designed with sharp corners, monospace typography, hard offset shadows, and native support for both **Dark** and **Light** modes.

## Features

- **Dual Mode Support (`dark` & `light`)**:
  - **Dark Mode**: Neon accents (`#ffca28`, `#ff3d71`, `#00e5ff`) over deep obsidian (`#0b0b0f` / `#14141a`) with crisp borders and subtle offset shadows.
  - **Light Mode**: Warm cream paper (`#f4efe6` / `#fffdf7`) and high-contrast ink (`#111111`) with tactile pixel borders and shadows.
- **Monospace Typography**: Uses system monospace stacks with `JetBrains Mono` / `SF Mono` preference and bold headings (`800`).
- **Clean Geometry**: Tight `4px` / `2px` border radii and balanced grid/stack spacing.

## Installation

### Option 1: Manual Installation

1. Ensure themes are enabled in your `configuration.yaml`:
   ```yaml
   frontend:
     themes: !include_dir_merge_named themes

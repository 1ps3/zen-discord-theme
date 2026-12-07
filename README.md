# Zen Compact — Stealth Obsidian (Vencord Theme)

A Zen Browser Compact Mode + **Stealth Obsidian** dark-default Discord theme for Vencord, with offline-bundled Studio variable fonts (`Studio Inter`, `Studio Space Grotesk`, `Studio JetBrains Mono`).

## Features

- **Zen Outer Bezel & Rounded Viewport**: Matte-black `#060607` `8px` outer bezel framing an `8px`-rounded `#0d0d0f` chat viewport with a full-width draggable top window bar.
- **Floating Hover Drawers (GPU-Composited)**:
  - **Left Edge**: Slides out floating squircle server rail, channel/DM list, and bottom profile/settings/activity panel.
  - **Right Edge**: Slides out floating squircle member list / DM profile / Active Now drawer without popping open on channel switches.
  - **Top-Left Channel Pill**: Compact pill showing the active channel name that expands on hover for search, pins, threads, and toolbar actions.
- **Stealth Obsidian Chat UI**:
  - Flush-left **Spineless Terminal Burst** message layout with inline `18px` squircle avatars, `13px` Studio Inter, tabular JetBrains Mono timestamps, and hairline date dividers.
  - `6px`-squircle Stealth Obsidian reaction pills with subtle cyan active glow and matching add-reaction button.
  - `9px`-squircle floating message composer.
- **Top-Right Voice Card & Quick Controls**:
  - Floats your active voice channel title, live participant roster (scrollable above 8 users), and 4 pinned quick-control shortcuts (**Mute**, **Deafen**, **Share Screen**, **Disconnect**).
  - Stays visible across servers and DMs as a compact channel + 4-shortcut pill while keeping your profile/settings panel docked in the left sidebar.
- **Self-Contained Offline Fonts**: All custom WOFF2 fonts are Base64-embedded directly in the CSS so the theme works identically everywhere with zero external font requests.

---

## Installation (Vencord)

### Option 1: Online Themes (Recommended — Auto-Updates)
1. Open Discord → **User Settings** → **Vencord** → **Themes** → **Online Themes**.
2. Paste this raw GitHub URL on a new line:
   ```text
   https://raw.githubusercontent.com/1ps3/zen-discord-theme/main/zen-compact.theme.css
   ```
3. Reload Discord (`Ctrl + R`) if it doesn't apply immediately.

### Option 2: Local Themes Folder
1. Download [`zen-compact.theme.css`](https://raw.githubusercontent.com/1ps3/zen-discord-theme/main/zen-compact.theme.css).
2. Open Discord → **User Settings** → **Vencord** → **Themes** → **Open Themes Folder**.
3. Move `zen-compact.theme.css` into that folder and toggle **Zen Compact — Stealth Obsidian** on.

---

## Tips
- **Discord Appearance**: Set Discord to **Dark** or **Onyx** mode (`Settings → Appearance`) for the cleanest match.
- **Right Sidebar**: Keep Discord's **Show Member List** toggle enabled so hovering the right edge reveals it.
- **Customization**: Edit the `:root` variables near the top of `zen-compact.theme.css` to tweak bezel width, corner radius, drawer hover delay (`--zen-open-delay`), or voice card dimensions.

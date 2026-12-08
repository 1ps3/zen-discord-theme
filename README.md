# Zen Compact — Human Interface v3 (Vencord Theme)

A Zen Browser Compact Mode + **Human Interface Kit v3** dark-default Discord theme for Vencord, with offline-bundled Studio variable fonts (`Studio Inter`, `Studio Space Grotesk`, `Studio JetBrains Mono`) and automatic `Geist` / `Geist Mono` preference when installed locally.

## Features

- **Soft Floating Inset Canvas**: `#101014` `10px` outer shell framing a `13px`-rounded `#0c0c0f` chat canvas with a crisp single hairline border and full-width draggable top window bar (zero sharp chrome dividers).
- **Floating Hover Drawers (GPU-Composited)**:
  - **Left Edge**: Slides out floating server rail, channel/DM list with quiet `#2e2e36` elevated active pills and Title Case headers, and bottom profile/settings/activity card.
  - **Right Edge**: Slides out floating member list / DM profile / Active Now drawer with subtle overhead neutral sheen and `.hi-eyebrow` group labels without popping open on channel switches.
  - **Top-Left Channel Pill**: Neutral `#161618` pill with subtle overhead sheen showing the active channel name that expands on hover for search, pins, threads, and toolbar actions.
- **Human Interface v3 Chat UI**:
  - Flush-left **Spineless Terminal Burst** message layout with inline `18px` squircle avatars, `13px` body copy, tabular monospace timestamps, and `.hi-eyebrow` date dividers.
  - **Ghost Emoji + Corner Counter Badge** reactions skinned with Apple flat matte hover pills, `#2e2e36` elevated counter badges, subtle cyan active tint, and tactile `1px` push.
  - Quiet recessed `11px`-rounded message composer well, opaque rounded context menus, and expand-on-use auto-hiding scrollbars (`3px` wake → `7px` hover pill).
- **Top-Right Voice Card & Quick Controls**:
  - Earned emerald top radial glow card floating your active voice channel title, live participant roster (scrollable above 8 users), and 4 flat matte Apple-style quick-control shortcuts (**Mute**, **Deafen**, **Share Screen**, **Disconnect**).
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

# home-tv-default Theme

The saved baseline theme for this Xiaomi Mi TV (`MiTV-AXSO0`, Android 9).

---

## Features

* **Dock Apps**: 6 apps in a floating frosted-glass dock:
  1. Netflix (`com.netflix.ninja`)
  2. YouTube (`com.google.android.youtube.tv`)
  3. Prime Video (`com.amazon.amazonvideo.livingroom`)
  4. Disney+ Hotstar (`in.startv.hotstar`)
  5. JioTV+ (`com.jio.media.jiotvplus`)
  6. SonyLIV (`com.sonyliv`)
* **Dock Position**: Bottom resting (`rows_below_dock: 0`), clean view.
* **App Drawer**: Pressing **Down** on the remote brings up all remaining apps in a 6-column grid. Pressing **Up** returns to the dock.
* **Dock Styling**: `dock_glass: true`, `dock_even_padding: true`, `ambient_glow: true`, `sky_intensity: 40`.
* **Background**: Pitch dark `#05070C` (saves GPU memory).
* **Buttons**: Round icon-only buttons for Inputs, Wi-Fi, and Settings.

---

## How to Apply
```bash
cd ~/Desktop/my-tv
./switch_theme.sh home-tv-default
```

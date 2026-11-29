# home-tv-default Theme

The saved baseline theme for this Xiaomi Mi TV (`MiTV-AXSO0`, Android 9).

---

## Features

* **Dock Apps**: 6 apps in a floating frosted-glass dock:
  1. YouTube (`com.google.android.youtube.tv`)
  2. Prime Video (`com.amazon.amazonvideo.livingroom`)
  3. Netflix (`com.netflix.ninja`)
  4. JioHotstar (`in.startv.hotstar`)
  5. JioCinema (`com.jio.media.stb.ondemand`)
  6. Airtel Xstream (`tv.airtel.xstream.tvapp`)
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

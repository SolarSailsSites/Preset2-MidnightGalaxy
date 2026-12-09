# Preset2-MidnightGalaxy

A lightweight bio and gallery website template built with vanilla HTML, CSS, and JavaScript. Designed to run smoothly on both older phones and desktop browsers without heavy libraries or platform watermarks.

**Live Demo:** [[Live Demo URL](https://solarsailssites.github.io/Preset2-MidnightGalaxy/)] 

## How It Works

- **256x144 Canvas Engine:** Instead of loading heavy video loops or large images, the background is drawn pixel-by-pixel onto a downscaled `256x144` HTML5 canvas (`ImageData` buffer) and upscaled with `image-rendering: pixelated`. Keeping the internal resolution small keeps CPU and battery usage low on older mobile hardware.
- **Locked 60 FPS Loop:** Uses a `requestAnimationFrame` delta-time accumulator with frame-spike clamping so the animation runs at the exact same speed regardless of monitor refresh rate.
- **No Frameworks:** Built strictly with plain `index.html`, `style.css`, and `script.js` so pages load fast even on slow mobile data.
- **UI & Controls:** Includes a glassmorphic bio card, **About** and **Gallery** tabs, an in-card image viewer, and a focus toggle (click the background or press `Space`, `Esc`, or `H` to hide the card and view the full background).
- **Custom Icon:** Browser tab icon drawn by hand in Aseprite.

## Files

- `index.html` - Page layout, bio/gallery tabs, and image modal
- `style.css` - Glasscard styling, 2-column gallery grid, and mobile/PC responsive layout
- `script.js` - Procedural background renderer, 60 FPS loop, tab switching, and modal logic

---
© 2026 SolarSailsSites. All Rights Reserved. Please keep the footer credit intact and do not resell or redistribute the raw code.

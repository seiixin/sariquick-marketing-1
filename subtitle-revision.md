Update the subtitle/caption bar component to use a bold, high-impact TikTok/Reels-style kinetic caption system instead of the thin, small text inside the rounded dark pill.

SUBTITLE STYLE & VISUALS:
- Remove the dark rounded pill/box background behind the subtitles so the text floats cleanly over the scene.
- Typography: Use a thick, chunky sans-serif font weight (`font-weight: 800` or `900`, e.g., Montserrat, Plus Jakarta Sans ExtraBold, or Inter Black).
- Font Size: Significantly larger and punchier (`clamp(1.6rem, 4.2vw, 2.6rem)`), centered, max 1–2 short lines at a time (`line-height: 1.15`).
- Readability without a box: Pure white text (`#FFFFFF`) with a strong dark text stroke/shadow (`text-shadow: 0 4px 12px rgba(0,0,0,0.85), 0 0 2px rgba(0,0,0,0.95);` or `-webkit-text-stroke: 1.5px rgba(0,0,0,0.85)`).

ANIMATION (SMOOTH LEFT-TO-RIGHT REVEAL / KARAOKE STYLE):
- Split each subtitle line into individual word `<span>` elements (or animate a `linear-gradient` mask across the text).
- As each scene plays, animate the words smoothly from left to right:
  1. Each word starts slightly dimmed (`opacity: 0.35`, subtle `translateX(-6px)`) OR with a soft gray base color (`rgba(255,255,255,0.45)`).
  2. Smoothly sweep/highlight from left to right to pure solid white (`#FFFFFF`, `opacity: 1`, `translateX(0)`).
  3. Optionally give the currently spoken/active keyword a quick pop scale (`transform: scale(1.06)`) and/or a subtle brand-color highlight (`#10B981` emerald green) for punchy emphasis words like "Receipt to Inventory", "Easy POS", and "Utang Tracker".
- Timing: Use a smooth cubic-bezier easing (`cubic-bezier(0.22, 1, 0.36, 1)`) synced to the duration of each scene so the sweep feels natural like CapCut/TikTok auto-captions.
- Position: Keep it anchored cleanly near the bottom safe zone (`bottom: 6%` to `8%`), centered, with enough breathing room so it doesn't overlap the UI cards.
Fix layout collisions and TikTok safe-zone spacing across all 7 scenes while keeping the current dark grid, emerald accents, and UI mockups:
1. Reserve a bottom caption safe zone (padding-bottom on the scene stage or lift cards up by ~12–18% during Scenes 2, 3, 5, and 6) so subtitles NEVER overlap buttons, tables, or ledger rows.
2. Cap captions to max 2 short lines (split longer lines into sequential beats) and keep them inside the vertical video safe area.
3. Fix the top-left scene counter (`01 / 07`–`07 / 07`) with its own non-overlapping header slot/z-index so it never touches badges or eyebrow labels.
4. In Scene 1, slightly brighten the floating chips/badges and add subtle edge contrast so they pop before snapping into the grid.
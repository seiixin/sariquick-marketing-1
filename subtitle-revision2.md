Edit `.kiro\notes\marketing\index.html` and strictly follow these rules. Do NOT revert to "Upload, review, approve" or "Ikaw pa rin ang may final say" in the subtitles.

1. Hard-ban those old phrases from the caption renderer:
   - FORBIDDEN in subtitles: "Upload receipt -> Review -> Approve", "Upload, review, approve", "Ikaw pa rin ang may final say".
   - Keep the "Upload receipt -> Review -> Approve" text ONLY inside the visual UI mockup/button if needed, NOT as the spoken/subtitle line.

2. Use this EXACT chunked subtitle array for Scene 2 (index 1, 0:06–0:17):
   [
     "Meron tayong AI para diyan!",
     "Upload mo lang ang resibo,",
     "i-review ang draft ng AI,",
     "i-edit kung kailangan,",
     "at i-approve!"
   ]

3. Use this EXACT chunked subtitle array for Scene 3 (index 2, 0:17–0:28) so the lead-in stays first even if it feels slightly repetitive:
   [
     "Sabihin mo lang ang kailangan mo—",
     "i-update ang stocks",
     "at sabihin kung ano ang low stocks."
   ]

4. Keep the chunked/beat-based renderer active for ALL 7 scenes (delete the old single-string `captions` fallback so nothing can roll back to it). Each beat must stay 1–2 short lines max inside the bottom safe zone, with `padding-bottom` on the stage so the table rows and "Review -> Approve" button stay visible[cite: 7, 8].
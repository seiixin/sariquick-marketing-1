Create a single-file, responsive web app (HTML, CSS, and Vanilla JS in one file) that acts as a 60-second animated commercial video for "SariQuick POS" — designed specifically for clean screen recording (16:9 widescreen aspect ratio container centered on screen, with a clean UI that hides controls during playback/recording).

DESIGN & VISUAL STYLE:
- Aesthetic: Modern SaaS motion-graphics commercial (clean, energetic, friendly, high-contrast).
- Color Palette: Deep Navy/Slate dark background (#0F172A) or crisp off-white (#F8FAFC) — let's use a modern dark-to-light dynamic transition or vibrant Emerald Green (#10B981), Trust Blue (#2563EB), and Warm Amber (#F59E0B) accents suited for Filipino SMEs / sari-sari stores.
- Typography: Clean sans-serif (e.g., Inter or Plus Jakarta Sans via Google Fonts) with bold, punchy kinetic typography for on-screen text.
- No human videos or external photos required: Build all visuals using crisp inline SVGs, CSS animations, and realistic interactive-looking UI card mockups (receipts, inventory tables, chat bubbles, POS checkout screens, dashboards, utang ledger).

PLAYBACK MODES (CRITICAL):
- Provide two modes accessible via a tiny floating toolbar at the bottom (which auto-hides when recording/playing or toggles off with the 'H' key):
  1. "Auto-Play Mode" (1-minute timeline, 60 seconds total) with a Play/Pause button and Reset button so it plays smoothly like a real video for screen recording.
  2. "Scroll-Driven Mode" where scrolling down smoothly triggers and scrubs through each scene.
- Include a subtle progress bar at the very bottom showing the 0:00 to 1:00 timing.

SCENE-BY-SCENE ANIMATION & STORYBOARD (60 seconds total):

Scene 1 (0:00–0:06) — Hook
- Visual (No humans): A chaotic floating collage of digital sticky notes, a long animated paper receipt SVG scrolling down, and bouncing warning badges labeled: "Resibo", "Stocks", "Sales", "Utang", "Payroll". Suddenly, they snap neatly into an organized grid.
- Main Kinetic Text: "Mas madali ang negosyo kapag organized."
- Voiceover Subtitle (subtle bottom bar, toggleable): "Resibo, stocks, sales, utang, at payroll. sabay-sabay ba ang iniisip mo araw-araw?"

Scene 2 (0:06–0:17) — Receipt to Inventory
- Visual: Split-screen UI mockup. Left side: a stylized supplier receipt image/card with a glowing AI scanner laser sweeping down over it. Right side: an "Inventory Draft" table where rows (Item Name, Qty, Cost) auto-populate with a typing/pop-in effect. Show a glowing cursor clicking a "Review → Approve" button to emphasize owner control.
- Large Bold Callout: "RECEIPT TO INVENTORY IN JUST SECONDS"
- Sub-label: "Upload receipt → Review → Approve"

Scene 3 (0:17–0:28) — AI Assistant
- Visual: A clean chat interface mockup. A message bubble types itself out: "I-update ang stocks at sabihin kung ano ang low stock." Then an AI typing indicator pulses, followed by a sleek response card showing "✓ 12 items updated" and "⚠ Low Stock Alert: Sardinas, Instant Noodles, Cooking Oil" with a "Reorder Recommendation" badge.
- Main Kinetic Text: "Sabihin mo lang ang kailangan mo."
- Sub-label: "AI-powered business assistance"

Scene 4 (0:28–0:39) — Complete Management Tools
- Visual: Fast, snappy horizontal card carousel/stack transitions showing 4 crisp UI widgets zooming in sequentially:
  1. Low-Stock Alert card
  2. Sales Dashboard with an animated rising bar chart (CSS/SVG)
  3. Employee Attendance & Payroll summary card
  4. Overall Business Health Summary card
- Main Kinetic Text: "Inventory • Sales • Employees • Payroll"

Scene 5 (0:39–0:49) — Easy POS and Utang Tracker
- Visual: Two side-by-side app mockups. Left: A fast POS checkout screen tapping 3 items and hitting a bright green "Pay" button. Right: A customer clicks "Credit / Utang" -> transitions to an "Utang Ledger" card updating a customer's balance and adding a new timestamped entry ("Paid / Balance updated").
- Large Bold Callout: "EASY POS + UTANG TRACKER"
- Sub-label: "Walang kalimutang singil."

Scene 6 (0:49–0:56) — Owner Benefit
- Visual: The messy elements from Scene 1 fade into a calm, clean, unified Dashboard overview with green checkmarks floating gently around it. High-contrast minimalist layout.
- Main Kinetic Text: "Run your store with confidence."
- Small supporting pills: "Less manual work" • "Clear records" • "More time for growth"

Scene 7 (0:56–1:00) — Closing / Call to Action
- Visual: Clean centered brand outro. A sleek custom SVG logo icon for "SariQuick" with a subtle glow pulse.
- Large Brand Text: "SARIQUICK POS"
- Tagline: "Smart tools. Simple management."
- Call to Action Button (visual pulse): "Try SariQuick today."

TECHNICAL REQUIREMENTS:
- Single standalone `index.html` file with embedded CSS and JS.
- Smooth cubic-bezier CSS transitions and keyframe animations (60fps feel).
- Keyboard shortcut: Spacebar to Play/Pause, 'R' to Restart, 'H' to hide/show the control toolbar and subtitle bar for clean screen recording.
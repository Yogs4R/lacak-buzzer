# Treatment — Lacak Buzzer Launch Film ("Partitur Pola")

## Concept & Metaphor
**The Behavioral Seismograph (Chrono-Ribbon + Semantic Resonance Arcs + Audible Interval Rhythm).**
Instead of a radar (already used in `og-image.png`), this film treats an X account's posting history as an **acoustic-visual rhythm strip**. A single ordinary tweet looks normal in isolation; pulling back to 100 tweets reveals whether posting intervals click like a metronome with echoing narrative arcs, or breathe organically across diverse topics.

## Verified Real Scoring Data (`backend/services/scoring.py`)
1. **Fictional Account A — `@katalog_kilat99`** (neutral commercial promo topic, 100 tweets):
   - Inputs: `semantic_similarity=0.84`, `avg_hashtags_per_post=3.4`, `posts_per_day=56.0`, `url_ratio=0.80`, `photo_ratio=0.65`, `mention_ratio=0.50`, `reply_ratio=0.36`, `account_age_days=35`, `bio_is_empty=True`, `posting_entropy=0.14`
   - Normalized metrics: `84, 85, 70, 74, 43, 100, 86`
   - Score: **79 / 100 (`Tinggi`)**, `Confidence: Normal`
2. **Fictional Account B — `@catatan_senja`** (active diverse hobby/daily account, 100 tweets):
   - Inputs: `semantic_similarity=0.22`, `avg_hashtags_per_post=0.4`, `posts_per_day=28.0`, `url_ratio=0.20`, `photo_ratio=0.45`, `mention_ratio=0.18`, `reply_ratio=0.24`, `account_age_days=620`, `bio_is_empty=False`, `posting_entropy=0.88`
   - Normalized metrics: `22, 10, 35, 30, 21, 0, 12`
   - Base score `19.55` × `0.70` (Keberagaman Topik) × `0.85` (Interaksi Alami) = **12 / 100 (`Rendah`)**, `Confidence: Normal`

## Palette & Typography
- Canvas: `#0a0a0a`, Surface: `#141414`, Border: `#2a2a2a`
- Ink: `#ffffff`, Body: `#c8c8c8`, Muted: `#8a8a8a`
- Brand Gradient: `#e03a1e` → `#f97316`
- Risk Band Accents: Rendah `#22c55e`, Sedang `#eab308`, Tinggi `#f97316`, Ekstrem `#ef4444`
- Typefaces: `Barlow` (400/600/700/800) + `JetBrains Mono` (400–700)

## Music & Rhythm Map
- Track: `assets/music/forward-motion.mp3` (from `huashu-motion` default library `music-v1`, 120.00 BPM, 2.00s/bar, 0.50s/beat, lift at 4.37s).
- Energy curve: Hook (`0.00–4.37s`, build) → Burst (`4.37–12.37s`, metronomic ticks + arcs) → Open Formula (`12.37–18.37s`, weighted convergence) → Contrast Peak (`18.37–25.37s`, organic irregular ticks + anti-false-positive reducers) → Dual Surface (`25.37–29.37s`) → Stop / Ethical Anchor (`29.37–31.37s`) → Brand End Card (`31.37–34.37s`).

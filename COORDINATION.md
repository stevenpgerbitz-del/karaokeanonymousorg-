# Karaoke Anonymous — Coordination

## 2026-11-28 — The Karaoke Fix
- Added `karaoke-fix.html` (commit `f352be3539cd77efef03ab832c5d0423434c0d78`) and links in main navigation and Literature & Resources (`b83d095d67c7a92ca03711daacfa2514c0694917`).
- 50 prompts, 5 categories, 10 base responses per prompt and 15 category-specific endings (including no ending): 150 distinct response variants per question, 7,500 overall. Each spin selects 5 distinct base ideas; successive spins avoid the preceding five for that question. The variants are combinatorial, not 7,500 separately written answers.
- Includes surprise question, custom answer, live 1080×1080 branded canvas, image clipboard, text clipboard, PNG download and native file sharing where supported. Uses existing navy/cream/gold theme. No dependencies, registration or backend.
- Verified via repository readback: 50 questions, 7,500 distinct per-question response variations in aggregate, 2 homepage links and handlers present for all seven controls. Public URL could not be accessed by the verification tool; deployment and actual device behavior not yet verified.
- Next test on Pixel: open https://karaokeanonymous.org/karaoke-fix.html; select category and question; spin twice; choose answer; verify preview and copied text include question and answer; use custom answer; test Surprise Me; share PNG to Facebook or save it; test image clipboard when supported. Review song title/artist entries and punchline fit. Expand to 150 independently authored answers per prompt if desired.
- Existing intervention and meme-generator placeholder links were left unchanged.

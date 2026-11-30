# Karaoke Anonymous — Coordination

## 2026-11-28 — The Karaoke Fix
- Added `karaoke-fix.html` (commit `f352be3539cd77efef03ab832c5d0423434c0d78`) and links in main navigation and Literature & Resources (`b83d095d67c7a92ca03711daacfa2514c0694917`).
- 50 prompts, 5 categories, 10 base responses per prompt and 15 category-specific endings (including no ending): 150 distinct response variants per question, 7,500 overall. Each spin selects 5 distinct base ideas; successive spins avoid the preceding five for that question. The variants are combinatorial, not 7,500 separately written answers.
- Includes surprise question, custom answer, live 1080×1080 branded canvas, image clipboard, text clipboard, PNG download and native file sharing where supported. Uses existing navy/cream/gold theme. No dependencies, registration or backend.
- Verified via repository readback: 50 questions, 7,500 distinct per-question response variations in aggregate, 2 homepage links and handlers present for all seven controls. Public URL could not be accessed by the verification tool; deployment and actual device behavior not yet verified.
- Next test on Pixel: open https://karaokeanonymous.org/karaoke-fix.html; select category and question; spin twice; choose answer; verify preview and copied text include question and answer; use custom answer; test Surprise Me; share PNG to Facebook or save it; test image clipboard when supported. Review song title/artist entries and punchline fit. Expand to 150 independently authored answers per prompt if desired.
- Existing intervention and meme-generator placeholder links were left unchanged.

## 2026-11-28 — Mobile redesign and brand consistency
- Compact answer cards, full question heading and question picker, collapsible custom answer, Another Fix / Surprise Me buttons, Create My Meme modal; distinct punchlines per spin and official seal geometry on canvas.
- Reused the exact assessment masthead and navigation HTML and matching styles (commit `3f9f7c218c96684f893aeb19946bc0252f756b24`); moved tool title below shared site header. Verified identical header/nav source, 50 questions and modal controls on main. No other site pages changed in this commit.
- Next: refresh public page on Pixel, compare masthead against assessment screenshot, verify question and answer selection, modal scrolling and PNG sharing. Public deployment and browser behavior not verified for this revision. Answer bank remains combinatorial.

## 2026-11-28 — Social sharing
- Added prominent Copy Facebook Post (question, answer, invitation, direct clickable generator URL and hashtags), Share Meme + Link (native image and caption where supported), Copy Image and Save Image. Manual text fallback retained. Commit `76bef7e4fa5698fc0daf8cacf23a10db6f1b3096`.
- Verified source readback of all sharing paths. Facebook and other target apps may discard shared text; copy/paste caption separately and attach image in that case. A URL printed in PNG pixels is not clickable. Public deployment and Pixel/Facebook behavior not yet verified.

## 2026-11-28 — Official Incident Report social style
- Approved default copy/share caption: Department of Musical Misconduct, Official Incident Report, full dynamic question as CASE, selected answer as EVIDENCE, humorous verdict/sentence, shorter mobile-friendly dividers, and direct clickable generator URL. Commit `46e9e4fd94d67edc476d9931f04a785f986bd012`.
- Verified caption and its copy/share wiring on main. Live deployment and Facebook rendering still need testing. No meme image layout changes.

## 2026-11-28 — Rename to Karaoke Confessions
- The Karaoke Fix is reserved for the KA newsletter. Generator renamed Karaoke Confessions, tagline: Confess your musical misconduct. New canonical page `karaoke-confessions.html` (`f808d3d067ab21d50de0a7dfa9c75344a20d9523`); homepage navigation and card updated (`0042ddd5859d04078cbaf069f9e2395bc381a70a`). Legacy `karaoke-fix.html` redirects to the new page (`047d04a59a1fe45fd29b12c06d461d334f9c168d`) so previously shared generator links continue working after deployment. Reserve a distinct newsletter URL when implementing it.
- Updated page, meme title, filenames, sharing caption URL and button wording; preserved all 50 questions, response bank and incident report style. Verified title, canvas branding, caption URL, two homepage links, redirect and question count via main readback. Public deployment and mobile behavior remain unverified.

## 2026-11-28 — The Karaoke Fix newsletter roadmap
- Founder wants the newsletter ideas recorded so they are not lost. This is a future project/roadmap, not approval to build or launch the newsletter immediately.
- Name: **The Karaoke Fix**, the official Karaoke Anonymous newsletter. Keep separate from Karaoke Confessions (the existing meme/confession generator). Proposed tagline: "Your monthly dose of musical misconduct." Closing motto: "Once an addict, always an addict." Voice: humorous, welcoming, mock-official KA style; promote the broader karaoke community and sister project Addicted to Karaoke (A2K).
- Early-stage approach: audience growth is slow, so do not depend on subscriber counts, reader submissions, or nominations to start. Publish a free web-based magazine/occasional edition first, share articles and issue links on Facebook, and let content help attract readers. No rigid release deadline initially. Proposed inaugural edition: **The First Fix**; possible opening headline: "Recovery Has Been Postponed."
- Content available from day one:
  - **From the Chief Karaoke Officer:** personal editorial and hosting memories from Founder; verify details with him before publishing.
  - **Hidden Karaoke Gems / Adventures in Karaoke:** unusual venues and their stories, e.g. the Fortville, Indiana speakeasy karaoke behind an ice cream shop at The Kitchen on Main (The KOM).
  - **Karaoke Through the Years:** history, CD+G, LaserDiscs, songbooks, evolution of hosting technology.
  - **The A2K Report / Karaoke Community Report:** new venues, states, verified counts, milestones and community growth; use current A2K data at publication time.
  - **Song of the Month / Name That Tune:** song facts and an original trivia challenge with answers on KA.
  - **Department of Musical Misconduct:** humorous articles, original memes and mock incident reports.
  - **Monthly Prescription:** playful karaoke-related challenges; no genuine medical advice.
  - **What's New:** new KA/A2K games, tools, features and updates.
- Add community-dependent sections when participation is sufficient: Confession of the Month (permission to share), Karaoke Addict of the Month, KJ Spotlight (interview/permission as appropriate), venue/KJ/reader nominations and real community stories. Do not fabricate submissions or pretend an audience exists.
- Future publishing workflow: dedicated newsletter page and archive on karaokeanonymous.org, individual issue URLs, Facebook issue announcements, optional free email opt-in and unsubscribe controls once useful. First Friday of each month is a suggested later cadence, not a commitment. No paid subscription requirement. Preserve the current legacy karaoke-fix.html redirect to Karaoke Confessions unless a safe URL migration is explicitly agreed; select a distinct newsletter path.
- Possible opt-in confirmation copy: "Your prescription has been approved. You will receive one dose of The Karaoke Fix every month. Side effects may include spontaneous singing, excessive song requests and an inability to go home after your last song." Only promise monthly delivery once that cadence exists.
- Editorial design direction: vintage cream/navy/gold KA identity, retro microphone and publication-style masthead, volume/issue/date labels. Keep mobile reading comfortable and accessible. No email provider, signup database, automation, website design, or release date selected yet. Next step when Founder is ready: outline and draft The First Fix, review before building/publishing.



## 2026-11-30 — The Soundtrack of You (preview only)
- Added `personality-soundtrack.html` on `personality-soundtrack-preview`; main and live homepage unchanged. Department of Musical Personality Studies, navy/cream/gold design, three songs: Who You Are, What Your Soul Needs, Your Karaoke Alter Ego.
- 76 curated songs, 16 keyword groups, weighted personality/current situation/wishes, optional genre, basic negation handling, reroll avoiding preceding picks where possible, playful diagnosis/treatment/side effects, copy and native sharing. Local rule-based matching, not AI; no API cost or collection of input text. Small library and literal keyword matching limit nuance; weak results explicitly marked. Share caption points to KA homepage while preview is private from live navigation.
- Tested matching engine with organized/adventurous, persistent/creative, quiet/heartbreak, country genre, negation and unrecognized input. Browser rendering and Pixel sharing not verified. Next: Founder tests preview, reviews matching quality and design, then approve merge and homepage navigation; expand catalog or evaluate AI backend if needed.

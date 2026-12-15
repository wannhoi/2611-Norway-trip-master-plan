# CLAUDE.md — Shared Agent Brief & Handoff Log (Norway 2611 Trip)

This repository (`wannhoi/2611-Norway-trip-master-plan`) is a **joint-venture workspace** maintained by **hoi** with **Claude** and **Google Antigravity**.

> **How to stay in the loop (both Claude & Antigravity):**
> 1. **Before editing:** Pull latest `main` (`git pull origin main`) and read the **Shared Handoff Log** below so you never overwrite the other agent's work.
> 2. **After editing:** Update the visible `Synced DD.MM.YY (HH:MM)` timestamp (24h, `Asia/Singapore`), commit & push directly to `main`, and append a brief entry to the **Shared Handoff Log** below.
> 3. **On Windows laptop (`laptop-fd8cpelm`):** After pushing, mirror clean snapshots (`index.html`, `3d-map.html`, `car.json`, `expenses.json`, `CLAUDE.md` — **never `.git`**) to Google Drive `Index file - latest`.

---

## 1. Live URLs & Repository Map

- **GitHub Repo (Public, `main` branch):** https://github.com/wannhoi/2611-Norway-trip-master-plan
- **Trip Master Plan (GitHub Pages):** https://wannhoi.github.io/2611-Norway-trip-master-plan/
- **3D Terrain Driving Map V3 (GitHub Pages):** https://wannhoi.github.io/2611-Norway-trip-master-plan/3d-map.html
- **Notion Hub (Shared Context):** https://app.notion.com/p/430e0ae05308811c93e0c79805a46e77

| File | Purpose |
| --- | --- |
| `index.html` | Interactive **2611 Norway Trip Master Plan** (`2611 挪威自驾・光与景之约`, bilingual 中/EN, stays, itinerary, car, expenses, gear). Keep existing tabs untouched when adding new features. |
| `3d-map.html` | Standalone **MapLibre GL JS 3D Terrain Driving Map V3** — 14 real OSRM Arctic highway & Brensholmen↔Botnhamn ferry routes (`1,294 km`), WebGL car/stop/label rendering for WebM recording, Chase Cam, Arctic Night 3D, live elevation & stop popups, full 中/EN switcher, Cinematic `0.25x` speed, 3D Camera Gimbal pad, Left-Drag Mouse Orbit, live mouse override during driving, and 360° Scenic Orbit at stops. |
| `car.json` | Confirmed rental car details (Sixt contract & specs). |
| `expenses.json` | Structured trip expense records. |
| `documents/` | Offline trip confirmation PDFs. |
| `CLAUDE.md` | **This file** — single shared brief & handoff log for Claude and Antigravity. |

---

## 2. Mandatory Project Rules (Apply to Every Edit)

1. **Visible Sync Timestamp:** Always update `Synced DD.MM.YY (HH:MM)` (24-hour format, `Asia/Singapore`) on any updated dashboard/map header so hoi can immediately verify the live GitHub Pages build.
2. **Header Privacy:** Never show personal or financial numbers (DOB, age, salary, balances) in top headers above navigation tabs; keep a one-tap `🙈 Hide $` privacy toggle where applicable.
3. **Public Repo Security:** This repository is **Public** — **never commit** API keys, tokens, passwords, or new sensitive personal/financial/ID statements.
4. **Immediate Push & Direct Links:** Commit with a concise descriptive message, push to `main` right away, and include clickable live GitHub Pages links in chat replies.
5. **Bilingual & Visual Polish:** Preserve Chinese + English (`中/EN`) support (cinematic Chinese titles like `光与景之约` paired with English/Norwegian place labels) and verify zero console errors or UI overlaps before pushing.

---

## 3. Multi-Machine & Storage Architecture

- **GitHub (`main`):** Single source of truth for code and live GitHub Pages deployment.
- **Windows Office Laptop (`laptop-fd8cpelm`):**
  - Local SSD Git clone: `C:\Users\user\Norway 2611 Trip` (keeps `.git` outside Google Drive to avoid sync corruption).
  - Google Drive clean snapshot mirror (no `.git`): `G:\My Drive\1 2611 Norway - Tromso trip\1 Trip master plan - Interactive Dashboard\Index file - latest\`
  - Google Drive trip vault (PDFs, Excel, drafts): `G:\My Drive\1 2611 Norway - Tromso trip\`
- **Apple M4 Mac Mini (`wanns-mac-mini`):** Heavy video/media editing (`TOSHIBA_EXT`, FFmpeg, CapCut Pro, Luminar). Keep heavy media processing off the Windows office laptop.
- **Notion (`hoi's Space`):** Durable cross-agent memory & video production hub.

---

## 4. Shared Handoff Log (Newest First)

> Format: `- **DD.MM.YY (HH:MM) · [Claude | Antigravity] · \`<commit>\`** — Summary of changes. **Next / Open:** ...`

- **15.12.26 (11:02) · [Claude] · `main`** — Clarified project boundary with hoi: this trip-planning/Antigravity repo stays separate from the "Claude Video Editor" project (Mac Mini FFmpeg/Whisper pipeline). The one link between them: `3d-map.html`'s WebM recording feature (Chase Cam / Arctic Night 3D / Cinematic / Gimbal / 360° Scenic Orbit) can export flythrough clips that get dropped into the Video Editor project's media pipeline as a `3DMapRecordings/` source (documented there in `media-file-type-reference.md`). No code change to `3d-map.html`/`index.html` in this entry — documentation only. **Next / Open:** if Antigravity adds/changes the WebM export flow in `3d-map.html`, note it here so the Video Editor project's ingest doc stays accurate.
- **15.12.26 (10:52) · [Claude] · `main`** — Joined as co-maintainer per the handoff protocol above: cloned the repo, read `CLAUDE.md` in full, and confirmed the mandatory project rules (visible sync timestamp, header privacy, public-repo security, immediate push, bilingual/visual polish). No code changes yet. **Next / Open:** Ready for joint updates from either Claude or Antigravity; will pull `main` and re-read this log before any future edit.
- **15.12.26 (10:42) · [Antigravity] · `main`** — Created `CLAUDE.md` and updated `README.md` as the shared Claude ↔ Antigravity handoff protocol; synced latest `3d-map.html` (V3 + Gimbal), `index.html`, `car.json`, `expenses.json`, and `CLAUDE.md` snapshots to Google Drive `Index file - latest`. **Next / Open:** Ready for joint updates from either Claude or Antigravity; future changes to `3d-map.html` or `index.html` should append here after pushing to `main`.
- **10.12.26 · [Antigravity] · `7773144`** — Added 3D Camera Gimbal pad, Left-Drag Mouse Orbit, live mouse override during driving, and 360° Scenic Orbit at stops in `3d-map.html`.
- **10.12.26 · [Antigravity] · `60f4714`** — Renamed Slow to Cinematic (`0.25x`) with gimbal-like camera damping, deeper 3D pitch, and 30Hz trail smoothing.
- **10.12.26 · [Antigravity] · `cd56765`** — Added full Chinese/English (`中/EN`) bilingual switcher to `3d-map.html` including WebGL map labels.
- **10.12.26 · [Antigravity] · `4ab4f26`** — Upgraded `3d-map.html` to V3: WebGL car/stop/label rendering for WebM recording, Chase Cam, Arctic Night 3D, live elevation & stop popups.

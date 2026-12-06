# Bodoodle YouTube Series: Handoff

Handoff from a cloud Claude Code session to a local session (VS Code on Jim's Mac).
**Local session: read this whole file, then ask Jim which step to pick up.**

---

## 1. Goal

Produce a YouTube video series explaining Bodoodle: the web app (bodoodle.com),
the Bodoodle Bridge, and how they work with ShotMarker electronic targets.

Jim records and edits; Claude writes scripts, shot lists, diagrams, animated
clips, captions and YouTube copy, and helps set up the demo environment and tools.

## 2. Source of truth: the `match_management` repo

GitHub: `jstob/match_management`. It is probably already cloned on the Mac.
Read its `CLAUDE.md` and `AGENTS.md` first, and follow the deploy rules there:
**never deploy anything as part of video work.**

Key places for explaining the system:

| Topic | Where |
|---|---|
| Overview and repo layout | `README.md`, `docs/README.md` |
| Match-director workflows (events, registration, squadding, scoring, ties, reports) | `docs/USER_MANUAL.md` |
| Bridge: what it is, match-day workflow, connectivity, platforms | `docs/SHOTMARKER_APP_DESIGN.md`, `shotmarker-bridge/README.md` |
| ShotMarker AP protocol (WebSocket, backups) | `shotmarker-bridge/SM-AP-REFERENCE.md` |
| Crossfire/miss adjudication, "velocity fingerprint" | `shotmarker-bridge/MATCH-MONITORING.md` |
| Shared decode engine (Bridge and web app use the same code) | `shared/shotmarker-common/`, `docs/SHOTMARKER_PLOTTING_REFERENCE.md` |
| WindZero downrange wind meters | `docs/WINDZERO_DESIGN.md` |
| Kestrel / Garmin | `docs/KESTREL_DROP_BLE.md`, `shotmarker-bridge/src/lib/kestrel*`, `garmin*` |
| AWS architecture | `docs/AWS_DEPLOYMENT.md` |
| Web app UI | `frontend/src/app/components/` |
| Bridge UI | `shotmarker-bridge/src/lib/` (Tauri 2 + SvelteKit) |

### System summary (for scripts)

- **Bodoodle web app**: Angular front end, FastAPI back end, Postgres, on AWS.
  Match directors run F-Class events: events, match definitions, registration
  and CSV import, squadding (relays, targets, pair firing), manual or CSV scoring,
  Creedmoor tie-breaks, results, awards and reports (club leaderboard, F-Class
  Points Series scorecard, NRA report). Public pages: squadding link, results,
  live scoreboard. Also load development, documents, marketplace and downloads.
- **Bodoodle Bridge**: companion app for ShotMarker (iPad, Mac, Windows, Android).
  Joins the ShotMarker access point over local Wi-Fi and listens to its live
  WebSocket. Shows every target on one screen, handles walk-ons and moving
  shooters, keeps working offline, then syncs to Bodoodle. **ShotMarker stays the
  scoring authority.** It also has ballistics, Wind Coach, Kestrel, Garmin
  chronograph and WindZero integration.
- **Match monitoring**: the velocity at the target is very consistent for each
  rifle (about 4 m/s spread per string, versus about 550–715 m/s across a line),
  so contested shots can be attributed to the right shooter. This is the
  strongest story for a general audience.

## 3. Proposed series

| # | Episode | Audience |
|---|---|---|
| 1 | What is Bodoodle? 3-minute tour of the whole system | Everyone |
| 2 | Running a match day: event → matches → registration | Match directors |
| 3 | Squadding: targets, relays, pair firing, public squad page | Match directors |
| 4 | Scores, ties and results: manual, CSV import, Creedmoor | Match directors |
| 5 | Reports: leaderboard, FPS scorecard, NRA report | Match directors |
| 6 | Meet the Bridge: connecting to ShotMarker at the range | MDs and range officers |
| 7 | Running a line from the Bridge: live targets, walk-ons, moves | MDs and range officers |
| 8 | When the internet dies: offline operation and syncing back | MDs |
| 9 | Velocity fingerprints: settling crossfires with physics | Everyone (showpiece) |
| 10 | Bridge for shooters: ballistics, load dev, Garmin/Kestrel | Shooters |
| 11 | Wind Coach and WindZero | Shooters and coaches |
| 12 | Under the hood: architecture, shared engine, AWS (optional) | Technical |

**Status:** outline only. Jim hasn't yet chosen whether to start with Episode 1 +
the match-director track (2–5), or with Episode 9. Next step: **write the
Episode 1 script, OBS shot list, and one animated diagram** (ShotMarker →
Bridge → Bodoodle), unless Jim says otherwise.

Per-episode deliverables: spoken script, scene-by-scene shot list (which OBS
scene, what to click, what demo data must be on screen), diagrams or animated
clips (MP4), `.srt` captions, YouTube title, description and chapters,
thumbnail text.

## 4. Privacy rules for anything on camera

Never show: real competitor names, emails, phone or NRA/member numbers; the
protected owner account settings; `.env` values; AWS resource names and
account details; Apple signing or team details; API keys.
→ Record against **demo data only** (see step 6).

## 5. Recording tools (Jim's Mac)

- **OBS Studio 33.0.3** and **DaVinci Resolve 21 (free)**.
- Displays: two at 2560×1440.

### OBS: current settings vs. agreed changes

Checked 2026-12-05 from `~/Library/Application Support/obs-studio/basic/profiles/*/basic.ini`:

| Setting | Current | Agreed |
|---|---|---|
| Output mode | Simple | keep Simple |
| Recording quality | **Small** | **High Quality, Medium File Size** |
| Base / output resolution | **1920×1080** | **2560×1440** |
| FPS | 60 | 30 (optional; keep 60 for scrolling or live shots) |
| Encoder | Apple H.264 hardware | keep |
| Format | Hybrid MOV | keep |
| Color | NV12 / 709 / Partial | keep |
| Audio | 48 kHz stereo, 1 track | keep |
| Path | ~/Movies | keep |

Jim may already have made these changes in the OBS GUI, so re-check `basic.ini`
before editing. **Only edit OBS config files while OBS is closed**, and back them
up first. Don't read or print `service.json` (it holds the stream key).

### OBS scenes to create (none exist yet; collection is "Untitled")

1. Rename the collection to **Bodoodle**.
2. **Web App**: macOS Screen Capture, browser window only.
3. **Bridge (iPad)**: Video Capture Device → iPad (USB, unlocked, "Trust"; Do Not Disturb on).
4. **Side-by-side**: iPad + web app.
5. **Title**: still image.
6. Mic filters: Noise Suppression (RNNoise) → Compressor (~3:1) → Limiter (−1 dB). Desktop audio muted.

macOS permissions (Jim does this in System Settings → Privacy & Security):
Screen & System Audio Recording, Camera, Microphone for OBS.

### Resolve

- Timeline 2560×1440, same fps as OBS. Set it before importing.
- Normalize voice to about −14 LUFS on the Fairlight page.
- Captions: import the `.srt` files Claude writes (auto-subtitles need Studio).
- Export: Deliver page → YouTube preset.

### Suggested first check

Jim records 30 s of bodoodle.com. The local session runs `ffprobe` on the file
in ~/Movies to confirm 2560×1440, the chosen fps, and a reasonable bitrate.

## 6. Demo environment (to do)

- Run Bodoodle locally with `docker compose` (see `match_management/README.md`)
  against a **local** database, filled with a fake club, fake competitors and
  a fake event. Never point it at a copy of prod, and never set
  `NOTIFICATION_WORKER_ENABLED` locally.
- Bridge: ShotMarker has a built-in demo mode (10 test targets, IDs 101–110);
  the Bridge also has demo-shot support (`matchDemo.ts`, `wcDemoShot*.ts`).
  Dev builds go to the iPad with `cd shotmarker-bridge && npm run ios:tablet`.
  That's the iPad test build, **not** a release; never run `ios:ship` or push
  `bridge-v*` tags for video work.

## 7. What Claude can generate locally

- Animated diagrams (Remotion or Manim) as MP4 clips for Resolve.
- Title cards and lower-thirds as 2560×1440 PNGs (transparent where needed).
- Scripts, shot lists, `.srt` captions, YouTube copy.

Suggested project folder: `~/Movies/Bodoodle Series/` with `ep01/`, `ep02/` …
each holding `script.md`, `shotlist.md`, `captions.srt` and `assets/`.

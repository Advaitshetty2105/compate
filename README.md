Here's a clean comparison table between the two:

| Feature / Aspect | VisionCore Lab Monitor (Doc 1) | Ghost Energy / VisionCore (Doc 2) |
|---|---|---|
| **Version / Size** | v2.4.0 · 564-line app.py | Not versioned · 1313-line app.py |
| **Database** | No DB — CSV + JSON files only | Supabase PostgreSQL + SQLite fallback via SQLAlchemy ORM |
| **DB Tables** | None | `zones`, `waste_events`, `focus_sessions` |
| **Secrets / Config** | Hardcoded in config.py | `.env` file + config.py + settings.json |
| **Persisted Settings** | 3 fields (email, room, delay) | 11 fields (+ Telegram, camera, sender creds, auto-off, log freq) |
| **Camera Hot-swap** | Requires app restart | Live — restarts camera thread automatically |
| **Frame Validation** | None — accepts any frame | Rejects flat/corrupt frames, auto-scans indexes 0–5 |
| **AI Models** | YOLOv8n + YOLOv8m (same dual setup) | YOLOv8n + YOLOv8m (same dual setup) |
| **Aspect Ratio Filter** | height/width ≥ 0.7 | height/width ≥ 0.55 + minimum area 0.5% of frame |
| **Confidence Threshold** | ≥ 0.50 direct accept | ≥ 0.45 direct accept (more sensitive) |
| **Verifier IoU threshold** | 0.30 | 0.25 (more lenient merge) |
| **Multi-zone Monitoring** | Single room only | Named zones (Desk / Lounge etc.) with independent alert states |
| **Temporal Smoothing** | 10-frame median | 10-frame median (same) |
| **Edge Notifications** | None | "Activity Appeared" and "Area Cleared" instant triggers |
| **Auto Power-down** | Not present | Fires after configurable idle minutes, re-activation alert too |
| **Focus / Deep Work Timer** | Not present | Continuous occupancy timer with Bronze/Silver/Gold badges |
| **Email Alerts** | Plain text only | Text + JPEG snapshot attachment |
| **Telegram Alerts** | Not present | Full Telegram Bot — photo + metrics caption |
| **Periodic Status Log** | Not present | Scheduled email + Telegram summary (configurable interval) |
| **Test Channels** | Test email only | Test email + test Telegram (both accept live form credentials) |
| **Video Stream Modes** | 1 — standard MJPEG only | 3 — Standard, Thermal (COLORMAP_JET), Ghost Trails |
| **Evidence Vault** | Not present | JPEG snapshots saved per waste event, viewable in UI grid |
| **Waste Heatmap** | Not present | Hour × weekday grid, clickable bar chart drill-down |
| **Monthly Summary** | Not present | Total alerts, waste hours, INR wasted, avg daily waste |
| **ML Projection** | Not present | scikit-learn LinearRegression → tomorrow's predicted waste |
| **CSV Export** | Not present | Date-range filtered CSV download |
| **Printable Bill** | Not present | Print-optimized daily electricity invoice page |
| **Eco Leaderboard** | Not present | Simulated competitors, eco-score (100 − waste×20), user rank |
| **Toast Notifications** | Not present | Deduplicated browser toasts, 2-min cooldown, auto-dismiss |
| **Health Endpoint** | Not present | `/health` returns ok/degraded/error per subsystem |
| **Polling Rates** | Status 1s / Stats 3s / Energy 2s | Status 1.5s / Stats 4s / Energy 3s (less server load) |
| **Report Generation** | Auto at 23:55 + on-demand | Same (auto 23:55 + on-demand) |
| **Report data source** | Reads from CSV | Reads from database |
| **Production Launcher** | `python app.py` only | `run_visioncore_cpu.bat` — Waitress WSGI, 4 threads |
| **Dependencies** | 8 packages | 11 packages (adds scikit-learn, sqlalchemy, psycopg, requests) |
| **JS file size** | 366 lines / ~14KB | 977 lines / ~43KB |
| **CSS file size** | 801 lines / ~18KB | ~24KB |
| **Offline capable** | Yes — no external services needed | Partially — needs Supabase or falls back to SQLite |
| **Complexity** | Low — good for learning | High — production-grade platform |
| **Overall verdict** | Clean, minimal, easy to deploy | Feature-complete enterprise monitoring system |

Doc 2 wins on almost every capability dimension. Doc 1 wins on simplicity, portability, and being easier to understand or self-host without any cloud dependency.

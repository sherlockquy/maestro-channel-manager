# maestro-channel-manager — Verified Commands

## Setup
```powershell
cd D:\Projects\maestro-channel-manager
.\venv\Scripts\activate
```
Always prefix Python commands with `$env:PYTHONUTF8=1` on Windows.

---

## Audit & Report

```powershell
# Fetch fresh channel data (metadata + analytics) — costs ~500 quota units
$env:PYTHONUTF8=1; python main.py --step audit

# Fetch without analytics (faster, saves quota)
$env:PYTHONUTF8=1; python main.py --step audit --no-analytics

# Weekly performance report — compare vs 7 days ago snapshot
$env:PYTHONUTF8=1; python main.py --step report

# Compare vs 14 days ago
$env:PYTHONUTF8=1; python main.py --step report --days 14
```

Report output: `output/reports/YYYY-MM-DD.md`
Snapshots: `output/snapshots/YYYY-MM-DD.json` (auto-saved each run)

---

## Bulk Metadata Update

```powershell
# Dry-run (preview only, no writes)
$env:PYTHONUTF8=1; python main.py --step update --csv <file.csv> --dry-run

# Apply CSV update
$env:PYTHONUTF8=1; python main.py --step update --csv <file.csv>
```

CSV columns: `video_id, title, description, tags` (pipe-separated tags)
- Leave `title` empty → keeps current title (no change)
- Leave `description` empty → keeps current description (no change)
- Leave `tags` empty → keeps current tags (no change)

---

## Key CSVs

| File | Purpose | Status |
|------|---------|--------|
| `output/title_backup_20260503.csv` | Backup titles before genre-first reformat | Revert anytime |
| `output/title_reformat.csv` | Genre-first titles — 14 full videos | Applied 2026-05-03 |
| `output/restore_descriptions.csv` | Description restore (no title change) | Applied 2026-05-03 |
| `output/shorts_cta_update_clean.csv` | CTA questions appended to 81 Shorts | Applied 2026-05-03 |

---

## Revert Titles (if genre-first test fails)

```powershell
$env:PYTHONUTF8=1; python main.py --step update --csv output/title_backup_20260503.csv
```

---

## Shorts CTA Updater

```powershell
# Regenerate CTA CSV from channel_data.json
$env:PYTHONUTF8=1; python optimize/shorts_cta_updater.py --dry-run
$env:PYTHONUTF8=1; python optimize/shorts_cta_updater.py

# Apply (use _clean version — no HTML comments)
$env:PYTHONUTF8=1; python main.py --step update --csv output/shorts_cta_update_clean.csv
```

---

## YouTube Music Art Track Audit

```powershell
# Fetch stats for all art tracks (from CSVs in audit/currentSongAlbumMaestroBlink/)
# Saves snapshot to output/music_snapshots/YYYY-MM-DD.json
# Compares vs previous snapshot — shows view/like deltas + injection health
$env:PYTHONUTF8=1; python main.py --step music-audit

# Compare vs 14 days ago
$env:PYTHONUTF8=1; python main.py --step music-audit --days 14
```

Report output: `output/reports/music_YYYY-MM-DD.md`
Snapshots: `output/music_snapshots/YYYY-MM-DD.json`

**Workflow:**
1. Export CSVs từ "Export YouTube Playlist" tool → bỏ vào `audit/currentSongAlbumMaestroBlink/`
2. Chạy `--step music-audit` → snapshot + report
3. Chạy lại mỗi tuần để xem delta (views tăng sau injection chưa?)

**Thêm album mới:** bỏ thêm CSV vào thư mục, chạy lại — tự động pick up.

---

## Quota notes
- `videos.list` = 1 unit | `videos.update` = 50 units
- Daily limit: 10,000 units → resets midnight Pacific (~14:00 VNT)
- Full audit with analytics: ~500 units
- 14 video update: ~700 units
- 81 Shorts update: ~4,050 units

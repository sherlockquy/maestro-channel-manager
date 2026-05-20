# maestro-channel-manager

Personal YouTube channel management CLI for **Maestro Blink** — an independent Viking/Nordic cinematic music artist.

This is an internal automation tool used solely by the channel owner to manage SEO, metadata, and Google Ads campaign reporting across their own YouTube channels.

---

## Purpose

Managing 100+ YouTube videos manually is error-prone and time-consuming. This tool automates:

- **SEO auditing** — scores every video's title, description, and tags against YouTube best practices
- **Bulk metadata updates** — applies title/description/tag improvements via YouTube Data API v3
- **Google Ads reporting** — pulls campaign CPV, view rate, and location breakdowns for owned campaigns
- **Channel analytics** — fetches retention, traffic sources, and subscriber delta via YouTube Analytics API
- **Comment automation** — posts engagement CTAs to owned videos to improve discovery signals

All API calls target channels and campaigns owned by the same Google account. No third-party data is accessed.

---

## Architecture

```
main.py              # CLI entry point (audit / update / report)
ads_report.py        # Google Ads API reporting entry point
comment_bot.py       # YouTube comment automation
unlist_stale.py      # Unlist underperforming Shorts

ads/
  ads_client.py      # Google Ads API wrapper (GAQL queries)
  yt_puller.py       # YouTube Analytics API wrapper
  report_builder.py  # Markdown report generator
  pull_audit_data.py # Bulk data pull for channel audit

audit/
  analyze_seo.py     # SEO scoring engine
  fetch_channel_data.py  # YouTube Data API v3 pull
  report.py          # HTML dashboard generator

optimize/
  bulk_updater.py    # Batch CSV → YouTube API update
  seo_generator.py   # Title/description suggestions
  shorts_cta_updater.py  # Shorts description CTA injection

utils/
  auth.py            # OAuth2 token management (multi-channel)
```

---

## Google Ads API Usage

This tool uses the Google Ads API **for reporting only** on campaigns owned by the same account:

- **GAQL queries:** `campaign_summary`, `geographic_view` — read-only
- **No campaign creation or modification** via API (done manually in Ads UI)
- **Single user:** the channel owner (`sherlockquy@gmail.com`)
- **Customer ID:** the owner's own Ads account (no MCC reselling, no third-party access)

Typical query:
```python
# Get campaign stats for a date range
SELECT campaign.name, metrics.cost_micros, metrics.video_views,
       metrics.average_cpv
FROM campaign
WHERE segments.date = '2026-05-19'
```

---

## Setup

```bash
python -m venv venv && venv\Scripts\activate
pip install -r requirements.txt

# Copy and fill config
cp config.json.example config.json
cp config/google-ads.yaml.example config/google-ads.yaml

# Authenticate (YouTube Data + Analytics)
python diag_auth.py

# Authenticate (Google Ads)
python ads_report.py --setup-ads

# Run channel audit
python main.py --step audit --no-analytics
```

---

## Commands

```bash
python main.py --step audit          # Pull all videos, score SEO, generate report
python main.py --step update --csv   # Batch apply metadata from CSV
python ads_report.py --date TODAY    # Pull Ads campaign stats
python comment_bot.py --batch-size 40
python unlist_stale.py --dry-run
```

---

## Requirements

- Python 3.10+
- Google account with YouTube channel ownership
- YouTube Data API v3 enabled
- YouTube Analytics API v2 enabled  
- Google Ads API (Basic Access) enabled
- OAuth2 Desktop App credentials

See `requirements.txt` for Python dependencies.

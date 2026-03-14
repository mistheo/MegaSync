# MegaSync

Synchronize local files and folders with MEGA cloud storage across multiple PCs.

## Features

- **Multi-profile support**: Connect multiple MEGA accounts or name different PC configs
- **Watched paths**: Select local folders to sync with specific MEGA destinations
- **Bidirectional sync**: Upload-only, download-only, or both directions
- **Diff detection**: See exactly which files need syncing before running
- **Scheduled sync**: Automatic background sync at configurable intervals
- **Full logging**: Track every upload, download, and error
- **File browser**: Navigate your local filesystem from the web UI
- **MEGA browser**: View remote files and storage usage

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
```

Open **http://127.0.0.1:8420** in your browser.

## Setup Guide

1. **Create a profile**: Go to Profiles → add your MEGA email and password
2. **Test connection**: Click "Test" to verify credentials
3. **Add watched paths**: On your profile page, add local folders to sync
4. **Choose direction**: Upload-only (PC→MEGA), download-only (MEGA→PC), or both
5. **Run sync**: Click "Sync Now" or enable the scheduler

## Multi-PC Sync

To sync between two PCs:

1. Install MegaSync on both machines
2. Create a profile on each with the **same MEGA account**
3. On PC1: add `/home/user/Documents` → MEGA `/Documents` (direction: both)
4. On PC2: add `/home/user/Documents` → MEGA `/Documents` (direction: both)
5. Sync PC1 first (uploads new files), then sync PC2 (downloads them)

## Architecture

```
megasync/
├── app.py                 # FastAPI application + routes
├── requirements.txt
├── megasync.db           # SQLite database (auto-created)
├── core/
│   ├── database.py       # DB models and CRUD
│   ├── engine.py         # MEGA API wrapper + sync logic
│   └── scheduler.py      # APScheduler background jobs
├── templates/            # Jinja2 HTML templates
│   ├── base.html
│   ├── dashboard.html
│   ├── profiles.html
│   ├── profile_detail.html
│   ├── browse.html
│   ├── logs.html
│   └── schedule.html
└── static/
    ├── css/style.css
    └── js/app.js
```

## API Endpoints

All UI actions have matching REST endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/profiles` | Create profile |
| POST | `/api/profiles/{id}/test` | Test MEGA connection |
| POST | `/api/profiles/{id}/delete` | Delete profile |
| POST | `/api/watched-paths` | Add watched path |
| POST | `/api/watched-paths/{id}/toggle` | Enable/disable |
| POST | `/api/sync/{profile_id}` | Trigger full sync |
| POST | `/api/sync-path/{wp_id}` | Sync single path |
| GET  | `/api/diff/{wp_id}` | Compute local/remote diff |
| GET  | `/api/remote-files/{profile_id}` | List MEGA files |
| GET  | `/api/browse?path=...` | Browse local FS |
| GET  | `/api/logs` | Get sync logs |
| POST | `/api/schedule` | Update schedule config |

## Security Note

This app stores MEGA credentials in a local SQLite database.
It is designed to run **only on localhost** (127.0.0.1).
Do not expose it to the internet without adding authentication.
# MegaSync

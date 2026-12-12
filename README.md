# File Integrity Monitoring System (FIM)

A real-time File Integrity Monitoring System with a dark cybersecurity dashboard.
It stores a trusted SHA-256 hash of every monitored file and raises an alert
the moment a file is created, modified or deleted.

## Features
- SHA-256 baseline for every file, stored permanently in SQLite
- Real-time detection with Watchdog (no manual refresh)
- Monitor the demo folder or any folder on your computer
- Alerts with severity (Low / Medium / High) and a full activity log
- "What changed" viewer: removed lines in red, added lines in green
- One-click Restore of a modified or deleted text file
- Manual scan, Start / Stop monitoring, accept new baseline
- CSV reports for alerts, activity and files
- Works fully offline

## Tech stack
Python, Flask, Watchdog, SQLite, HTML5, CSS3, JavaScript, SHA-256 (hashlib)

## How to run
pip install -r requirements.txt
python backend/app.py
Open http://127.0.0.1:5000

## Authors
Mahnoor Hassan, BSIT-6A

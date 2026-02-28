# ShiftTrack — Open Source Shift Management System

![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-1.0-green)
![Languages](https://img.shields.io/badge/languages-AR%20%7C%20TR%20%7C%20EN-orange)
![Offline](https://img.shields.io/badge/offline-ready-brightgreen)

A fully offline, single-file Progressive Web App for managing employee shift attendance. No server, no database, no installation — just open the HTML file.

---

## Features

- **3-Language Support** — Arabic, Turkish, English with auto-detection
- **100% Offline** — all data stored in browser localStorage, no internet required
- **3 Access Roles** — Admin, Shift Manager, Viewer
- **Daily Attendance** — Present, Absent, Vacation, Holiday, Sunday
- **Entry / Exit / Break / Overtime / Delay** per employee
- **Monthly & Annual Reports** with CSV export
- **Bulk Actions** — set entry/exit/break for all employees at once
- **User Management** — add/remove users with hashed access codes
- **Recycle Bin** — soft-delete and restore employees
- **Access Log** — track who logged in and when
- **Backup & Restore** — export/import all data as JSON
- **Dark Mode** with persistence
- **PWA Ready** — installable on desktop and mobile

---

## Quick Start

1. Download `index.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)
3. Log in with the default codes:

| Role | Code |
|------|------|
| Admin | `1234` |
| Shift B Manager | `2222` |
| Viewer | `1111` |

> **Change these immediately** after first login via Admin → Users panel.

---

## Technical Stack

- Single HTML file — no build step, no dependencies to install
- Tailwind CSS + Font Awesome via CDN
- Pure-JS SHA-256 (works on `file://` protocol)
- localStorage for all data persistence

---

## License

MIT License — see [LICENSE](LICENSE)

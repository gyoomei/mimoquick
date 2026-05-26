# ⚡ MiMoQuick

### Quick Notes & Reminders — Powered by Xiaomi MiMo V2.5

A fully client-side quick notes and reminders tool. Type and press Enter to add notes instantly. Set due dates with browser notification reminders. Organize with tags, search, and filters. All data persists in localStorage — zero servers, zero accounts.

[![Live Demo](https://img.shields.io/badge/Live-Demo-000?style=for-the-badge&logo=github)](https://gyoomei.github.io/mimoquick/)
[![Try Now](https://img.shields.io/badge/Try-Now-22c55e?style=for-the-badge&logo=googlechrome)](https://gyoomei.github.io/mimoquick/)
[![AI](https://img.shields.io/badge/AI-Xiaomi%20MiMo%20V2.5-f97316?style=for-the-badge)](https://mimo.xiaomi.com/)
[![Zero API](https://img.shields.io/badge/Zero-API-22c55e?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## 📖 The Problem

Note-taking apps require accounts, sync, and are heavyweight for quick capture. There's no instant browser-based notes tool with due dates, reminders, and tags — just type and press Enter.

## ✨ How it works

```
You type:     Note title + Enter → instantly saved
You add:      Due date, tags, details (optional)
You filter:   All / Active / Done / Overdue / Today
You get:      Browser notification when note is due
```

**That's the entire UX** — type, save, done. No accounts, no internet needed.

## 🎯 Core Features

| Capability | Detail |
|---|---|
| Quick Input | Type title + Enter → instant save |
| Due Dates | Set date, get browser notification reminder |
| Tags | Add tags for organization, filter by tag |
| Search | Instant search across title, body, tags |
| Filters | All / Active / Done / Overdue / Today |
| Check/Uncheck | Toggle done with circular checkbox |
| Edit | Edit any note inline |
| Stats | Total / Active / Done / Today / Overdue counters |
| Export/Import | JSON backup for data portability |
| Clear Done | Bulk clear completed notes |
| Dark/Light | Toggle with persistence |

## 🛠️ Stack

- **Frontend:** Vanilla JavaScript, single HTML file (~19KB)
- **Storage:** localStorage for notes
- **Notifications:** Browser Notification API for due reminders
- **Fonts:** [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) + [Outfit](https://fonts.google.com/specimen/Outfit) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono)
- **Hosting:** GitHub Pages (zero infra cost)

## 🚀 Quick Start

```bash
git clone https://github.com/gyoomei/mimoquick.git
open mimoquick/index.html
```

## 📄 License

MIT — free for personal and commercial use.

**Built with 🧠 [Xiaomi MiMo V2.5](https://mimo.xiaomi.com/) · Submitted to [MiMo 100T program](https://mimo.xiaomi.com/)**

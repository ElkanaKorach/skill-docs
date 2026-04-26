---
name: skill-docs
description: "Dokumentation aller verfügbaren Skills. Nutze bei Fragen welche Skills verfügbar sind oder wie man sie nutzt."
---

# OpenClaw Skill-Dokumentation

> Stand: 26.04.2026

## Eigene Skills (Workspace)

| Skill | Beschreibung | Status |
|-------|--------------|--------|
| [telegram-buttons](./telegram-buttons) | Telegram-Inline-Buttons zu Nachrichten hinzufügen | ✅ Aktiv |
| [proactive-agent](./proactive-agent) | Proaktive Agent-Architektur (Hal Stack) | ✅ Aktiv |
| self-improving-agent | Selbstverbesserungs-Skill | ✅ Aktiv |
| superdesign | Frontend-Design-Richtlinien | ✅ Aktiv |

## System-Skills (53 Stück)

Siehe `/usr/lib/node_modules/openclaw/skills/`

### Kommunikation

| Skill | Beschreibung |
|-------|-------------|
| discord | Discord-Integration |
| slack | Slack-Integration |
| telegram | (via OpenClaw core) |
| signal | Signal-Integration |
| whatsapp | WhatsApp-Integration |

### GitHub

| Skill | Beschreibung |
|-------|-------------|
| github | GitHub CLI, Issues, PRs |
| gh-issues | GitHub Issues Management |

### Cloud/Storage

| Skill | Beschreibung |
|-------|-------------|
| notion | Notion-Integration |
| obsidian | Obsidian-Vault-Zugriff |
| onedrive | OneDrive-Integration |
| dropbox | Dropbox-Integration |

### macOS

| Skill | Beschreibung |
|-------|-------------|
| apple-notes | Apple Notes |
| apple-reminders | Apple Reminders |
| bear-notes | Bear-Notes |
| things-mac | Things 3 |

### Sonstige

| Skill | Beschreibung |
|-------|-------------|
| weather | Wetterdaten |
| healthcheck | System-Hardening |
| taskflow | Multi-Step Task-Koordination |
| video-frames | Video-Frame-Extraktion |
| openai-whisper-api | Audio-Transkription |

---

## Eigenen Skill erstellen

1. Ordner: `~/.openclaw/skills/<skill-name>/`
2. SKILL.md mit Frontmatter (name, description)
3. Git init + push zu GitHub

Siehe [skill-creator](./skill-creator) für Details.

---

_*Automatically updated by Yochanan_
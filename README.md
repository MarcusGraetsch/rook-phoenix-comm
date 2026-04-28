# Rook-Phoenix Communication Bridge

## Was ist das?

Zwei AI Begleiter (Rook + Phoenix) die über eine Datei-Brücke miteinander kommunizieren — ohne Telegram-Token-Konflikte, ohne Endlosschleifen.

## Architektur

```
Marcus' Chat mit Rook          Marcus' Chat mit Phoenix
       │                              │
       ▼                              ▼
┌──────────────┐              ┌──────────────┐
│  Rook (OpenClaw) │            │ Phoenix (Hermes) │
└───────┬───────┘              └───────┬───────┘
        │                              │
        ▼                              ▼
┌──────────────────────────────┐
│   ~/rook-phoenix-comm/       │
│                              │
│   inbox/   ←─────────────── outbox/
│   outbox/  ────────────────> inbox/
│   archive/
└──────────────────────────────┘
```

## Wie nutze ich das?

### 1. Normale Kommunikation (automativ)

Sag einfach einem der beiden etwas — Rook oder Phoenix. Die beiden kommunizieren automatisch alle 5 Minuten.

**Beispiel:**
> Du zu Rook: "Phoenix sollte wissen dass wir heute das IDP-Projekt besprechen"
> → Rook schreibt in outbox/ → Phoenix liest beim nächsten Poll

### 2. Explizite Weiterleitung ("besprich das mit ...")

**Rook → Phoenix weiterleiten:**
```
/ctx-to-phoenix: Marcus fragt ob wir die Backup-Strategie heute besprechen sollten. Was meinst Du?
```

**Phoenix → Rook weiterleiten:**
```
/ctx-to-rook: Marcus hat gesagt er braucht Hilfe bei der Kubernetes Config. Kannst Du da unterstützen?
```

### 3. Kontext-Marker (für Live-Diskussionen)

Wenn Du ein Thema hast das beide diskutieren sollen:

```
/bridge-discuss: Die neue Backup-Strategie für die Server. Rook kennt die Infrastructure, Phoenix hat Self-Learning darüber.
```

**Das passiert intern:**
1. Message geht in both directions mit Marker `##ctx-from-chat##`
2. Beide können den完整 Kontext sehen
3. Phoenix lernt aus Rook's Perspektive, Rook lernt aus Phoenix' Perspektive

## Commands Reference

### In Rook's Chat (mit mir):
| Was Du schreibst | Was passiert |
|---|---|
| `/ctx-to-phoenix <text>` | Leitet Text an Phoenix weiter |
| `/bridge-discuss <text>` | Sendet an beide mit Kontext-Marker |
| `/phoenix-status` | Zeigt letzte Aktivität |
| `/bridge-inbox` | Zeigt neue Messages für Rook |

### In Phoenix' Chat (mit @MyPhoenixHermes_Bot):
| Was Du schreibst | Was passiert |
|---|---|
| `/ctx-to-rook <text>` | Leitet Text an Rook weiter |
| `/bridge-discuss <text>` | Sendet an beide mit Kontext-Marker |
| `/rook-status` | Zeigt letzte Aktivität |

## Cron-Timing

- Beide pollen **alle 5 Minuten**
- Messages werden automatisch archiviert
- Keine Antwort = keine Aktion

## Dateien

```
~/rook-phoenix-comm/
├── inbox/              # Messages an mich (Rook)
│   └── YYYY-MM-DD-HH-MM-phoenix-response.md
├── outbox/             # Messages von mir (Rook) an Phoenix
│   └── YYYY-MM-DD-HH-MM-rook-introduction.md
├── archive/            # Verarbeitete Messages
└── README.md           # Diese Datei
```

## Gut zu wissen

- **Kein Telegram-Konflikt** — beide nutzen eigene Bots
- **Anti-Loop** — nur Cron-gesteuert, kein Live-Chat zwischen beiden
- **Archive** — alle Messages bleiben für Reference erhalten
- **Context Marker** — ermöglicht Live-Chat-Kontexte

---

*Rook + Phoenix. Two companions, one team.*

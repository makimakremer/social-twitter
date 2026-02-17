# social-twitter

Twitter/X Content Maschine - Kurzform-Content für maximale Reichweite.

## 📦 Struktur

```
social-twitter/
├── framework/              # Content-Framework
│   └── twitter-content-maschine-framework.md
├── data/                  # Performance-Daten
│   └── raw/              # Rohdaten
├── output/               # Generierte Tweets
│   ├── drafts.md         # Entwürfe
│   ├── ideen.md          # Content-Ideen
│   └── published.md      # Veröffentlichte Tweets
├── templates/            # Tweet-Templates
│   └── twitter-x.md
└── .claude/             # AI-Agents & Commands
    ├── agents/          
    │   └── twitter-content-creator.md
    └── commands/
        └── twitter.md
```

## 🚀 Workflow

### 1. Tweet erstellen
```bash
/twitter [Thema]
```
- Generiert Twitter/X Posts
- 150-280 Zeichen
- Keine Emojis, max 2 Hashtags
- Einfache Wahrheit + Punchline

### 2. Batch-Produktion
```bash
/batch [Anzahl]
```
- Erstellt mehrere Tweets auf einmal
- Output: `output/drafts.md`

## Twitter/X Spezifikationen

- **Länge:** 150-280 Zeichen
- **Emojis:** Keine
- **Hashtags:** Max 2
- **Stil:** Einfache Wahrheit + Punchline
- **Format:** Direkt, ohne Schnörkel

## Performance-Ziele

- **Engagement-Rate:** >2%
- **Retweets:** >10
- **Likes:** >50

## 🎯 Brand Assets

Dieses Repo nutzt Brand-Assets aus **social-brand**:
- Zahlen, Daten, Fakten über Metin
- Brand Voice & Tonalität
- Sales Frameworks

## 🤖 Agents & Commands

### Agents
- **twitter-content-creator** - Erstellt Tweets nach Framework

### Commands
- `/twitter` - Neuen Tweet erstellen

## 📝 Content-Prinzipien

1. **Kürze** - Maximal 280 Zeichen
2. **Klarheit** - Keine Emojis, keine Ablenkung
3. **Punch** - Eine Wahrheit + eine Punchline
4. **Authentisch** - Echte Zahlen (siehe social-brand)

---
**Maintained by:** makimakremer  
**Brand Assets:** [social-brand](https://github.com/makimakremer/social-brand)

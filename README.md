# 📡 StreamDeck

> Stream Manager — AI-generated full-stack web application

Live stream management dashboard with chat overlay, viewer analytics, scene switching, and alert queue system.

**Built by [MiMo](https://100t.xiaomimimo.com/)** 🤖

---

## 📸 Screenshots

### Dashboard View
![StreamDeck Dashboard](screenshots/project_StreamDeck_dashboard.png)

### Full Page
![StreamDeck Full Page](screenshots/project_StreamDeck_full.png)

---

## ✨ Features

- Scene quick-switch
- Viewer count chart
- Chat message feed
- Alert queue panel
- Stream health stats
- OBS-style controls

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                  StreamDeck Frontend                  │
├─────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ index.html│  │ style.css │  │  script.js   │  │
│  │  (Layout) │  │ (Styling) │  │ (Logic+Data) │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│        │              │              │           │
│        └──────────────┼──────────────┘           │
│                       │                          │
│              ┌────────▼────────┐                 │
│              │   DOM Rendering  │                 │
│              │   Event Handlers │                 │
│              │   Chart Canvas   │                 │
│              └─────────────────┘                 │
└─────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Kania-agent/StreamDeck.git
cd StreamDeck

# Install & Run
npm install
npm start
```

---

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Flexbox + Grid layout, responsive design
- **JavaScript** (ES6+) — DOM manipulation, Canvas API
- **Canvas API** — Data visualization charts

---

## 📄 License

MIT © Kania-agent

---

*This project was built as part of the [MiMo](https://100t.xiaomimimo.com/) developer grant program.*

# ⚔️ Tiny Battle Arena

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Canvas 2D](https://img.shields.io/badge/Canvas-2D-22C55E?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Single File](https://img.shields.io/badge/Single_File-HTML-4CAF50?style=for-the-badge)
![No Dependencies](https://img.shields.io/badge/Zero-Dependencies-4CAF50?style=for-the-badge)
![Auto-Fire](https://img.shields.io/badge/Auto-Fire-Weapons-FF6B6B?style=for-the-badge)
![Mobile Ready](https://img.shields.io/badge/Mobile-Touch_Controls-8B5CF6?style=for-the-badge)
![Save](https://img.shields.io/badge/Save-LocalStorage-FFA500?style=for-the-badge)

**A top-down arena survival game in one self-contained HTML file.**

*Move · Auto-fire · Special · Survive the waves*

[🚀 Run](#-run) • [🎮 Controls](#-controls) • [🔧 Where to Tweak](#-where-to-tweak-inside-indexhtml) • [🏗️ Architecture](#️-architecture) • [💾 Saving](#-saving)

</div>

---

## 📖 Overview

**Tiny Battle Arena** is a **top-down arena survival game** in **one self-contained HTML file** — **HTML5 Canvas, vanilla JS, no dependencies.**

### Core Idea

> **Move. Survive. Auto-fire.**
>
> **Weapons fire automatically at the nearest enemy** — **you focus on movement and timing your special.**

### The Arena Loop

```mermaid
flowchart LR
    Start["🎬 Start run"] --> Move["🕹️ Move<br/>WASD / drag"]
    Move --> Auto["🎯 Auto-fire<br/>nearest enemy"]
    Auto --> Special["💥 Special<br/>Space / tap"]
    Special --> Wave["🌊 Waves<br/>enemies scale"]
    Wave --> Boss["👹 Boss<br/><em>wave milestones</em>"]
    Boss --> Reward["🪙 Coins<br/>best score"]
    Reward --> Shop["🛒 Shop<br/>unlocks · upgrades"]
    Shop --> Start

    style Start fill:#61DAFB,color:#000
    style Move fill:#8B5CF6,color:#fff
    style Auto fill:#FF6B6B,color:#fff
    style Special fill:#FFD700,color:#000
    style Wave fill:#22C55E,color:#fff
    style Boss fill:#8B0000,color:#fff
    style Reward fill:#FFB454,color:#000
    style Shop fill:#0f3460,color:#fff
```

---

## 🚀 Run

### Option 1 — Just Open It

**Open `index.html`** in any modern browser.

### Option 2 — Serve Locally

```bash
python3 -m http.server 8000
```

Then visit **http://localhost:8000**.

---

## 🎮 Controls

### 🖥️ Desktop

<div align="center">

| Key | Action |
|:---:|--------|
| **W A S D** / **Arrow keys** | Move |
| **Space** | Special |
| **Esc** | Pause |

</div>

### 📱 Mobile

<div align="center">

| Control | Action |
|:-------:|--------|
| **Drag on the left side** | Move |
| **Tap SPECIAL** *(right side)* | Special |

</div>

### ⚡ Auto-Fire

> **Weapons fire automatically at the nearest enemy.**
>
> **No aiming required** — **you focus on movement and timing your special.**

---

## 🔧 Where to Tweak *(Inside `index.html`)*

> **Everything tunable lives in one file.** **No build step, no separate config.**

<div align="center">

| What to Tweak | Where |
|:-------------:|-------|
| **🗡️ Weapons** | **`WP` table** *(damage, cooldown, range)* **and `fire()`** |
| **👹 Enemies** | **`EN` table** **and `spawnAt()` / `spawnE()`** |
| **📈 Difficulty** | **Wave length** *(`g.wt>=30`)* · **spawn rate and scaling** in `upd()` and `spawnE()` · **boss HP** in `spawnBoss()` |
| **🎭 Characters** | **`CH` table** |
| **⬆️ Upgrades** | **`UP` table** |
| **🛒 Shop** | **`SH`** |

</div>

---

## 🏗️ Architecture

### System Overview

```mermaid
flowchart TB
    subgraph FILE["📄 index.html — The Entire Game"]
        direction TB

        subgraph RENDER["🎨 Rendering"]
            Canvas["Canvas 2D<br/>arena · enemies · effects"]
        end

        subgraph GAME["⚙️ Game Loop"]
            Update["Update loop<br/>movement · collisions<br/>spawns · scaling"]
            Fire["Auto-fire<br/>nearest enemy"]
            Waves["Wave system"]
            Boss["Boss spawns"]
        end

        subgraph DATA["📦 Data Tables"]
            WP["WP<br/>weapons"]
            EN["EN<br/>enemies"]
            CH["CH<br/>characters"]
            UP["UP<br/>upgrades"]
            SH["SH<br/>shop"]
        end

        subgraph INPUT["🎮 Input"]
            Keyboard["Keyboard<br/>WASD · Space · Esc"]
            Touch["Touch<br/>drag · SPECIAL"]
        end

        subgraph PERSIST["💾 Persistence"]
            LS[("localStorage<br/>coins · unlocks · upgrades<br/>best score · settings")]
        end
    end

    INPUT --> GAME
    DATA --> GAME
    GAME --> RENDER
    GAME --> PERSIST

    style FILE fill:#1e293b,color:#fff
    style RENDER fill:#22C55E,color:#fff
    style GAME fill:#8B5CF6,color:#fff
    style DATA fill:#FFB454,color:#000
    style INPUT fill:#61DAFB,color:#000
    style PERSIST fill:#FFA500,color:#000
```

### Design Principles

<div align="center">

| Principle | Implementation |
|:---------:|---------------|
| **📄 One file, zero dependencies** | **The whole game is `index.html`** — **no build step, no bundler, no packages** |
| **⚡ Auto-fire** | **Weapons target the nearest enemy** — **the player focuses on movement** |
| **📊 Content is data** | **Weapons, enemies, characters, upgrades, and shop items** are **data tables** — easy to tweak |
| **📈 Difficulty scales** | **Wave length, spawn rate, and boss HP** all tuned in one place |
| **🎮 Desktop and mobile parity** | **Keyboard on desktop** · **drag + tap on mobile** |
| **💾 Local persistence** | **Coins, unlocks, upgrades, best score, and settings** saved in `localStorage` |
| **🔧 Everything tunable in one file** | **No separate config** — **`WP`, `EN`, `CH`, `UP`, `SH` are all in `index.html`** |

</div>

---

## 💾 Saving

> **Progress is saved in `localStorage`.**

### What's Saved

<div align="center">

| Data | Details |
|:----:|---------|
| **🪙 Coins** | **Persistent currency** |
| **🔓 Unlocks** | **Characters and weapons** |
| **⬆️ Upgrades** | **Purchased from the shop** |
| **🏆 Best Score** | **Your record across runs** |
| **⚙️ Settings** | **Your preferences** |

</div>

### 🔄 Starting Fresh

**Clear this site's data** in your browser's settings.

---

## 🗺️ Roadmap

### ✅ Current

- [x] Single-file, dependency-free HTML game
- [x] Canvas 2D rendering
- [x] Top-down arena survival gameplay
- [x] **Auto-fire** targeting the nearest enemy
- [x] **Special ability** via Space or tap
- [x] **Wave system** with scaling difficulty
- [x] **Boss spawns** at milestones
- [x] Desktop keyboard controls — WASD / arrows, Space, Esc
- [x] Mobile touch controls — drag to move, tap for special
- [x] **`WP` weapons table** — damage, cooldown, range
- [x] **`EN` enemies table** with `spawnAt()` and `spawnE()`
- [x] **Difficulty tuning** — wave length, spawn rate, boss HP
- [x] **`CH` characters table**
- [x] **`UP` upgrades table**
- [x] **`SH` shop**
- [x] **Coins, unlocks, upgrades, best score, and settings** saved in `localStorage`
- [x] Runs from `file://` or any static server

### 🔜 Future Ideas

- [ ] **Additional characters** beyond the current `CH` table
- [ ] **Additional weapons** beyond the current `WP` table
- [ ] **Additional enemy types** beyond the current `EN` table
- [ ] **Additional upgrades** beyond the current `UP` table
- [ ] **Additional shop items** beyond the current `SH`
- [ ] **Local leaderboards** — best score per character
- [ ] **Achievements** — milestone tracking
- [ ] **Sound effects** — synthesized with Web Audio
- [ ] **Background music** — synthesized per wave
- [ ] **Additional game modes** — endless, time attack
- [ ] **Boss variety** — different boss patterns per milestone
- [ ] **Particle effects** — visual polish for hits and deaths

---

## 🤝 Contributing

Contributions are welcome. Please:

1. Fork the repository
2. **Keep it single-file** — no external build step, no bundler
3. **Keep it dependency-free** — no frameworks, no assets
4. **Keep content in the data tables** — `WP`, `EN`, `CH`, `UP`, `SH` are the extension points
5. **Preserve auto-fire** — it's the core control model
6. **Keep desktop and mobile parity** — every action needs both
7. **Preserve `localStorage` compatibility** without a migration path
8. **Test in Chrome, Edge, Firefox, and Safari** before submitting
9. Submit a Pull Request

### Guidelines

- **Never add a required external dependency**
- **Never require a build step** — `index.html` and nothing else
- **Never break the data tables** — tweaking balance should be a data change, not a code change
- **Never break the auto-fire targeting**
- **Never present a stub as a feature**

---

## 📜 License

MIT — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- **Canvas 2D** — for making a full arena game possible in one file
- **Every arena survival game that ever made you chase "one more wave"** — this one's for you

---

<div align="center">

### ⚔️ MOVE. AUTO-FIRE. SURVIVE. UPGRADE.

**A top-down arena survival game in one self-contained HTML file.**

**Zero dependencies. Auto-fire. Everything tunable in one file.**

<br>

> 🔧 **Weapons, enemies, characters, upgrades, and shop** — **all in `index.html`**

<br>

⭐ If Tiny Battle Arena kept you in the fight, consider giving it a star.

<br>

[⬆ Back to Top](#️-tiny-battle-arena)

</div>

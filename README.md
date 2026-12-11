# Tiny Battle Arena

Top-down arena survival game in one self-contained HTML file (HTML5 Canvas, vanilla JS, no dependencies).

## Run
Open `index.html` in any modern browser, or serve the folder: `python3 -m http.server 8000` then visit http://localhost:8000

## Controls
- Desktop: WASD / arrow keys to move, Space for special, Esc to pause
- Mobile: drag on the left side to move, tap SPECIAL on the right
- Weapons fire automatically at the nearest enemy

## Where to tweak (inside index.html)
- Weapons: `WP` table (damage, cooldown, range) and `fire()`
- Enemies: `EN` table and `spawnAt()` / `spawnE()`
- Difficulty: wave length (`g.wt>=30`), spawn rate and scaling in `upd()` and `spawnE()`, boss HP in `spawnBoss()`
- Characters: `CH` table; upgrades: `UP` table; shop: `SH`

Progress (coins, unlocks, upgrades, best score, settings) is saved in localStorage.

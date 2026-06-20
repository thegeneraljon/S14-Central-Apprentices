# Pocket Monsters — Verdant Quest

An old-school, Game Boy–style monster-catching RPG that runs entirely in your
phone's browser. Single file, no install, no internet needed after loading.
All creatures are original designs (a loving homage to the classics).

## How to play on your phone

Pick whichever is easiest:

1. **GitHub Pages (recommended — gives you a link to open on your phone):**
   - In this repo go to **Settings → Pages**.
   - Under *Build and deployment*, set **Source: Deploy from a branch**,
     pick the branch `claude/pokemon-game-mobile-xsbto5` (or `main` after
     merging) and folder `/ (root)`, then **Save**.
   - After a minute GitHub gives you a URL like
     `https://<you>.github.io/s14-central-apprentices/`. Open it on your phone
     and tap **Add to Home Screen** for a full-screen, app-like experience.

2. **Just open the file:** download `index.html` to your phone and open it in
   any browser.

## Controls

On-screen buttons are built in for touch:

- **D-pad** — walk around the world / move menu selections
- **A** — confirm, talk, attack
- **B** — cancel / go back
- **Start** — open the menu (Monsters, Bag, Save, Heal)

Keyboard also works on desktop: arrow keys, **Z** = A, **X** = B, **Enter** = Start.

## What's in the game

- Tile-based overworld with a town, routes, water and tall grass
- Choose your starter: **Emberpup** (Fire), **Aquafin** (Water), or **Leaflet** (Grass)
- Random encounters in tall grass with 7 catchable species
- Turn-based battles: Fight, Bag, switch Monsters, Run
- A full type chart (Fire/Water/Grass/Spark/Rock/Normal) with super-effective hits & STAB
- Leveling, learning new moves, and **evolution** (Emberpup → Cindermane at Lv.16)
- Catch wild monsters with Poké Balls, heal with Potions
- **Auto-save** to your browser (localStorage) — pick up right where you left off

Tip: if all your monsters faint you'll wake up back in town, fully healed.
Use **Start → Heal** any time for a free rest.

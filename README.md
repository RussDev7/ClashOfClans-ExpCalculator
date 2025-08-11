# Clash of Clans – Advanced EXP Calculator

A tiny, fast, and responsive web tool to calculate **player experience (XP)** in _Clash of Clans_.  
It includes XP-to-next-level, total XP to a target level, XP from level A → level B, and **building XP from upgrade time**.

> **Tech:** Pure HTML/CSS/JS — no build step, no dependencies.

---

## ✨ Features

- **XP to next (target) level** (e.g., input `201` shows XP from **200 → 201**)
- **Total XP** needed to reach a given level from level 1
- **XP between two levels** (from → to), clamped to 0 if `to ≤ from`
- **Building XP** from upgrade time using `floor(√seconds)`
- **Responsive UI** with clean layout (grid/flex), mobile-friendly
- **Keyboard shortcuts:** press **Enter** in any input to calculate
- **No external libraries** — just open `index.html` and go

---

## 🚀 Quick Start

1. Clone or download this repo.
2. Open `index.html` in any modern browser.
3. Type values and click **Calculate** (or press **Enter**).

You can also host it anywhere static (GitHub Pages, Netlify, etc.).

---

## 🧮 How the math works

### 1) XP needed to reach the **next (target) level**:
Let **L** be the **target** level (the level you’re going to):

- `L = 1` → `0` (already level 1)
- `L = 2` → `30` _(special case)_
- `3 ≤ L ≤ 201` → `50 * (L - 2)`
- `202 ≤ L ≤ 300` → `500 * (L - 201) + 9500`
- `L ≥ 301` → `1000 * (L - 301) + 60000`

Sanity checks:
- To **2** → `30`
- To **201** → `50 * 199 = 9,950`
- To **202** → `500 * 1 + 9,500 = 10,000`
- To **300** → `500 * 99 + 9,500 = 59,000`
- To **301** → `1,000 * 0 + 60,000 = 60,000`

### 2) **Total XP** required to reach level **L** from level 1:
- `L = 1` → `0`
- `2 ≤ L ≤ 201` → `25*(L - 1)*(L - 2) + 30`
- `202 ≤ L ≤ 299` → `250*(L - 200)^2 + 9250*(L - 200) + 985,530`
- `L ≥ 300` → `500*(L - 300)^2 + 59,500*(L - 300) + 4,410,530`

### 3) XP to go from level **A** → **B**:
`max(0, TotalXP(B) - TotalXP(A))`

### 4) **Building XP** from upgrade time:
Given **days**, **hours**, **minutes**:
- `seconds = days*86400 + hours*3600 + minutes*60`
- `buildingXP = floor( sqrt(seconds) )`

Example: 1 day (86,400s) → `floor(√86400) = 293`

---

## 🖥️ UI & UX

- **Responsive layout**: cards stack vertically; inputs and buttons wrap on small screens.
- **Time inputs + Calculate button** share a single row when there’s space.
- **Footer** is thin and truly centered (flexbox) and won’t overlay content.
- Accessible labels via live regions for result text.

---

## 📂 Project structure

```
/
├─ index.html        # Single-file app (HTML + CSS + JS).
├─ images/
│  └─ tile.PNG       # Background tile.
└─ favicon.ico
```

> All logic is inline for portability. If you prefer, you can split CSS/JS into separate files.

---

## 🧩 Key functions (from `index.html`)

```js
function xpToReachTargetLevel(L) {
  if (L === 1) return 0;
  if (L === 2) return 30;
  if (L <= 201) return 50 * (L - 2);
  if (L <= 300) return 500 * (L - 201) + 9500;
  return 1000 * (L - 301) + 60000;
}

function totalXP(L) {
  if (L === 1) return 0;
  if (L <= 201) return (L - 1) * (L - 2) * 25 + 30;
  if (L <= 299) return 250 * (L - 200) ** 2 + 9250 * (L - 200) + 985_530;
  return 500 * (L - 300) ** 2 + 59_500 * (L - 300) + 4_410_530;
}
```

---

## 🔧 Development notes

- Change colors/sizing in the `:root` CSS variables at the top of the file.
- Layout uses modern **flex** and **grid**; safe in current evergreen browsers.
- All inputs are numeric; basic guards prevent negative/invalid values.
- Pressing **Enter** in any input triggers the associated calculation.

---

## 📜 Changelog (highlights)

- **2025-08-11**
  - Corrected XP formulas and level-1/level-2 edge cases.
  - Added robust input guards and number formatting.
  - Responsive layout refinements (button inline with time inputs).
  - Footer reworked (thinner, perfectly centered).
- **2021-10-09** – UI tweaks and minor fixes.
- **2021-03-07** – Initial release.

---

## 🙏 Credits

Created by **[D.RUSS#2430](https://discordapp.com/users/364835156587970580/)**  
This is a fan-made calculator and is not affiliated with Supercell.

---

## 📝 License

This project is licensed under the **GNU General Public License v3.0 or later (GPL-3.0-or-later)**.

- Copyright © 2025 **[RussDev7](https://github.com/RussDev7)**.
- You may redistribute and/or modify this software under the terms of the GPL as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.
- This program is distributed in the hope that it will be useful, but **WITHOUT ANY WARRANTY**; without even the implied warranty of **MERCHANTABILITY** or **FITNESS FOR A PARTICULAR PURPOSE**.

See the full license text in [`LICENSE`](LICENSE) and on the GNU site: <https://www.gnu.org/licenses/gpl-3.0.html>.

> By contributing code, you agree to license your contributions under the same GPL-3.0-or-later terms.

---

## 💡 Tips

- Live demo: [clashexpcalculator.webredirect.org](http://clashexpcalculator.webredirect.org/)
- Want a live demo? Enable **GitHub Pages** for this repo (Settings → Pages → Deploy from branch → `main`, root).
- Prefer a darker/lighter theme? Tweak `--brand`, `--danger`, and the panel/card colors in `:root`.

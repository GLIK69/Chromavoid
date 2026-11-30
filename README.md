# 🎨 Gharanshh Likhar — Portfolio

> An animated, game-themed portfolio where every section wears the look of a game I love, the mouse shoots rays, and you can play a mini-game without leaving the page.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black)
![No dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)

**Live site:** _add your link here after deploying (see [Deploy](#-deploy-free-on-github-pages))_
**Featured project:** CHROMAVOID, a colour-theory action platformer (prototype, still in development)

---

## ✨ Features

- **Game-themed sections.** As you scroll, the whole page re-skins itself: colours, heading font and background effects change per section.
  - Elden Ring (golden embers), Clair Obscur: Expedition 33 (painterly dabs), Sekiro (falling petals), Black Myth: Wukong (drifting clouds), Midnight Shift (neon scanlines) and my own CHROMAVOID rainbow.
  - Hover a game card to preview its theme, click to lock it, or use the badge at the bottom left to switch back to auto.
- **Ray cursor.** The mouse is a spinning sun of rays that stretches with speed, grows on hover and bursts on click, plus a soft paint trail.
- **Animated everything.** Loader screen, scroll progress bar, letters that swell as the mouse nears, typewriter roles, orbiting tech logos, scroll-reveal sections, tilt and spotlight cards, magnetic buttons, live skill meters.
- **Live creative demos.**
  - 2D animation: a frame-by-frame bouncing ball with onion skinning (OpenToonz-style).
  - 3D: a rotating Blender-style wireframe cube that follows the mouse.
- **Playable mini-game.** "Paint Rush": mix R, G and B (keys `1` `2` `3`), match the colour on each cube and click to fire. Best score is saved in `localStorage`.
- **Honest project section.** CHROMAVOID is clearly labelled as a prototype under development, with a "Dream builds" roadmap.
- **Light and dark aware** for the default theme, responsive, and respects `prefers-reduced-motion`.

---

## 🧰 Tech stack

| Area | What I used |
| --- | --- |
| Markup / style | HTML5, modern CSS (custom properties, grid, `backdrop-filter`, `clip`/gradient text) |
| Logic | Vanilla JavaScript (no frameworks, no build step) |
| Graphics | HTML Canvas 2D (background particles, cursor rays, mini-game, animation demos) |
| Icons | Hand-written inline SVG (simplified Python, C, C++, Blender, OpenToonz, prompting and game icons, not official artwork) |
| Fonts | Space Grotesk, JetBrains Mono, Cinzel, Shippori Mincho, VT323 (Google Fonts) |

Everything lives in a single file, so there is nothing to install.

---

## 🚀 Run locally

```bash
git clone https://github.com/GLIK69/<your-repo-name>.git
cd <your-repo-name>
# just open the file:
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Or serve it: `python -m http.server 8000` and visit <http://localhost:8000>.

> If your file is called `portfolio.html`, rename it to `index.html` so GitHub Pages serves it automatically.

---

## 🌍 Deploy free on GitHub Pages

1. Push the repo to GitHub (see below).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://glik69.github.io/<your-repo-name>/`.

First push:

```bash
git init
git add index.html README.md
git commit -m "Add portfolio"
git branch -M main
git remote add origin https://github.com/GLIK69/<your-repo-name>.git
git push -u origin main
```

---

## 🛠️ Customize

Open `index.html` and look near the top of the `<script>`:

```js
const ME = {
  name: 'GHARANSHH LIKHAR',
  email: '…',
  github: 'https://github.com/GLIK69',
  linkedin: 'https://www.linkedin.com/in/…',
  game: 'https://…',            // link to the playable CHROMAVOID prototype
  roles: ['CSE Student', 'Game Developer', …]
};
const SK = [['py','Python','description',85], …]; // skill cards and meter levels (0–100)
const HB = [['🎮','Game design'], …];             // hobbies
const TH = { elden:{…}, sekiro:{…}, … };           // game themes: colours, font, effect
const LOVE = [[…]];                                 // "Games that shaped me" cards
```

- **Add a game theme:** add an entry to `TH` (colours, background, heading font, effect `ember | petal | cloud | paint | scan`), then give a section `data-th="yourKey"` or add it to `LOVE`.
- **Change skill levels:** edit the number at the end of each `SK` entry.
- **Update the game link:** change `ME.game`.

---

## 📁 Project structure

```
.
├── index.html   # the entire portfolio (HTML + CSS + JS)
└── README.md
```

---

## 🎮 About CHROMAVOID (featured project)

A world drained of colour by Nullus, the Hollow Crown. You play Ryn Vivid, a painter whose brush turns **colours into feelings and feelings into powers**: RGB for hope (Red/Anger, Green/Calm, Blue/Sorrow, mixing into Orange, Purple, Cyan and White) and CMYK for rage (Cyan/Despair, Magenta/Love, Yellow/Joy, combining into Black).

**Status:** prototype, actively being developed. A lot more is on the way.

---

## 🌐 Browser support

Latest Chrome, Edge, Firefox and Safari. The custom ray cursor only appears on devices with a mouse; touch devices get the normal experience.

---

## 📬 Contact

- 📧 gharanshhlikhar2007@gmail.com
- 💻 GitHub: [@GLIK69](https://github.com/GLIK69)
- 🔗 LinkedIn: [Gharanshh Likhar](https://www.linkedin.com/in/gharanshh-likhar-541368376/)

---

## 📄 License

© 2026 Gharanshh Likhar. All rights reserved. Please don't copy the site as-is. Ideas and learnings are welcome; message me if you want to reuse any part.

_Game names and trademarks mentioned (Elden Ring, Sekiro, Black Myth: Wukong, Midnight Shift, Clair Obscur: Expedition 33) belong to their respective owners and are referenced only as inspiration._


My chats and prompt given for the game:- [Colour-based brush combat game concept - Claude.pdf](https://github.com/user-attachments/files/35595425/Colour-based.brush.combat.game.concept.-.Claude.pdf)


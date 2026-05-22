# ⚡ DEV.FOLIO — Ultra Dark Portfolio

> A brutally modern, animation-heavy developer portfolio built with pure HTML, CSS & JavaScript. Zero frameworks. Zero compromises.

![Preview](https://img.shields.io/badge/Status-Live-00ffe7?style=for-the-badge&labelColor=030508)
![HTML](https://img.shields.io/badge/HTML5-030508?style=for-the-badge&logo=html5&logoColor=00ffe7)
![CSS](https://img.shields.io/badge/CSS3-030508?style=for-the-badge&logo=css3&logoColor=00ffe7)
![JavaScript](https://img.shields.io/badge/JavaScript-030508?style=for-the-badge&logo=javascript&logoColor=00ffe7)

---

## ✦ Features

- **Glitch Typography** — Hero text with CSS-only glitch animation on hover loop
- **Custom Cursor** — Magnetic cursor with smooth trailing effect & hover reactions
- **Ambient Orbs** — Mouse-parallax background orbs with blur and glow
- **Noise + Scanlines** — SVG noise texture + CSS scanline overlay for that CRT feel
- **Scroll Reveal** — IntersectionObserver-powered staggered entrance animations
- **Animated Timeline** — Experience section with animated dots and slide-in items
- **Counter Animation** — Stats count up from zero when scrolled into view
- **Terminal Block** — Fake terminal UI with blinking cursor
- **Cyberpunk Clip-Paths** — Corner-cut card aesthetic throughout
- **Active Nav** — Scroll-aware navigation highlighting

---

## 🎨 Design System

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#030508` | Primary background |
| `--accent` | `#00ffe7` | Cyan — primary accent |
| `--accent2` | `#ff2d6b` | Pink-red — glitch / secondary |
| `--accent3` | `#7b5cff` | Purple — tertiary |
| `--text` | `#e8eaf0` | Body text |
| `--muted` | `#4a5568` | Subdued text |

**Fonts:** [Syne](https://fonts.google.com/specimen/Syne) (headings) · [DM Mono](https://fonts.google.com/specimen/DM+Mono) (body) · [Space Mono](https://fonts.google.com/specimen/Space+Mono) (UI elements)

---

## 🚀 Getting Started

This is a single-file portfolio — no build step, no npm install, no dependencies.

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/portfolio.git

# Open directly in browser
open index.html

# Or serve locally
npx serve .
# or
python -m http.server 8080
```

---

## 🌐 Deploy to GitHub Pages

1. Push `index.html` to the root of your repo
2. Go to **Settings → Pages**
3. Source: `Deploy from a branch` → `main` → `/ (root)`
4. Your site will be live at `https://YOUR_USERNAME.github.io/REPO_NAME`

---

## 🔧 Customization

All personal data is in plain HTML — just find and replace:

| Placeholder | Replace with |
|---|---|
| `John Doe` | Your name |
| `Istanbul, TR` | Your location |
| `hello@johndoe.dev` | Your email |
| `github.com/johndoe` | Your GitHub |
| `linkedin.com/in/johndoe` | Your LinkedIn |
| `twitter.com/johndoe` | Your Twitter / X |
| Project cards | Your actual projects |
| Timeline items | Your experience |
| Stat numbers | Your real numbers |

### Change the accent color

Edit `:root` in the `<style>` block:

```css
:root {
  --accent: #00ffe7;   /* swap to any color */
  --accent2: #ff2d6b;
  --accent3: #7b5cff;
}
```

---

## 📁 Structure

```
portfolio/
└── index.html      # Everything — HTML, CSS, JS in one file
```

---

## ⚙️ Browser Support

| Browser | Support |
|---|---|
| Chrome / Edge | ✅ Full |
| Firefox | ✅ Full |
| Safari | ✅ Full |
| Mobile Chrome/Safari | ✅ Responsive |

---

## 📄 License

MIT — do whatever you want with it. A star ⭐ is appreciated but not required.

---

<p align="center">
  Built with obsessive attention to detail · No frameworks · No excuses
  <br><br>
  <a href="https://YOUR_USERNAME.github.io/portfolio">Live Demo</a> ·
  <a href="mailto:hello@johndoe.dev">Contact</a>
</p>

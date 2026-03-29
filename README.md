# ODYSSEY — Into the Unknown

An Awwwards-quality interactive storytelling website built for the **Frontend Odyssey: The Interactive Web Experience Challenge**.

🌐 **[Live Demo](https://your-deployment-link.vercel.app)** · 🎨 **[Design Inspiration](https://awwwards.com)**

---

## ✨ Features

- **5 Narrative Sections** — Hero → Introduction → Chapters → Insight → Timeline → Conclusion
- **Custom Cursor** — Magnetic lag cursor with scale-on-hover
- **Star Field Canvas** — Animated procedural star background with parallax
- **Scroll Animations** — IntersectionObserver-based reveal effects throughout
- **Parallax Scrolling** — Insight section background text parallax
- **3D Card Tilt** — Perspective tilt on mousemove for chapter cards
- **Morphing Blob** — CSS keyframe animated SVG blob
- **Orbiting Rings** — Decorative animated orbit elements
- **Loading Screen** — Animated counter loader
- **Scroll Progress Bar** — Gradient progress indicator
- **Animated Counters** — Eased number count-up on scroll
- **Horizontal Timeline** — Scrollable snap timeline
- **Ticker Marquee** — Infinite horizontal scroll ticker
- **Fully Responsive** — Desktop, tablet, mobile with hamburger menu

---

## 🛠 Tech Stack

- **Pure HTML / CSS / Vanilla JS** — Zero dependencies, zero build step
- **Canvas API** — Star field animation
- **CSS Custom Properties** — Full theming system
- **IntersectionObserver API** — Performant scroll-triggered animations
- **CSS Animations & Keyframes** — Blob, orbit, ticker, reveal effects

---

## 🚀 Getting Started

### Option 1 — Open directly
Just open `index.html` in any modern browser. No build step needed.

### Option 2 — Local server (recommended)
```bash
# Python
python3 -m http.server 3000

# Node.js (npx)
npx serve .

# VS Code
# Install "Live Server" extension → right-click index.html → Open with Live Server
```

Then visit `http://localhost:3000`

---

## 📁 Project Structure

```
odyssey/
├── index.html        # Everything — HTML, CSS, JS in one file
└── README.md
```

---

## 🌍 Deployment

### Vercel
```bash
npm i -g vercel
vercel
```

### Netlify
Drag and drop the project folder at [netlify.com/drop](https://app.netlify.com/drop)

### GitHub Pages
1. Push to GitHub
2. Go to **Settings → Pages → Source → main branch**
3. Live at `https://yourusername.github.io/odyssey`

---

## 📋 Challenge Requirements Checklist

| Requirement | Status |
|---|---|
| 5+ narrative sections | ✅ Hero → Intro → Explore → Insight → Timeline → Conclusion |
| 2+ scroll effects | ✅ Parallax BG text, scroll-reveal animations, progress bar |
| 3+ interactive elements | ✅ Card tilt, timeline selector, cursor, hamburger, counters |
| 3+ animations | ✅ Stars, blob, orbits, ticker, reveals, loader |
| Responsive design | ✅ Mobile, tablet, desktop |
| Bonus: Custom cursor | ✅ |
| Bonus: Performance | ✅ IntersectionObserver, RAF-based animations |

---

## 📝 Project Description

**ODYSSEY — Into the Unknown** is an immersive storytelling experience built around the metaphor of a hero's journey. The narrative unfolds across six distinct chapters, each rendered with its own visual language and interaction model.

The experience opens with a living star field that responds to mouse movement, drawing the viewer into a cosmic void. As the user scrolls, the story unfolds through contrasting visual worlds — a dark, infinite cosmos and a warm, tactile paper world — each section using different animation techniques to reinforce its emotional tone.

The design system is built on a tension between **Unbounded** (geometric, bold, mechanical) and **DM Serif Display** (humanist, italic, organic), mirroring the story's tension between the known and unknown. Color tells the story too: rust for courage and urgency, teal for clarity and depth, gold for revelation.

Every interaction was designed to feel inevitable — the 3D card tilt, the parallax quote, the orbiting rings. The goal was an experience where technology disappears and only the story remains.

---

## 🏆 Judging Criteria Alignment

- **Creativity & Storytelling (30%)** — Original hero's journey narrative with visual metaphor system
- **Visual Design (25%)** — Distinctive type pairing, considered color palette, spatial composition
- **Animation & Interactivity (20%)** — Canvas stars, CSS blobs, JS tilt, parallax, counters
- **Responsiveness (15%)** — Fluid grid, mobile hamburger, touch-friendly timeline
- **Code Quality (10%)** — Clean CSS custom properties, modular JS functions, semantic HTML

---

*Built with ❤️ for the Frontend Odyssey Challenge*

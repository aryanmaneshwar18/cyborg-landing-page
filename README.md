# NEXUS CYBORG — Human. Evolved.

A responsive, visually stunning **cyborg-themed landing page** built with vanilla HTML, CSS, and JavaScript. Features a dark futuristic design with neon accents, glitch effects, and interactive animations.

![Theme](https://img.shields.io/badge/Theme-Cyborg%20%2F%20Cyberpunk-00f0ff?style=for-the-badge&labelColor=0a0a0f)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## ✨ Features

### Design & UI/UX
- **Dark Cyberpunk Aesthetic** — Deep blacks, neon cyan, electric blue, and magenta accents
- **Glassmorphism Cards** — Frosted glass effect on navigation and content cards
- **Glitch Text Effects** — Animated RGB split glitch on hero heading
- **Animated Cyborg Eye** — Rotating concentric rings with scanning animation
- **Interactive Particle System** — Canvas-based particles with mouse repulsion and network connections
- **CRT Scanline Overlay** — Subtle horizontal scanlines across the entire viewport
- **3D Card Tilt** — Augmentation cards respond to mouse position with perspective transforms

### Sections
1. **Hero** — Full-viewport intro with animated title, stats counter, and cyborg eye visual
2. **About** — Company story with animated feature cards and DNA helix visual
3. **Augmentations** — 4 product cards (Neural Cortex, Optic HUD, ExoFrame, DermalShield) with stat bars
4. **Tech Specs** — Terminal-style diagnostics display + circular progress metrics
5. **Testimonials** — Subject field reports with avatar badges and live status indicators
6. **Contact** — Application form with animated input underlines
7. **Footer** — Multi-column links with system status bar

### Interactivity & Animations
- Scroll-triggered reveal animations with staggered delays
- Animated number counters (subjects, integration rate, neural speed)
- Terminal typing effect on scroll
- Smooth scroll navigation with active section tracking
- Mobile hamburger menu with slide-in panel
- Form submission with status feedback animation
- Hover effects on all interactive elements

### Responsive Design
- Fully responsive from 320px to 4K displays
- Mobile-first breakpoints at 480px, 768px, 992px, 1200px
- Collapsible navigation with hamburger menu on mobile
- Stacked layouts for smaller viewports
- `prefers-reduced-motion` media query for accessibility

---

## 🚀 Getting Started

### Option 1: Open Directly
Simply open `index.html` in any modern browser — no build step required.

### Option 2: Local Server
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .
```

Then visit `http://localhost:8000`

---

## 📁 Project Structure

```
cyborg-landing-page/
├── index.html      # Semantic HTML structure with SEO meta tags
├── index.css       # Complete styling — dark theme, animations, responsive
├── script.js       # Particle system, scroll animations, interactions
└── README.md       # Documentation
```

---

## 🎨 Design Tokens

| Token | Value | Usage |
|-------|-------|-------|
| `--cyan` | `#00f0ff` | Primary accent, glows, borders |
| `--magenta` | `#ff00aa` | Secondary accent, gradients |
| `--bg-primary` | `#0a0a0f` | Main background |
| `--font-display` | Orbitron | Headings, badges, labels |
| `--font-body` | Rajdhani | Body text, descriptions |
| `--font-mono` | Share Tech Mono | Terminal, tags, technical text |

---

## 🌐 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

---

## 📄 License

MIT License — free for personal and commercial use.

# PixelArc Creative & Digital Studio

A high-fidelity creative agency website for **PixelArc**, featuring pixel-perfect visual typography, responsive layouts, dynamic reactive cursor physics, smooth scrolling, GSAP animations, interactive QR code WhatsApp integration, and rich motion components.

### Contact & Location
- **Brand:** PixelArc
- **Email:** pixelarccreatives@gmail.com
- **Phone / WhatsApp:** +91 7977896362
- **Location:** Airoli, Navi Mumbai

---

## 🚀 Quick Start / Local Preview

You can preview the project locally using any static web server:

### Option 1: Python HTTP Server (Built-in)
```bash
python3 -m http.server 8080
```
Then open [http://localhost:8080](http://localhost:8080) in your browser.

### Option 2: Node.js (npx serve or live-server)
```bash
npx serve .
```

### Option 3: VS Code / IDE Live Server
Right-click on `index.html` and select **"Open with Live Server"**.

---

## 📁 Project Architecture

```
PixelArc/
├── index.html                   # Homepage (Hero Vimeo video, Marquee, Values, Slider, Team, Capabilities, Clients, Footer)
├── work.html                    # Work Archive (Root fallback)
├── 404.html                     # 404 Page Not Found (Root fallback)
├── 404/
│   └── index.html               # 404 Clean URL directory mirror
├── work/
│   ├── index.html               # Work Archive (/work directory)
│   ├── back-2-school.html       # HEMA Back to School Case Study
│   ├── jumbo-carnaval.html      # Jumbo Carnaval Case Study
│   ├── kfc-kipsalon.html        # KFC Kipsalon Case Study
│   ├── feestje-bouwe-app-douwe.html
│   ├── squid-game.html
│   ├── netflix-ferry.html
│   ├── lava-wings.html
│   ├── naif-campaign.html
│   ├── oxxio.html
│   ├── hema-socials.html
│   ├── jumbo-socials.html
│   ├── kfc-socials.html
│   ├── netflix-socials.html
│   ├── smoothiebox.html
│   ├── your-next-story.html
│   └── <slug>/index.html        # Clean URL directory mirrors for each case study
├── vercel.json                  # Vercel deployment routing config
├── serve.json                   # npx serve clean URL rewrites
├── _redirects                   # Netlify & Cloudflare Pages clean URL rewrites
├── .htaccess                    # Apache clean URL and 404 rewrites
└── assets/
    ├── css/
    │   ├── truus.webflow.shared.css  # Core layout and components
    │   ├── slater.css                # Custom animations, variables, responsive breakpoints
    │   └── style.css                 # Overrides, stability & pointer-events protections
    └── js/
        └── main.js                   # Interactive logic: Lenis, GSAP, Custom Cursor, Wiggle, Vimeo, QR Code, Modals
```

---

## 🎨 Design System & Specifications

### 1. Typography
- **Display & Headings:** `Epilogue` (400 Regular, 900 Black) with tight letter spacing (`letter-spacing: -0.03em`) and lowercase styling.
- **Accents:** `Lora` (400 Italic) for serif highlights (`<em>from TV to TikTok</em>`, `<em>need:</em>`).
- **Body & Badges:** `DM Sans` (400 Regular, 600 SemiBold, 700 Bold).

### 2. Color Palette
- **Off-White:** `#f0ebe6` (`--color-offwhite`)
- **Dark:** `#000000` / `#111111` (`--color-dark`, `--color-black`)
- **Pink:** `#f0befa` (`--color-pink`)
- **Pastel Pink:** `#ffe1f0` (`--color-pastelpink`)
- **Blue:** `#82a0ff` (`--color-blue`)
- **Dark Blue:** `#4b69f0` (`--color-darkblue`)
- **Orange:** `#f5693c` (`--color-orange`)
- **Maroon Red:** `#a0325a` (`--color-maroonred`)
- **Pine Green:** `#2d7864` (`--color-green`)
- **Lime Light Green:** `#e6fab9` (`--color-lightgreen`)

---

## ✨ Key Interactive Systems

1. **Vimeo Video Controller with Audio Toggle:**
   - Autoplaying muted background video stream (`1100291628`).
   - Interactive mute/unmute overlay button with custom SVG speaker icon.
   - Expandable controls bar (play/pause and fullscreen).
2. **Custom Reactive Cursor:**
   - Smooth pointer interpolation (`tick()` loop).
   - Dynamic cursor modes: `mute` state over hero, `drag` state over carousels, `click` state over cards, `to Home` over the Truus logo.
3. **Momentum Hover / "Wiggle":**
   - Interactive cards tilt and wobble naturally according to mouse velocity and entry trajectory using GSAP Inertia.
4. **Header Modals:**
   - **Work Button:** Slides down a drawer displaying the latest 3 projects + "All our work" CTA.
   - **WhatsApp Button:** Drops down a modal with live-generated mobile QR code (via kjua) + desktop WhatsApp link.
5. **Smooth Scrolling (Lenis):**
   - Integrated with GSAP ScrollTrigger for parallax and sticky elements.
6. **Animated SVG Transitions:**
   - Randomized drawSVG scribble paths on page transitions.

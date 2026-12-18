<div align="center">

<img src="https://raw.githubusercontent.com/adllmrrc/adllmrrc/main/assets/djfloyd.svg" width="100%" alt="DJ Floyd — DJ, sound & lighting services for events"/>

# DJ Floyd

**Professional event website for DJ Floyd — DJ, sound & lighting services for weddings, birthdays, corporate events, and public balls across Haute-Marne and beyond.**

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-djfloyd.vercel.app-f472b6?style=for-the-badge&logo=vercel)](https://djfloyd.vercel.app/)
[![HTML5](https://img.shields.io/badge/HTML5-Semantic-E34F26?style=for-the-badge&logo=html5&logoColor=white)]()
[![CSS3](https://img.shields.io/badge/CSS3-Modern_Features-1572B6?style=for-the-badge&logo=css3&logoColor=white)]()
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)]()
[![License](https://img.shields.io/badge/License-MIT-f472b6?style=for-the-badge)](LICENSE)

</div>

---

## 🎯 Overview

DJ Floyd is a **multi-page event services website** designed to convert visitors into booked events. The site balances visual energy (hero video/imagery, team photos, equipment shots) with clear information architecture — services, social proof, quote request, FAQ, and legal compliance.

### Target Audience
- **Couples** planning weddings
- **Individuals** organizing birthdays/private parties
- **Companies** booking corporate events
- **Municipalities/Associations** organizing public balls

### Design Approach
- **Energetic but Professional** — Dark theme with pink accent (#f472b6), not "club flyer" aesthetic
- **Trust-Building** — Real team photos, equipment shots, Google Reviews integration
- **Conversion-Focused** — Quote form on every page, sticky contact bar, clear CTAs
- **Mobile-First** — 60%+ traffic expected from mobile social links

---

## ✨ Features

### 🏠 Homepage (`index.html`)
- **Hero Section** — Full-screen background image, animated headline, primary CTA
- **Team Showcase** — Photo + equipment gallery with hover interactions
- **Services Overview** — Animation, sound, lighting, smoke machines, AV capture
- **Process** — Preparation → Setup → Event → Wrap-up (4-step timeline)
- **Social Proof** — Google Reviews (API + fallback testimonials)
- **Contact Bar** — Sticky bottom bar with phone, email, social links

### 📸 Media Page (`media.html`)
- **Photo/Video Gallery** — Lightbox-ready grid
- **Event Highlights** — Curated selections by event type
- **Equipment Close-ups** — Technical credibility

### 👥 About Page (`nous.html` / `#nous` section)
- **Team Philosophy** — Human presence from first contact to last track
- **Equipment Inventory** — Owned gear (sound, lighting, projection, effects)
- **Event Types** — Weddings, birthdays, public balls, corporate, private parties

### 📞 Contact & Quote (`#contacts`, `#devis`)
- **Multi-Channel** — Instagram, Snapchat, Facebook, TikTok, Email, Phone
- **Quote Form** — Client-side validation, structured fields (event type, guests, date, venue, needs)
- **Service Zone** — Interactive map image (Haute-Marne + surroundings)
- **Response Commitment** — "Quick response" promise

### ⭐ Reviews (`#avis`)
- **Google Reviews API** — Live fetch with loading state
- **Fallback Testimonials** — Curated quotes if API fails
- **Write Review CTA** — Direct link to Google Maps review

### ❓ FAQ (`#faq`)
- **Accordion Pattern** — 8 common questions (playlist, equipment, animation, contract, meeting, setup, timing)
- **Smooth Animation** — CSS `max-height` transition

### 📄 Legal (`cgu.html`, `#cgu`)
- **Terms of Service** — Access, content usage, quote/contract distinction
- **Summary on Homepage** — Expandable preview
- **Full Page** — Complete legal text

---

## 🖥️ Screenshots

<div align="center">

| Homepage Hero | Team & Equipment | Quote Form |
|:---:|:---:|:---:|
| ![Hero](assets/screenshots/djfloyd-desktop-light-home.webp) | ![Team](assets/screenshots/djfloyd-desktop-light-music.webp) | ![Quote](assets/screenshots/djfloyd-desktop-light-events.webp) |

| Reviews (Google API) | FAQ Accordion | Mobile Nav |
|:---:|:---:|:---:|
| ![Reviews](assets/screenshots/djfloyd-home-desktop.png) | ![FAQ](assets/screenshots/djfloyd-about-desktop.png) | ![Mobile](assets/screenshots/djfloyd-mobile-light-home.webp) |

| Media Gallery | Contact Bar | Legal Page |
|:---:|:---:|:---:|
| ![Media](assets/screenshots/djfloyd-events-desktop.png) | ![Contact](assets/screenshots/djfloyd-desktop-light-contact.webp) | ![Legal](assets/screenshots/djfloyd-music-desktop.png) |

*Real application screenshots captured from [djfloyd.vercel.app](https://djfloyd.vercel.app/)*

</div>

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Structure** | Semantic HTML5 (multi-page: `index.html`, `media.html`, `cgu.html`) |
| **Styling** | External CSS (`css/styles.css`, 733 lines) + CSS Variables |
| **Typography** | Google Fonts: Syne (display), DM Sans (body), Caveat (accents) |
| **Interactions** | Vanilla ES6+ JavaScript (`js/config.js`, `js/script.js`) |
| **Responsive** | Mobile-first, CSS Grid/Flexbox, fluid typography |
| **Icons** | Inline SVG (social) + custom SVG icons |
| **Reviews** | Google Places API (with fallback) |
| **Forms** | Native HTML5 validation + JS enhancement |
| **Deployment** | Vercel (`vercel.json` for SPA-like routing) |
| **Performance** | No frameworks, critical CSS, optimized images |

---

## 📁 Project Structure

```
Djfloyd/
├── index.html              # Homepage (334 lines)
├── media.html              # Media gallery
├── cgu.html                # Full terms of service
├── legal.html              # Legacy legal page (redirect?)
├── vercel.json             # Vercel config (rewrites, headers)
├── .gitignore
├── css/
│   └── styles.css          # Complete styling (733 lines)
├── js/
│   ├── config.js           # API keys, endpoints, constants
│   └── script.js           # All interactions (138 lines)
│       # - Mobile menu toggle
│       # - Quote form validation & submission
│       # - Google Reviews fetch + fallback
│       # - FAQ accordion
│       # - Scroll animations (IntersectionObserver)
│       # - Smooth scroll polyfill
│       # - Sticky contact bar
├── assets/
│   ├── images/
│   │   ├── hero-bg.jpg     # Homepage background
│   │   ├── team-photo.png  # Team showcase
│   │   ├── equipment.jpg   # Gear close-up
│   │   ├── map.jpg         # Service zone map
│   │   ├── insta-icon.svg  # Instagram
│   │   ├── snap-icon.png   # Snapchat
│   │   ├── fb-icon.png     # Facebook
│   │   └── tiktok-icon.png # TikTok
│   └── screenshots/        # App screenshots for documentation
└── Assets/                 # Legacy folder (logo, gallery)
    ├── LOGO.png
    ├── IMG1.png
    └── ...
```

---

## 🎨 Design System

### Colors

```css
:root {
  /* Brand */
  --pink: #f472b6;           /* Primary accent (pink-400) */
  --pink-dark: #db2777;      /* Hover/active (pink-600) */
  --pink-light: #fce7f3;     /* Subtle backgrounds (pink-100) */
  
  /* Dark Theme (default) */
  --bg-primary: #0a0a0a;     /* Near black */
  --bg-secondary: #171717;   /* neutral-900 */
  --bg-tertiary: #262626;    /* neutral-800 */
  --bg-card: #1f1f1f;        /* Card backgrounds */
  
  /* Text */
  --text-primary: #fafafa;   /* neutral-50 */
  --text-secondary: #a3a3a3; /* neutral-400 */
  --text-muted: #737373;     /* neutral-500 */
  
  /* Borders */
  --border: #333333;         /* neutral-800 */
  --border-light: #404040;   /* neutral-700 */
  
  /* Status */
  --success: #22c55e;        /* green-500 */
  --error: #ef4444;          /* red-500 */
  --warning: #f59e0b;        /* amber-500 */
}
```

### Typography

```css
:root {
  --font-display: 'Syne', sans-serif;       /* Headlines, numbers */
  --font-body: 'DM Sans', sans-serif;        /* Body, UI, forms */
  --font-accent: 'Caveat', cursive;          /* Handwritten accents */
  
  /* Fluid Scale */
  --fs-hero: clamp(2.5rem, 6vw, 4.5rem);
  --fs-h1: clamp(2rem, 4vw, 3rem);
  --fs-h2: clamp(1.5rem, 3vw, 2.25rem);
  --fs-body: clamp(1rem, 1.5vw, 1.125rem);
  --fs-sm: clamp(0.875rem, 1.2vw, 1rem);
}
```

### Spacing & Layout

```css
:root {
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 2rem;
  --space-lg: 3rem;
  --space-xl: 5rem;
  
  --container-max: 1200px;
  --container-padding: 1.5rem;
  
  --radius-sm: 0.5rem;
  --radius-md: 1rem;
  --radius-lg: 1.5rem;
  
  --transition-fast: 150ms ease;
  --transition-base: 300ms cubic-bezier(0.4, 0, 0.2, 1);
  --transition-slow: 500ms cubic-bezier(0.4, 0, 0.2, 1);
}
```

---

## 🚀 Quick Start

### Local Development

```bash
# Clone
git clone https://github.com/adllmrrc/Djfloyd.git
cd Djfloyd

# Serve locally
npx serve .
# or
python -m http.server 8080
# Open http://localhost:3000
```

### Google Reviews API Setup

1. Get API key from [Google Cloud Console](https://console.cloud.google.com/)
2. Enable **Places API** and **Places API (New)**
3. Add to `js/config.js`:

```js
// js/config.js
export const GOOGLE_API_KEY = 'YOUR_API_KEY';
export const GOOGLE_PLACE_ID = 'ChIJ...'; // DJ Floyd's Place ID
```

4. Restrict API key: HTTP referrers → `https://djfloyd.vercel.app/*`

### Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
# vercel.json handles rewrites automatically
```

### Vercel Configuration (`vercel.json`)

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/$1.html" },
    { "source": "/cgu", "destination": "/cgu.html" },
    { "source": "/mentions-legales", "destination": "/legal.html" }
  ],
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
      ]
    }
  ]
}
```

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout | Navigation |
|------------|--------|------------|
| **Desktop (≥1024px)** | Multi-column grids | Horizontal nav, sticky contact bar |
| **Tablet (768–1023px)** | 2-col grids | Hamburger menu, stacked sections |
| **Mobile (<768px)** | Single column | Full-screen mobile menu, bottom CTA bar |

### Mobile Menu
- **Hamburger Button** — Fixed top-right, ARIA-expanded
- **Slide Panel** — Full-height, backdrop blur, staggered link animation
- **Touch Targets** — 48px minimum, comfortable spacing
- **Body Lock** — `overflow: hidden` when open

---

## ♿ Accessibility

| Feature | Implementation |
|---------|----------------|
| **Semantic HTML** | Proper heading hierarchy, landmarks, form labels |
| **Color Contrast** | Pink on dark (4.8:1), white on dark (15.3:1) |
| **Focus Management** | Visible outlines, logical tab order, skip link |
| **Form Validation** | Native HTML5 + JS messages, `aria-describedby` |
| **Live Regions** | Review loading status announced to screen readers |
| **Reduced Motion** | `@media (prefers-reduced-motion)` disables animations |
| **Language** | `lang="fr"` on `<html>` |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**Built with intention by [Chahine Dahabi](https://github.com/adllmrrc)**

[🌐 Live Site](https://djfloyd.vercel.app/) · [📦 Repository](https://github.com/adllmrrc/Djfloyd) · [🐛 Issues](https://github.com/adllmrrc/Djfloyd/issues) · [📬 Contact](mailto:Chahine.daha@gmail.com)

</div>
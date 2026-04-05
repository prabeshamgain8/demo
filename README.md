# 🏔️ TRAILS — The Silent Ascent

> A premium, highly interactive travel platform for the Himalayan region of Nepal.

Built with **Next.js 16**, **GSAP ScrollTrigger**, **Tailwind CSS**, and **Leaflet** — designed to feel like a native expedition companion, not a generic travel site.

---

## ✨ Features

### 🏠 Landing Page
- **Hero Section** — 3D mountain zoom with typographic portal mask
- **The Ascendants** — Horizontal CSS snap scrolling showcase of iconic peaks
- **Cultural Hub** — Parallax-enabled section with GSAP text reveals
- **Ascension Services** — Responsive grid linking to all platform dashboards

### 🏨 Stays Dashboard (`/stays`)
- Browse curated luxury lodges, eco-resorts, and heritage teahouses
- **Sort** by Highest Rated, Lowest Price, or Premium First
- **Search** by location or lodge name
- GSAP staggered entrance animations on filter changes

### ⛰️ Attractions Dashboard (`/attractions`)
- Expedition ledger featuring Himalayan treks with full metadata:
  - Max Elevation, Difficulty Grade (visual gauge), Base Cost, Ratings
  - District & Municipality location data
- **Sort** by Peak Altitude, Difficulty, or Logistics Cost
- **Search** by region, district, or trek name
- Asymmetric horizontal card layout (distinct from Stays)

### 🧗 Guides Dashboard (`/guides`)
- Hand-vetted Sherpa guide profiles with portraits
- Experience badges: Elite, Veteran, Seasoned, Rising (color-coded)
- Location service tags, daily rates, expedition counts, years active
- **Sort** by Rating, Experience Level, Price (Low/High)
- **Search** by guide name or service location

### 🗺️ Interactive Map (`/map-booking`)
- Full-viewport GPS navigation dashboard powered by **Leaflet**
- **3 Map Layers**: CartoDB Dark Matter, OpenTopoMap, Esri Satellite
- **GPS Locate Me** — HTML5 Geolocation with custom pulsing gold marker
- **Destination Search** — Custom Nominatim geocoder (filtered to Nepal)
- **Shortest Route** — OSRM routing engine draws gold vector paths
- All Leaflet controls force-styled to match the dark Himalayan theme

### 📱 Mobile Navigation
- Frosted-glass full-screen overlay menu
- Large touch targets optimized for older Android devices (Redmi 9C tested)
- Dedicated close (X) button inside overlay
- Auto-closes on route change

---

## 🎨 Design System

| Token | Value | Usage |
|---|---|---|
| `--color-brand-deep` | `#121415` | Primary background |
| `--color-brand-gold` | `#D4AF37` | Accent, CTAs, highlights |
| `--color-brand-red` | `#A63A3A` | Difficulty indicators |
| `--color-brand-cream` | `#F8F9FA` | Light text |
| `--color-brand-moss` | `#23382B` | Subtle green accents |
| `--font-serif` | Playfair Display | Headlines, card titles |
| `--font-sans` | Inter | Body text, UI elements |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Animations | GSAP + ScrollTrigger |
| Maps | Leaflet + React-Leaflet |
| Routing Engine | OSRM (Open Source Routing Machine) |
| Geocoding | Nominatim (OpenStreetMap) |
| Icons | Lucide React |
| State | React hooks (`useMemo`, `useState`) |

---

## 📂 Project Structure

```
src/
├── app/
│   ├── (dashboards)/
│   │   ├── attractions/page.tsx    # Treks & Sacred Sites
│   │   ├── flights/page.tsx        # Himalayan Flights (placeholder)
│   │   ├── guides/page.tsx         # Sherpa Guide Profiles
│   │   ├── map-booking/page.tsx    # Interactive GPS Map
│   │   └── stays/page.tsx          # Hotels & Lodges
│   ├── globals.css                 # Design system tokens
│   ├── layout.tsx                  # Root layout with Navbar
│   └── page.tsx                    # Landing page
├── components/
│   ├── dashboards/
│   │   └── map/
│   │       └── MapComponent.tsx    # Leaflet map engine
│   ├── home/
│   │   ├── CulturalHub.tsx         # Parallax cultural section
│   │   ├── HeroSection.tsx         # 3D hero with portal mask
│   │   ├── ServicesGrid.tsx        # Service cards grid
│   │   └── TopDestinations.tsx     # Horizontal scroll peaks
│   └── layout/
│       └── Navbar.tsx              # Global navigation + mobile menu
```

---

## 🚀 Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

Open [http://localhost:3000](http://localhost:3000) to explore the platform.

---

## 📋 Upcoming Features

- [ ] **Flights Dashboard** — Booking interface for Lukla, Pokhara strips
- [ ] **Badge Collection** — Gamified difficulty badges for completed treks
- [ ] **Offline Maps** — Service worker caching via `next-pwa`
- [ ] **User Authentication** — Sign in / profile system
- [ ] **Mapbox Integration** — Premium 3D terrain visualization
- [ ] **Ambient Audio** — Subtle wind/prayer bell soundscapes

---

## 📄 License

This project is private and proprietary.

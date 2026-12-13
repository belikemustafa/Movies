# CineSpotle

**CineSpotle** is a daily cinema guessing game where you identify a mystery **Movie, TV Series, or Anime** in up to **10 tries** using live attribute comparison cards.

🔗 **Live App / Play:** [https://movies-5dw.pages.dev](https://movies-5dw.pages.dev)

---

## Features

- **10-Guess Attribute Deduction:** Search any movie, TV series, or anime via live autocomplete. Each guess displays a comparison card with **Year**, **Box Office**, **Primary Studio**, **Rated**, side-by-side **IMDb** & **Letterboxd** scores, **Genres**, **Director**, **Producer**, **Lead Actor**, and **Supporting Cast**.
- **Color & Directional Clues:**
  - **Neon Emerald** indicates an exact match.
  - **Neon Amber** indicates a close value (within 3 years, 0.5 IMDb, 0.3 Letterboxd, or 30% box office) or a **cross-role cast match** (your guessed Lead appears in the target's Supporting Cast, or vice versa).
  - `↑` / `↓` arrows indicate whether the mystery title is higher or lower.
- **Format & Industry Filters:** Filter mysteries and search by format (`All Formats`, `Movies`, `TV Series`, `Anime`) and industry/region (`All Industries`, `Hollywood`, `Bollywood`, `Kannada`, `Tamil`, `Telugu`, `Pan India`, `Rest of the World`).
- **Unlockable Hints (After 5 Tries):** Choose up to **3 of 5** clue categories—Tagline or Famous Words, Lead Actor's Other Works, Director's Other Works, 3–5 Word Essence, and Production Company & Distributor.
- **Game Modes & Hub Drawer:**
  - **Daily Mystery** & **New Mystery** (random practice rounds)
  - **Rewatch Archive** (play daily mysteries from the past 50 days)
  - **Create Challenge** (generate shareable `#challenge=...` friend duel links with an optional custom note)
  - **CineSpotle Stories**, **Leaderboard & Stats** (persisted via `localStorage`), **Feedback**, and **Spoiler-Free Score Sharing**
- **Configurable Data Engine:** Switch between **Both (TMDB + Google AI)**, **TMDB Only**, or **Google AI Only** in Settings, with support for a custom TMDB v3 API key.
- **Themes & Customization:** 7 color themes (`Neon High`, `Midnight Slate`, `Pure Obsidian`, `Abyssal Carbon`, `Shadow Eclipse`, `Velvet Cinema`, `Matinee Ivory`), 6 accent colors (`Royal Gold`, `Cobalt`, `Emerald`, `Teal`, `Copper`, `Silver`), 4 font pairings, and toggles for Neon High Glow, Ambient Spotlight Glow, and Interactive Cursor Aura & Stardust.

---

## Mobile & Phone Compatibility

- **Responsive Phone Layouts:** Designed for mobile screens (`360px–430px` and up), adapting the attribute grid from a compact 2-column layout on phones (`<640px`) to a 3-column layout on wider screens.
- **Safe-Area & Touch Ergonomics:** Uses `viewport-fit=cover` with `env(safe-area-inset-*)` spacing for notched devices, `touch-action: manipulation`, tap-highlight suppression, smooth touch scrolling inside modals/dropdowns, and hides the desktop cursor aura on touch devices (`pointer: coarse`).
- **Virtual-Keyboard Viewport Stability:**
  - `interactive-widget=overlays-content` prevents the mobile browser viewport from resizing when the on-screen keyboard opens.
  - A width-locked `--stable-vh` CSS variable locks layout height against vertical keyboard shrinkage (updating only on initial load, width changes, or orientation changes).
  - Enforces `16px` input font-size on mobile/touch viewports to prevent iOS Safari focus-zoom.
  - Focus/blur scroll restoration prevents page jumping when the virtual keyboard opens or closes.

---

## Tech Stack

- **Frontend:** Single-file static HTML5, CSS3, and Vanilla JavaScript (`index.html`)
- **Styling & Typography:** Tailwind CSS (CDN), custom CSS variables, Google Fonts (`Plus Jakarta Sans`, `Outfit`, `Inter`, `Cormorant Garamond`, `Playfair Display`, `Cinzel`), and HTML5 Canvas ambient starfield/sparkle effects
- **Data Sources:** TMDB API v3 & Gemini grounded web search (`gemini-3-flash-preview`)
- **Hosting:** Cloudflare Pages ([https://movies-5dw.pages.dev](https://movies-5dw.pages.dev))

---

## Run Locally

No build step or package installation is required:

1. Clone the repository:
   ```bash
   git clone https://github.com/belikemustafa/Movies.git
   cd Movies
   ```
2. Open `index.html` directly in your browser, or serve it with a lightweight local HTTP server:
   ```bash
   python -m http.server 8080
   ```
   Then visit `http://localhost:8080`.
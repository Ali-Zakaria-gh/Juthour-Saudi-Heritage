# Juthour (جذور) — Interactive Saudi Heritage Web Prototype

**Live Demo:** [https://ali-zakaria-gh.github.io/Juthour-Saudi-Heritage/](https://ali-zakaria-gh.github.io/Juthour-Saudi-Heritage/)

**Juthour (جذور)** is an Arabic RTL interactive frontend web prototype designed to showcase the historical landmarks and cultural heritage of Saudi Arabia through an interactive map, guided heritage cards, accessibility tools, and a simulated Augmented Reality (AR) landmark scanner.

> **Note:** This repository contains a **static frontend hackathon prototype** built with HTML5, CSS3, and Vanilla JavaScript (no backend or external API keys required). Features such as the AR landmark scan and chatbot assistant run locally as interactive client-side simulations.

---

## Screenshots

### Home Page
![Juthour Home Page](docs/screenshots/home.png)

### Interactive Saudi Heritage Map
![Interactive Saudi Heritage Map](docs/screenshots/map.png)

### Heritage Community
![Juthour Community Page](docs/screenshots/community.png)

---

## Features

- **Interactive Saudi Heritage Map (`map.html`):** Built with **Leaflet.js** featuring clickable markers and preview modals for major historical landmarks including **Al-Ahsa**, **AlUla**, **Diriyah**, **Historic Jeddah (Al-Balad)**, **Al-Masmak Palace**, **Rijal Almaa**, **Qaryat Al-Faw**, and **Jubbah**.
- **Landmark Details & Educational Hub (`details.html`, `learn.html`):** Rich Arabic storytelling and historical context for each region.
- **Simulated AR Camera Experience (`AR.html`):** Uses browser camera access (`getUserMedia`) with a scanning overlay and Arabic audio narration powered by the **Web Speech API** (`SpeechSynthesis`).
- **Accessibility Toolbar:** Built-in floating accessibility menu across pages supporting **Text-to-Speech (Page Reader)**, **High Contrast Mode**, and **Font Size Scaling**.
- **Interactive Assistant Widget:** Client-side Q&A helper for exploring landmarks and navigating the platform.
- **Community Section (`community.html`):** Concept showcase for connecting heritage enthusiasts, certified tour guides, and historians.

---

## Tech Stack

- **Markup & Styling:** HTML5 (Arabic RTL), CSS3, Tajawal (Google Fonts), Font Awesome, Bootstrap Icons
- **Interactivity:** Vanilla JavaScript (ES6+)
- **Mapping:** Leaflet.js (`1.9.4`)
- **Browser APIs:** Web Speech API (`speechSynthesis`), MediaDevices API (`getUserMedia`)

---

## How to Run Locally

Because this is a pure static frontend project, no build step or backend server is required:

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd Juthour
   ```
2. **Open in browser:**
   - Open `index.html` directly in your browser, **or**
   - Run a quick local server (recommended for camera/AR permissions):
     ```bash
     python -m http.server 8000
     ```
     Then open `http://localhost:8000`.

---

## Live Demo via GitHub Pages

Since Juthour is 100% static HTML/CSS/JS, you can publish a free live preview directly on **GitHub Pages**:
1. Go to your repository **Settings** → **Pages**.
2. Under **Build and deployment**, select **Deploy from a branch** → `main` / `/ (root)`.
3. Save — GitHub will automatically publish a live URL for the site.

---

## Project Structure

```text
Juthour/
├── index.html          # Home page (hero, features, historical regions)
├── map.html            # Interactive Leaflet.js map & landmark preview modal
├── details.html        # Detailed landmark view
├── learn.html          # Educational heritage content
├── community.html      # Community & tour guide concept page
├── AR.html             # Simulated AR camera & Arabic audio guide
├── style.css           # Unified RTL styling & accessibility themes
├── script.js           # Map markers, chatbot simulation & accessibility controls
└── images/             # Landmark imagery, wooden map & brand logos
```

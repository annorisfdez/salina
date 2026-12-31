<div align="center">
  <img src="./salina/logo.svg" alt="SALINA — Agave & Margarita Atelier Logo" width="130" />

  <h1>SALINA — Agave &amp; Margarita Atelier</h1>

  <p>
    <strong>A motion-driven hospitality showcase featuring scroll-scrubbed agave video, GSAP SplitText choreography, a pinned CSS mask aperture, a live procedural SVG Margarita Craft Builder, and a glassmorphic table reservation drawer—built with React 19, Vite 6, and Tailwind CSS 4.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/salina/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Fsalina-C9F25C?style=for-the-badge&labelColor=070C09" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/salina">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Fsalina-E4B85C?style=for-the-badge&labelColor=070C09" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-19-070C09?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
    <img src="https://img.shields.io/badge/Vite-6-070C09?style=for-the-badge&logo=vite&logoColor=C9F25C" alt="Vite 6" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-4-070C09?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS 4" />
    <img src="https://img.shields.io/badge/GSAP-3.13%20SplitText-C9F25C?style=for-the-badge&logo=greensock&logoColor=070C09" alt="GSAP 3.13" />
    <img src="https://img.shields.io/badge/Performance-60%20FPS-E85D2A?style=for-the-badge&labelColor=070C09" alt="60 FPS" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/salina/">
    <img src="./salina/salina-preview.gif" alt="SALINA scroll-scrubbed choreography and Margarita Craft Builder preview" width="100%" />
  </a>
  <br />
  <sub><em>Live preview recorded at 60 FPS — <a href="https://annorisfdez.github.io/salina/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**SALINA** is an interactive hospitality experience for an agave and margarita atelier engineered with **React 19**, **Vite 6**, **Tailwind CSS 4**, and **GSAP 3.13**. As visitors scroll, hero display typography splits per character, an HTML5 agave video scrubs frame-by-frame to scroll position, and a pinned CSS `mask-image` expands into the signature pour. Guests can then compose a custom margarita with a live **Sensory Profile Matrix** and procedural SVG cocktail glass before booking a table inside a glassmorphic reservation drawer.

---

## What Problem It Solves

Hospitality and cocktail bar websites typically rely on static PDF menus and generic booking embeds that convey none of the craft, atmosphere, or flavor story behind the bar. **SALINA** solves this by pairing **editorial motion choreography** with an **interactive drink builder**, letting guests feel the craftsmanship and customize their pour before they even arrive.

---

## Who It's For

- **Cocktail bars, mezcalerías, restaurants, and hospitality brands** looking to replace static menus with an engaging digital experience.
- **Creative directors and designers** exploring high-contrast dark palettes (**Agave Obsidian** `#070C09`, **Agave Lime** `#C9F25C`, **Fuego Chili** `#E85D2A`, **Reposado Gold** `#E4B85C`).
- **Frontend engineers** studying **GSAP `ScrollTrigger` video scrubbing**, **pinned CSS mask reveals**, and **procedural SVG state transitions** in **React 19**.

---

## Key Features

- **GSAP `SplitText` + Video Scrubbing:** Splits display headlines into GPU-composited character spans and binds `video.currentTime` cleanly to `ScrollTrigger` with `scrub: true` after `loadedmetadata`.
- **Interactive Margarita Craft Builder:** Lets visitors pick base agave spirit, citrus profile, heat infusion, and rim finish—updating a 5-axis **Sensory Profile Matrix** (Smokiness, Citrus, Heat, Sweetness, Salinity) and a live procedural SVG glass.
- **Dynamic Rim Particle Renderer:** Switches cleanly between *Sea Salt*, *Tajín Chili-Lime*, *Black Lava Salt*, and *Clean Rim* along the SVG glass lip.
- **Pinned CSS Mask Aperture (`THE MARGARITA`):** Expands a CSS `mask-image` silhouette to full bleed while surrounding typography drifts outward along opposing parallax vectors—no WebGL required.
- **Glassmorphic Table Reservation Drawer:** Carries custom margarita selections straight into the booking confirmation summary.
- **Agave Obsidian Design System:** Built on native Tailwind CSS 4 `@theme` tokens (`#070C09`, `#C9F25C`, `#E85D2A`, `#E4B85C`, `#F6F2E9`) paired with `Bebas Neue` display typography.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **UI Library** | React 19 (`useGSAP()` scoped lifecycle) |
| **Build Tool** | Vite 6 (`769ms` production build) |
| **Styling** | Tailwind CSS 4 (`@theme` Agave Obsidian tokens) |
| **Motion & Scroll** | GSAP 3.13 (`ScrollTrigger`, `SplitText`, `matchMedia()`) |
| **Interactive Graphics** | Procedural SVG glass, liquid gradients & crystalline rim particles |
| **Hosting** | GitHub Pages (static deployment via `gh-pages`) |

---

## Live Demo

Explore the live interactive experience here: **[https://annorisfdez.github.io/salina/](https://annorisfdez.github.io/salina/)**

**What to try:**
1. Scroll slowly past the **hero section** to scrub the agave video frame-by-frame alongside the `SplitText` headline entrance.
2. Scroll through the pinned **`THE MARGARITA` mask aperture** and inspect the opposing parallax typography layers.
3. Open the **Margarita Craft Builder**, toggle spirits and rim finishes (*Tajín*, *Sea Salt*, *Black Lava Salt*), and carry your custom pour into the **table reservation drawer**.

---

## How to Install & Run Locally

### Option 1 — Run the deployed static preview locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/salina.git
cd salina
npx serve .
```

### Option 2 — Run the React 19 + Vite 6 development environment (when working with full source)

```bash
npm install
npm run dev
```

For production builds, run `npm run build` followed by `npm run preview`. See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the timeline math, SVG craft builder state model, and Tailwind CSS 4 token mapping.

---

## Key Screenshots

### Signature Margaritas

| Salina Classic (`drink1.png`) | Oaxaca Smoke (`drink2.png`) |
| :---: | :---: |
| <img src="./salina/drink1.png" alt="Salina Classic Margarita" width="380" /> | <img src="./salina/drink2.png" alt="Oaxaca Smoke Margarita" width="380" /> |
| <sub>Highland Blanco Agave · Fresh Key Lime · Maldon Sea Salt</sub> | <sub>Artisanal Espadín Mezcal · Charred Grapefruit · Smoked Sea Salt</sub> |

| Hibiscus Fuego (`drink3.png`) | Golden Piña (`drink4.png`) |
| :---: | :---: |
| <img src="./salina/drink3.png" alt="Hibiscus Fuego Margarita" width="380" /> | <img src="./salina/drink4.png" alt="Golden Piña Margarita" width="380" /> |
| <sub>Reposado Tequila · Jamaica Reduction · Habanero · Tajín Rim</sub> | <sub>Añejo Agave · Roasted Pineapple · Yuzu Zest · Reposado Gold</sub> |

### Editorial Mask Reveal & Jalisco Terroir

| Art Mask Reveal (`under-img.jpg`) | Blue Agave Fields (`abt5.png`) |
| :---: | :---: |
| <img src="./salina/under-img.jpg" alt="SALINA Art Mask Reveal" width="380" /> | <img src="./salina/abt5.png" alt="Blue Agave Fields" width="380" /> |

---

## What I Learned Building It

- **Frame-accurate video scrubbing:** Waiting for `loadedmetadata` and using keyframe-dense video encoding so forward and backward `ScrollTrigger` scrubbing stays instant across desktop and mobile.
- **React 19 animation cleanup:** Scoping every timeline inside `useGSAP()` with `gsap.matchMedia()` so strict-mode double-mounts never leave orphaned pin spacers or triggers.
- **Compositor-only mask reveals:** Animating only `mask-size`, `transform`, and `opacity` during the pinned aperture window to maintain smooth 60 FPS scrolling without WebGL overhead.
- **Procedural UI storytelling:** Combining real-time SVG layer transitions with a sensory matrix so interactivity directly reinforces the brand narrative.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages with full architecture notes in [`ARCHITECTURE.md`](./ARCHITECTURE.md) and visual assets in `./salina/`.

**Planned improvements:**
- **Shareable custom drink cards** exporting a guest's margarita recipe and sensory profile.
- **Tasting flight pairings mode** linking signature margaritas with small-plate food suggestions.
- **Bilingual EN / ES switcher** for the full menu, builder, and reservation drawer.
- **Enhanced `prefers-reduced-motion` support** replacing scrubbed video with a crisp high-res editorial frame.

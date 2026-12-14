# S2 STEAM — 30-Minute Pre-Holiday Sprint Package

**S.K.H. Bishop Baker Secondary School**  
iPad-friendly, GitHub Pages-ready static package for the S2 STEAM architectural scale modelling sprint (**3 groups × School Entrance at `1:50`**, **1 group × Classroom at `1:25`**).

Built on and upgraded from [`https://cheungph.github.io/3Dscanmeasurer/`](https://cheungph.github.io/3Dscanmeasurer/).

---

## 📦 Package Contents (Deployable to GitHub Pages)

| File / Folder | Purpose | Size |
|---|---|---|
| `index.html` | **iPad-Friendly 3D GLB Viewer & Tap-to-Measure App** — One-tap camera presets (**Front / Side / Bird's-Eye / Reset**), two-point 3D ruler, live **`1:50 Entrance` ↔ `1:25 Classroom`** foam-board converter, 5-reading Measurement Log, collapsible **Reference Photo Gallery**, and teacher **Scale Calibration** (`localStorage`). | ~24 KB |
| `lesson_slides.html` | **Teacher Projection Deck (6 Slides)** — Keyboard (`←`/`→`/`Space`) & iPad swipe navigation, real entrance photos, and built-in clickable **Stage Timer** (`5m / 7m / 12m / 5m / 6m / 2m`). | ~17 KB |
| `worksheet_s2_steam.html` | **Printable 1-Page A4 Group Worksheet** — Print-styled (`@media print`) with Dual-Scale Anchor (`1 m = 2 cm` / `1 m = 4 cm`), Math Lock-In Table, 5 mm/2 cm Footprint & Dream Upgrade Sketch Grid, Holiday Save-State 3-Photo Checklist, and January 3D-Print Wishlist (mm). | ~13 KB |
| `assets/model_web.glb` | **Web-Optimized Calibrated 3D Entrance Scan** — Pre-leveled, origin-centered, yaw-aligned (`+Z` front), outer closure shell trimmed, `1 unit = 1.00 m`, vertex-colored `UNSIGNED_BYTE` (`494k` tris). | ~9.43 MB |
| `assets/photos/` | **7 Optimized Reference Photos** (`1400px` max width, compressed JPEG) highlighting the canopy sign, 7 steps, pillars, *Dat Deus Incrementum* mural, green balconies, Chinese facade sign, and blue stair tower. | ~0.91 MB |

**Total GitHub Pages deployable payload:** **~10.4 MB** (fast loading on older iPads & well under GitHub's 100 MB file limit).

> **Note on Original Source Files:** Your original `hi-res entrance (1).glb` (154.53 MB), raw RealityScan photos/videos (`Videos and Photos for making the 3D model by Reality Scan/`, 186.92 MB), Word/PDF documents, and backups in `_backup/` remain untouched locally and are excluded from git pushes via `.gitignore`.

---

## 🚀 Deploy to GitHub Pages (Step-by-Step)

### Option A — Update Your Existing `3Dscanmeasurer` Repo (Recommended)
1. Copy `index.html`, `lesson_slides.html`, `worksheet_s2_steam.html`, `README.md`, `.gitignore`, and the `assets/` folder into your local `3Dscanmeasurer` git repository (or initialize git directly in this folder).
2. Commit and push:
   ```bash
   git add index.html lesson_slides.html worksheet_s2_steam.html README.md .gitignore assets/
   git commit -m "Upgrade S2 STEAM 3D measurer, slides, worksheet & web GLB"
   git push origin main
   ```
3. Open on student iPads in Safari:
   - **3D Measurer:** `https://cheungph.github.io/3Dscanmeasurer/`
   - **Teacher Slides:** `https://cheungph.github.io/3Dscanmeasurer/lesson_slides.html`
   - **Printable Worksheet:** `https://cheungph.github.io/3Dscanmeasurer/worksheet_s2_steam.html`

### Option B — Publish as a Brand-New GitHub Pages Repo
1. Create a new public GitHub repository (e.g., `s2-steam-sprint`).
2. In this workspace folder, run:
   ```bash
   git init
   git add index.html lesson_slides.html worksheet_s2_steam.html README.md .gitignore assets/
   git commit -m "Initial S2 STEAM 30-min sprint package"
   git branch -M main
   git remote add origin https://github.com/<your-username>/s2-steam-sprint.git
   git push -u origin main
   ```
3. In GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/ (root)`) → Save**.

---

## 🏫 30-Minute Lesson Quick Flow

1. **0–5 min — Scale Mystery Hook (`Slide 1`):** 3D-printed desk (`2.4 cm` vs `60 cm` → `1:25`) & canopy sign (`1:50`) + **Hybrid Maker Rule** (Foam board = structure, 3D printer = details).
2. **5–12 min — Math Lock-In & Creative Spark (`Slide 2` + `index.html`):** Measure 5 dimensions on the iPad GLB ruler, copy into the worksheet, and sketch 1 **Dream Upgrade**.
3. **12–24 min — Rapid Pin-Stacking (`Slides 3–4`):** Map pins only, **zero glue**, 5 mm foam thickness check, and physical sanity-check next to 3D-printed props.
4. **24–30 min — Holiday Save-State & January Wishlist (`Slides 5–6`):** Snap 3 required iPad photos (bird's-eye, eye-level + benchmark, math table) and fill in the January Tinkercad millimeter wishlist.

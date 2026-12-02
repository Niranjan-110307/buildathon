# SUB-X — Interactive 3D Vehicle Explorer & FORGE / TUTOR AI Platform

A full-stack, local-first 3D vehicle inspection, CAD blueprint generation, and engineering training platform built for multi-domain defense and government assets (**Submarines**, **Surface Ships / Tankers**, **Fighter Aircraft**, and **Armoured Tanks**).

---

## Key Features

### 1. Interactive 3D Viewport & Cutaway Engine
- **20-Subsystem Procedural Cutaway Submarine**: Opens with an interactive submarine spanning Stern (`-13.2m`) to Bow (`+13.2m`), complete with structural ring frames, watertight bulkheads, piping, an animated 5-bladed skewed propeller, and 20 clickable systems (`01_Diesel_Engine` through `20_Depth_Gauge_Cluster`).
- **4 Hull View Modes**: Switch live between **Cutaway** (sagittal half-hull clipping plane), **X-Ray** (translucent outer hull), **Full Interior**, and **Exterior**.
- **3D Raycast Selection & Camera Focus**: Hover tooltips, emissive part highlighting, smooth animated camera focus, and camera reset.

### 2. Universal `.GLB` / `.GLTF` Loader & Multi-Domain Auto-Discovery
- **Local-First Parsing**: Drag and drop or load `.glb` / `.gltf` models (including Draco-compressed meshes) directly in the browser.
- **Auto-Detection & Domain Switcher**: Weighted keyword scoring automatically classifies models as **Submarine**, **Surface Ship / Tanker**, **Fighter Jet / Aircraft**, or **Armoured Tank**, with a live domain selector to re-classify parts anytime.
- **Smart Component Naming**: Resolves generic mesh names (`Object_1`, `Mesh_002`, etc.) using parent/ancestor group names, material names, domain keyword dictionaries, and 3D spatial/geometric inference (normalized X/Y/Z coordinates, aspect ratios, and Port/Starboard symmetry).
- **Auto-Alignment**: Automatically rotates Z-longitudinal models to the X axis for proper side cutaways and scales/centers any asset to fit the viewport.

### 3. Subsystems Roster & Component Inspector
- **Searchable Subsystems Roster**: Numbered (`01–N`) parts list with **All Parts** / **20 Core** filters and `◀` / `▶` steppers.
- **Component Inspector Card**: Displays compartment zone, engineering description, `X/Y/Z` coordinates, bounding-box dimensions, triangle count, technical specs/normal operating parameters, and **Emergency & Casualty Drills**.

### 4. Ask Tutor Drawer
- Context-aware naval engineering instructor tied to the selected 3D subsystem and full roster.
- Includes quick-action chips (**Explain Selected System**, **Emergency & Casualty Drill**, **Full Interior Tour**, **Quiz Me (Oral Board)**) and clickable `[01]–[20]` camera-jump badges inside responses.
- Built-in offline engineering fallback when no API key is configured.

### 5. TUTOR AI Studio (3-Tab Right Sidebar)
- **Draw & Check**: HiDPI square HTML5 drawing canvas with mouse, touch, and stylus pressure support (`PointerEvents`), Pen/Eraser/Line/Rect/Ellipse tools, 35-step Undo/Redo, Grid, Symmetry guide, Vehicle Reference Silhouettes, Image Upload, and PNG export. Uses Gemini Vision (`responseSchema` JSON) or offline heuristics to overlay severity-coded bounding-box error markers (`bbox`) on the canvas alongside a score ring, progress sparkline, and **Problem → Why → Fix** cards.
- **Generate 3D**: Text-to-3D CAD blueprint builder (with 8 quick-start chips: `T-90`, `Abrams`, `Spitfire`, `F-16`, `Destroyer`, `Aircraft Carrier`, `Cargo Ship`, `Nuclear Submarine`), Three.js r128-safe geometry builder (`box`, `cylinder`, `cone`, `sphere`, `wedge`, `torus`, `lathe`, `extrude`, `mirror_x`), smooth assembly animation, **Regenerate / Make More Detailed / Change Colours**, **Export .GLB** (`GLTFExporter`), optional Meshy/Tripo API integration, and built-in offline parametric generators.
- **Lessons / History**: Vehicle-scoped engineering chat using context from your last drawing feedback, generated 3D parts, and selected part, plus session history thumbnails and one-click blueprint reload.

### 6. FORGE AI & Copilot Settings + FastAPI Backend Integration
- **FORGE AI Settings Modal**: Configure **FastAPI Backend URL** (with live **Test** button and `localhost`/`127.0.0.1` fallback), **NVIDIA API Key (Nemotron Primary)**, **Gemini API Key (Fallback & Sketch Vision)**, **Gemini Model**, and optional **Meshy / Tripo Text-to-3D API**.
- **Automatic Persistence (when served by FastAPI)**: Displays **`DB: CONNECTED`** / **`DB + AI: CONNECTED`** in the header; automatically saves uploaded `.glb` files, generated 3D blueprints, and drawing check attempts to SQLite (`data/subx.db`), with a modal to browse and reload saved models.

---

## Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | HTML5, Vanilla JavaScript (ES6+), CSS3, Tailwind CSS `3.4.17` (CDN), Canvas 2D, Pointer Events |
| **3D Engine** | Three.js `r128`, `OrbitControls.js`, `GLTFLoader.js`, `DRACOLoader.js`, `GLTFExporter.js` |
| **Backend** | Python 3.11+, FastAPI `0.115.6`, Uvicorn `0.32.1`, Pydantic `2.10.3`, HTTPX `0.28.1`, `python-dotenv` |
| **Database & Storage** | SQLite (`data/subx.db`) + local binary file storage (`data/models/`) |
| **AI Engines** | Google Gemini REST API (`gemini-2.5-flash` / `2.5-pro` / `2.0-flash`), NVIDIA Nemotron (`llama-3.1-nemotron-70b-instruct`), Optional Meshy.ai v2 / Tripo3D |

---

## Project Structure

```text
subx_backend/
├── server.py                                   # FastAPI server, SQLite init, AI & 3D proxies
├── requirements.txt                            # Python dependencies
├── .env.example                                # Environment variable template
├── README.md                                   # Project documentation
├── static/
│   └── sub_x_interactive_3d_submarine_explorer.html  # Single-file 3D frontend
└── data/                                       # Auto-created at runtime
    ├── subx.db                                 # SQLite database (models, drawings, dossiers)
    └── models/                                 # Uploaded .glb / .gltf files# buildathon

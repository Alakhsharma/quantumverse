# Quantumverse

**Explore the Mathematics. Experience the Physics. Discover the Quantum World.**

An interactive quantum mechanics learning, simulation and research platform for
undergraduate students, postgraduate students, PhD scholars, professors and
researchers. Every concept is mathematically understandable, visually
explorable, computationally testable and scientifically verifiable.

Live site (GitHub Pages): https://alakhsharma.github.io/quantumverse/

## What's inside

- **Knowledge library** — 659 topics across 12 areas (foundations, mathematical
  foundations, Schrödinger mechanics, angular momentum, advanced QM,
  entanglement & information, atomic/molecular, quantum optics, many-body,
  condensed matter, relativistic/QFT, frontier), with established /
  active-research / frontier status clearly marked, plus 13 flagship
  20-section deep-dives (tunnelling, harmonic oscillator, particle in a box,
  hydrogen, double-slit, Bloch/spin, entanglement/Bell, Schrödinger, …).
- **Equation explorer** — 330 named equations, KaTeX-rendered, with symbol
  tables, interpretation, derivations and topic links.
- **Structured lessons** — 8 modules / 32 lessons (plain idea → precise
  version → formula → misconception → checkpoint quiz with XP), module exams,
  a review pool, and a 5-chapter flagship double-slit course with
  predict-before-reveal.
- **Circuit Lab** — 18 gates, tap/drag placement, exact state-vector
  simulation to 10 qubits, live Bloch spheres with purity and basis readouts,
  amplitude inspector, step-through teaching, probes, shot sampling, 8 guided
  circuits, density-matrix noise presets to 8 qubits, save, share code,
  OpenQASM 2.0 import/export. Plus a gate reference with matrices and Bloch
  geometry.
- **Simulations & experiments** — 26 numerical simulations (Crank–Nicolson
  Schrödinger solver, exact tunnelling coefficients, double-slit build-up,
  Rabi, Stern–Gerlach, photoelectric, Compton, Bell/CHSH, Grover, BCS gap,
  Landau levels, …) each stating method, assumptions and limits, and 12
  virtual experiments.
- **3D lab** — 24 interactive WebGL scenes: hydrogen orbital probability
  clouds, Bloch sphere, tunnelling barrier, wavefunction surfaces, band
  structure, Fermi surface, phonons and more.
- **Cryostat / Wiring Studio** — 7 temperature stages, 18 components, cable
  routing, educational thermal simulation, 1/5/10-qubit presets, system
  checks, 2D + 3D views, JSON import/export.
- **Programming lab** — write and run Python simulation code on-device
  (in-browser interpreter with NumPy/Matplotlib subset: wavefunction,
  tunnelling, oscillator, Bell, Grover, wave-packet, hydrogen, Lindblad
  templates all execute with plots and tracebacks) plus JavaScript.
- **Learning intelligence** — mastery map, XP, streaks, 14 badges, weak-area
  detection, personal library; knowledge graph / Quantum Brain; derivation
  workbench; LaTeX notebook; programming lab; PhD workspace; quiz + timed
  exam; in-app Test Report.
- **Research explorer** — live Crossref literature search from the browser,
  saved papers, BibTeX export.
- Dark/light themes, hash routing, responsive phone-first layout.

## Run locally

This repository is a self-contained static build: one `index.html`
(~3.2 MB, JS/CSS/KaTeX fonts inlined) plus this README and `.nojekyll`.

- Open `index.html` directly in a browser (`file://` works), or
- serve the folder: `python3 -m http.server 8000` then open
  `http://localhost:8000/`.

No build step, no dependencies, no server required. Relative paths only, so it
works from any subpath (e.g. GitHub Pages project sites).

## Static build vs the full Quantumverse space

Quantumverse also exists as a fullstack app with server actions, a database
and a built-in AI model. This GitHub Pages build has no server, so:

| Feature | Full space | This static build |
| --- | --- | --- |
| Library, equations, lessons, Circuit Lab, simulations, 3D, cryostat, workbench, experiments, quiz/exam, test report | ✅ | ✅ identical client code |
| Notes, saved circuits/designs/experiments/papers, progress, XP, streaks | Server database (synced) | This browser's `localStorage` only — per-browser, never synced, cleared with site data |
| Quantum AI tutor | Live AI model, level-aware, image input | Client-side **library tutor**: answers assembled in-browser from the built-in 659-topic / 330-equation library and labelled as such; no image recognition |
| Paper search | arXiv + Crossref via server | Crossref live direct from browser; arXiv blocked by browser CORS (its API sends no CORS headers) — the UI says so honestly |
| Python simulation lab | ✅ in-browser interpreter | ✅ identical |
| Payments / SSO / hosted CPython (SciPy/SymPy/Qiskit) | Not connected (needs provider accounts) | Not connected (same) |

No secrets are in this build; nothing phones home except the Crossref API
when you search papers and Google Fonts for typography.

## Scientific accuracy & tests

Equations are established textbook results (Griffiths; Sakurai & Napolitano;
Shankar; Cohen-Tannoudji; Nielsen & Chuang); frontier topics are labelled;
no citations are invented. Simulations state their numerical method,
discretisation, boundary conditions and limitations, and are validated
against analytical benchmarks.

Test suite (run against this build's source, 25 Dec 2026):

- Standard physics tests: **79/79 pass**
- Analytical benchmarks: **10/10 pass**
- Feature tests (Bell/GHZ/Deutsch/teleportation/OpenQASM round-trip, noise
  trace preservation, …): **47/47 pass**
- Formula render check: **1,124/1,124** formulas render (strict KaTeX)
- Python execution tests: **18/18 pass** (every template's numeric output
  and plots, custom NumPy+plot code, NameError/SyntaxError tracebacks)
- **Total: 1,931 assertions, 0 failures**
- Static API layer unit-tested: localStorage persistence round-trips
  (notes/XP/circuits/activity), library-tutor answers with equations, live
  Crossref search returning real records, honest arXiv CORS error state.
- TypeScript typecheck of the static client: clean.

Known limits: 3D drag/pinch feel and iOS file downloads need on-device
confirmation; the cryostat thermal model is educational; circuit sharing is a
copyable share code, not a URL.

Mobile layout (26 Dec 2026): fixed the iPhone report of the quantum-computer
3D model hiding off the right edge and page formatting breaking — responsive
3D camera framing for portrait canvases, no page-level horizontal overflow,
non-overlapping cryostat component chips, stacked thermal-simulation cards
on phones, and full-width preset/2D-3D controls. Verified at 390px phone
width in a browser probe; real-device Safari confirmation still welcome.

## Tech

React + TypeScript, Tailwind CSS, KaTeX, Three.js (WebGL), Recharts.
Bundled with Bun into the single self-contained `index.html` in this repo.

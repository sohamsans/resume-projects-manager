# RESUME PROJECTS MANAGER — Master Memory Index

## 1. User & Portfolio Target
- **Candidate:** Soham Sharma (`sohamsans`, `ssoham874@gmail.com`)
- **Portfolio Site:** `https://sohamsans.in` (Netlify: `sohamsans-portfolio`, Local: `d:\Website Portfolio`, GitHub: `https://github.com/sohamsans/soham-sharma-portfolio.git`)
- **Goal:** Audit/upgrade all aerospace & engineering projects (`README.md`, `XYZ_DELIVERABLE.md`, builds/plots, `npm run build` / `pytest`), keep **1 GitHub repo per project**, update `sohamsans.in`, and use `d:\RESUME PROJECTS MANAGER` as the **consolidated tracking/index repo**.

## 2. Local Aerospace & Engineering Projects
- `d:\Website Portfolio` — Next.js 15 / React 19 / R3F / Tailwind (`sohamsans.in`, `out/`, `netlify/functions/`). Key data: `src/data/portfolioData.ts`.
- `d:\CEA` — Al-Mg WBR Combustion & CONVERGE CFD Suite (`https://github.com/sohamsans/Al-Mg-WBR-combustion-simulation-and-CONVERGE-CFD-suite.git`). Python, RocketCEA, BATES ballistics, `optimize_expulsion.py`, `bates_converge_cfd_exporter.py`.
- `d:\Drone optimization` — DroneCraft / AeroOptima (`https://github.com/sohamsans/DroneCraft.git`). FastAPI + React/Three.js, BEMT, DC motor/battery sag, NSGA-II, Docker.
- `d:\PINNACLE` — AETHER-GNC (local). 6-DOF quaternion GNC, TVC/RCS/Grid-Fins, Lambert/GMAT, PINN/PPO -> `<50 KB` INT8 ONNX/C99, `desktop_app.py`.
- `d:\automated meshing` — AeroMesh 2D Pro (local). FastAPI (`backend/main.py`, `engine.py`, `geometry.py`) + React/Vite/TS (`frontend/`).
- `d:\Space PBL` — Taichi CUDA GPU stellar physics (`stellar_evolution_3dgs.py`, `cinematic_stellar.py`).
- `d:\CFD @` — Pointwise `.pw`, `.cgns`, `.iges`, SU2/CONVERGE SRM (`SRM/`, `arrow/`, `mesh arrow/`, `cfd/`).
- `d:\litbuddy` — ResearchLoom (`https://github.com/sohamsans/researchloom.git`, `https://litbuddy.netlify.app`, `https://litreviewdhara.netlify.app`).
- `d:\LexiCraft` — Rust + Python UIA + SLM overlay.
- `d:\MATLAB SCRIPTS\thar\constraint.mlx` — MATLAB constraint analysis.
- `C:\Users\ssoha\Desktop\task-project` — React + Firebase PERT/task app.

## 3. GitHub Public Repos (`sohamsans`, 13 total)
`researchloom`, `Al-Mg-WBR-combustion-simulation-and-CONVERGE-CFD-suite`, `DroneCraft`, `python-archery-physics`, `OrderingChaos`, `Drone-Swarm-Time-Deviation-Optimization-`, `python-guidance-lab`, `SU2_CFG_MESH_BURGER`, `SU2_CFG_MESH_WEDGE`, `SU2_CFG_MESH_ARROW`, `pycycle`, `LEARNING_PYTHON_INTEGRATION`, `SU2_CFG_MESH_EULER_TEST`.

## 4. Netlify Sites (`Curiosity` team, 18 total)
- **Portfolio:** `sohamsans-portfolio` (`https://sohamsans.in`)
- **Aerospace/Eng:** `sizingdhara`, `polytropic-paremetric-propulsion-sans`, `computational-mechanics-pbl`, `spacetech-pbl-sans`, `stellar-engine-sans`, `pert-calculator-drone-v2`, `inventory-dashboard-sans`, `nasa-presentation`
- **Research/Club/Other:** `litbuddy`, `litreviewdhara`, `dirtmarshallsracing` (`https://dirtmarshalls.space`), `dirtmarshalls`, `hvxdirtmarshalls`, `dna-decoder-sans`, `lms-calendar`, `resonant-dodol-960597`, `whack-a-aishi`

## 5. Audit Progress & Verified Results
- [x] Full inventory & plan presented
- [x] `d:\CEA`: `pytest` `5 passed in 9.26s`, `optimize_expulsion.py` `200` pts -> `docs/plots/expulsion_optimization_map.png`, `XYZ_DELIVERABLE.md`
- [x] `d:\Drone optimization`: `pytest` `14 passed in 6.00s`, `next build` `0` errors (`115 kB`), `XYZ_DELIVERABLE.md`
- [x] `d:\automated meshing`: `pytest` `5 passed in 0.77s` (78 quads, avg Q `0.810385`), `vite build` `0` errors (`2.23s`), `README.md`, `XYZ_DELIVERABLE.md`
- [x] `d:\litbuddy`: `vite build` `0` errors (`14.20s`), `pytest` `1` collection error (`backend/test_backend.py`), `XYZ_DELIVERABLE.md`
- [x] `d:\Space PBL`: `README.md`, `XYZ_DELIVERABLE.md` (requires CUDA runtime; not executed headless)
- [x] `d:\PINNACLE`: `pytest --ignore=tests/e2e` **37 passed, 2 failed** (`207.42s`, `test_teacher_closed_loop.py` HOVERSLAM 4/9), `XYZ_DELIVERABLE.md`
- [x] `d:\Website Portfolio`: Updated `src/data/portfolioData.ts` (15 projects), `npm run build` `0` errors (`192 kB`, `7/7` pages), `README.md`, `XYZ_DELIVERABLE.md`
- [ ] Initialize `d:\RESUME PROJECTS MANAGER` git repo & push to GitHub (when ready)

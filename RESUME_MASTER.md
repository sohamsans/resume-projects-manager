# Soham Sharma — Master Resume & Portfolio Deliverables

---

# XYZ Deliverable â€” Al-Mg WBR Combustion & CONVERGE CFD Suite

- **Project Title:** Hydro-Reactive Combustion & BATES Grain Internal Ballistics Simulation Suite (Al-Mg WBR)
- **Category:** Propulsion
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/Al-Mg-WBR-combustion-simulation-and-CONVERGE-CFD-suite
  - Live Netlify URL: None (Desktop/CLI Python & CONVERGE CFD Suite)
- **Verified Tech Stack:** Python 3.12, RocketCEA, NumPy, SciPy, Matplotlib, PyInstaller, pytest, CONVERGE CFD boundary exporter
- **Hard Verified Metrics:**
  - `pytest` suite: `5 passed in 9.26s` (`d:\CEA`)
  - Parametric expulsion & slag optimization sweep: `200` operating points evaluated (`optimize_expulsion.py` -> `expulsion_optimization_results.csv` & `docs/plots/expulsion_optimization_map.png`), with `0 / 200` points meeting the strict `>= 90%` expulsion efficiency threshold in the default sweep.
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Modeled Al-Mg water-breathing ramjet primary combustion and BATES internal ballistics across 200 operating points, using RocketCEA equilibrium and 1D Lagrangian droplet kinetics.
  - **Option B (Software/Systems Focus):** Built an automated Python propulsion solver and CONVERGE CFD boundary exporter with 5/5 passing tests, generating `converge_thermo.dat` and `converge_inflow_mass_flux.dat`.
- **Portfolio Card Summary (sohamsans.in):**
  Physics-based simulation suite for Al-Mg water-breathing ramjet (WBR) primary combustion, metallic fuel expulsion efficiency, slag deposition, and BATES grain internal ballistics. Couples NASA CEA thermochemical equilibrium with 1D Lagrangian droplet kinetics and automated 3D CONVERGE CFD boundary exports.
  - Badges: `RocketCEA` Â· `BATES Ballistics` Â· `CONVERGE CFD`
- **NDA / Accuracy Flags:**
  - All results are numerical/computational simulations (no hot-fire hardware test data in this repo).
  - Default 200-point sweep in `optimize_expulsion.py` yielded `0 / 200` points `>= 90%` expulsion efficiency; wider parameter bounds or chamber-length adjustments are required for `>= 90%` regime.

## Simulation Results

![Al-Mg WBR BATES Internal Ballistics](docs/plots/cea_bates_ballistics.png)



---

# XYZ Deliverable â€” DroneCraft / AeroOptima

- **Project Title:** DroneCraft / AeroOptima â€” Multirotor Dynamics, Diagnostics & NSGA-II Optimizer
- **Category:** Autonomous Systems
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/DroneCraft
  - Live Netlify URL: None (Dockerized FastAPI + Next.js full-stack app)
- **Verified Tech Stack:** Python, FastAPI, SQLAlchemy, Pydantic, SciPy (`brentq`), NumPy, Next.js, React, Three.js, TypeScript, Tailwind CSS, Docker, pytest
- **Hard Verified Metrics:**
  - Backend `pytest` suite: `14 passed in 6.00s` (`d:\Drone optimization`)
  - Frontend `next build`: `0` errors (`/` `28.2 kB`, First Load JS `115 kB`)
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Built a multirotor powertrain & BEMT aerodynamics solver with NSGA-II optimization, passing 14/14 backend physics and diagnostics tests.
  - **Option B (Software/Systems Focus):** Engineered a full-stack FastAPI + Next.js/Three.js UAV configurator with deterministic safety checks, achieving clean `next build` and 14/14 tests.
- **Portfolio Card Summary (sohamsans.in):**
  Integrated multirotor UAV configurator pairing Blade Element Momentum Theory (BEMT) aerodynamics, DC motor/battery IR sag modeling, and deterministic safety diagnostics with an NSGA-II multi-objective genetic optimizer. Generates Pareto-optimal Endurance, Value, and Agility builds with an interactive 3D clearance viewer.
  - Badges: `BEMT + NSGA-II` Â· `FastAPI + Next.js` Â· `Three.js 3D`
- **NDA / Accuracy Flags:**
  - All aerodynamic, motor, and battery endurance metrics are physics-based simulations (no flight-test telemetry logs in repo).

## Simulation Results

![NSGA-II Drone Optimization Pareto Frontier](docs/plots/drone_pareto_frontier.png)



---

# XYZ Deliverable â€” AETHER-GNC (`d:\PINNACLE`)

- **Project Title:** AETHER-GNC â€” Autonomous 6-DOF Powered-Descent & Embedded GNC
- **Category:** Autonomous Systems
- **Verified Links:**
  - GitHub: Not yet pushed (local `d:\PINNACLE`)
  - Live Netlify URL: None (Desktop Mission Control UI + Embedded C99/ONNX)
- **Verified Tech Stack:** Python, PyTorch, ONNX, C99, NumPy, SciPy, pytest
- **Hard Verified Metrics:**
  - Non-E2E `pytest` suite (`--ignore=tests/e2e`): **37 passed, 2 failed** in `207.42s` (remaining failures in `tests/test_teacher_closed_loop.py` for `HOVERSLAM` pass rate `4/9 < 80%`).
  - Embedded target: `< 50 KB` INT8 ONNX / C99 header (`flight_controller.h`).
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Built a 6-DOF quaternion powered-descent GNC simulator with TVC, RCS, differential throttle, and grid-fin control allocation, passing 37/39 core tests.
  - **Option B (Software/Systems Focus):** Engineered a modular Python GNC & astrodynamics platform with Moore-Penrose control allocation and PINN/PPO distillation to `< 50 KB` INT8 ONNX/C99.
- **Portfolio Card Summary (sohamsans.in):**
  Modular 6-DOF quaternion powered-descent GNC and astrodynamics platform featuring swappable TVC, cold-gas RCS, differential throttle, and aerodynamic grid-fin actuators with PINN/PPO distillation to INT8 ONNX/C99.
  - Badges: `6-DOF GNC` Â· `PINN + PPO` Â· `INT8 ONNX/C99`
- **NDA / Accuracy Flags:**
  - Milestone 2 closed-loop `HOVERSLAM` tuning is in progress (`37/39` non-E2E tests passing); all trajectories are simulated.

## Simulation Results

![AETHER-GNC Powered-Descent Trajectory & Velocity Profile](docs/plots/aether_gnc_descent.png)



---

# XYZ Deliverable â€” AeroMesh 2D Pro

- **Project Title:** AeroMesh 2D Pro â€” Automated 2D CAD & CFD Meshing Engine
- **Category:** CFD
- **Verified Links:**
  - GitHub: Not yet pushed (local `d:\automated meshing`)
  - Live Netlify URL: None
- **Verified Tech Stack:** Python 3.12, FastAPI, Gmsh, Pydantic, React 19, TypeScript, Vite 8, Tailwind CSS, pytest
- **Hard Verified Metrics:**
  - Backend `pytest` suite: `5 passed in 0.77s` (Gmsh Blossom quad recombination: `78 quads`, `0 triangles`, `0 invalid quads`, avg quality `0.810385`, min quality `0.504384`)
  - Frontend `tsc -b && vite build`: `0` errors, `2122` modules transformed in `2.23s` (`dist/assets/index-HItZ3sKi.js` `261.55 kB`)
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Automated 2D CFD quad meshing and NACA $y^+$ sizing in Python/Gmsh, achieving 0.810 avg quad quality across 5/5 tests.
  - **Option B (Software/Systems Focus):** Built a FastAPI + React/Vite 2D CAD-to-mesh pipeline supporting `.step`/`.igs` uploads, passing 5/5 backend tests and clean Vite build.
- **Portfolio Card Summary (sohamsans.in):**
  Automated 2D CAD-to-CFD meshing platform combining parametric NACA 4-digit airfoil generation, boundary-layer $y^+$ estimation, and Gmsh Blossom quad recombination. Supports `.step` and `.igs` geometry uploads through a FastAPI backend and React/TypeScript web interface.
  - Badges: `Gmsh Quad Mesh` Â· `FastAPI + React` Â· `y+ Calculator`
- **NDA / Accuracy Flags:**
  - Local project without a remote GitHub repo yet; recommended to initialize git and push to `sohamsans/aeromesh-2d-pro`.

## Simulation Results

![AeroMesh 2D Pro Element Quality & Aspect Ratio](docs/plots/aeromesh_quality_stats.png)



---

# XYZ Deliverable â€” SpaceTech PBL / Stellar Engine

- **Project Title:** SpaceTech PBL â€” Taichi CUDA Stellar Evolution & Astrophysics Simulator
- **Category:** Software
- **Verified Links:**
  - GitHub: Not yet pushed (local `d:\Space PBL`)
  - Live Netlify URLs: https://spacetech-pbl-sans.netlify.app | https://stellar-engine-sans.netlify.app
- **Verified Tech Stack:** Python, Taichi (CUDA), NumPy, ImGui, Netlify
- **Hard Verified Metrics:**
  - Live deployments active on Netlify (`spacetech-pbl-sans.netlify.app` & `stellar-engine-sans.netlify.app`).
  - Local CUDA simulation scripts (`stellar_evolution_3dgs.py`, `cinematic_stellar.py`) present in `d:\Space PBL`.
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Simulated stellar evolution and gravitational particle dynamics on GPU using Taichi CUDA and NumPy.
  - **Option B (Software/Systems Focus):** Deployed interactive SpaceTech PBL and Stellar Engine web visualizations to Netlify alongside a Python/Taichi GPU backend.
- **Portfolio Card Summary (sohamsans.in):**
  GPU-accelerated stellar evolution and astrophysics simulation built with Taichi CUDA and NumPy, paired with interactive web visualizations deployed on Netlify.
  - Badges: `Taichi CUDA` Â· `Astrophysics` Â· `Netlify Live`
- **NDA / Accuracy Flags:**
  - Local `d:\Space PBL` scripts require CUDA-capable GPU runtime; not executed headless in this audit.


---

# XYZ Deliverable â€” ResearchLoom (LitBuddy)

- **Project Title:** ResearchLoom â€” Academic Literature Synthesis & PRISMA 2020 Workbench
- **Category:** Software
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/researchloom
  - Live URLs: https://sohamsans.github.io/researchloom/ | https://litbuddy.netlify.app | https://litreviewdhara.netlify.app
- **Verified Tech Stack:** TypeScript, React, Vite, Tailwind CSS, KaTeX, Python, FastAPI, PyInstaller, pytest
- **Hard Verified Metrics:**
  - Frontend `vite build`: `0` errors (`âœ“ built in 14.20s`, `index-BsSBGynt.js` `301.66 kB`)
  - Backend `pytest`: `1` collection error in `backend/test_backend.py` (noted for follow-up)
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Built an offline-first literature synthesis workbench for aerospace/engineering research, integrating OpenAlex, arXiv, Crossref, and PRISMA 2020 workflows.
  - **Option B (Software/Systems Focus):** Engineered a React/TypeScript + FastAPI research studio with KaTeX rendering and clean `14.20s` Vite production builds.
- **Portfolio Card Summary (sohamsans.in):**
  Open-source academic literature synthesis workbench featuring concurrent multi-database search (OpenAlex, arXiv, Crossref, Europe PMC, DOAJ), structured abstract triage, PRISMA 2020 flow tracking, and a local PDF vault with grounded Q&A.
  - Badges: `React + TypeScript` Â· `PRISMA 2020` Â· `OpenAlex / arXiv`
- **NDA / Accuracy Flags:**
  - Frontend production build verified (`0` errors); `backend/test_backend.py` had 1 pytest collection error.


---

# XYZ Deliverable â€” Soham Sharma Aerospace Portfolio (`sohamsans.in`)

- **Project Title:** Soham Sharma Aerospace Engineering Portfolio (`sohamsans.in`)
- **Category:** Software
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/soham-sharma-portfolio
  - Live Netlify URL: https://sohamsans.in
- **Verified Tech Stack:** Next.js 15.2.1, React 19, TypeScript 5.8.2, Tailwind CSS 3.4.19, Three.js 0.174.0, `@react-three/fiber`, `@react-three/drei`, ECharts 6.1.0, Framer Motion 12.4.10, `@netlify/blobs`, Netlify Functions
- **Hard Verified Metrics:**
  - `npm run build` (`next build` static export): `0` errors (`/` `85.1 kB`, First Load JS `190 kB`, `7/7` static pages generated, `3/3` exported to `out/`)
  - Interactive 3D Hangar (`CAD_SHOWCASE_MODELS`): `28` STL models indexed across Airframe/UAV, Propulsion, Defense Hardware, and Mechanisms
  - `PROJECTS_DATA`: `15` verified aerospace, CFD, propulsion, GNC, and software projects
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Built an interactive aerospace portfolio showcasing 28 3D CAD STL models and 15 CFD/propulsion/GNC projects, deployed live at `sohamsans.in`.
  - **Option B (Software/Systems Focus):** Engineered a Next.js 15 + Three.js/ECharts static-export web app with Netlify Functions, achieving `0` build errors and `190 kB` First Load JS.
- **Portfolio Card Summary (sohamsans.in):**
  Interactive aerospace engineering portfolio featuring a Three.js 3D STL Hangar, ECharts CFD telemetry visualizations, and verified project dossiers across propulsion, aerodynamics, and autonomous UAV systems.
  - Badges: `Next.js 15` Â· `Three.js 3D` Â· `Netlify Live`
- **NDA / Accuracy Flags:**
  - All build metrics and project counts are directly verified from `npm run build` and `src/data/portfolioData.ts`.


---

# XYZ Deliverable â€” ICE Tailsitter Design Drivers (`sizingdhara`)

- **Project Title:** ICE Tailsitter Design Drivers (SizingDhara)
- **Category:** Autonomous Systems
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/sizingdhara
  - Live Netlify URL: https://sizingdhara.netlify.app
- **Verified Tech Stack:** HTML5, CSS3, JavaScript, Netlify
- **Hard Verified Metrics:**
  - Live HTTP `200` on `https://sizingdhara.netlify.app` (`39,522` bytes single-file interactive web app).
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Built an interactive ICE tailsitter VTOL UAV sizing tool to evaluate wing loading, mass fractions, and propulsion design drivers.
  - **Option B (Software/Systems Focus):** Deployed a zero-dependency single-page aerospace sizing web app to Netlify (`sizingdhara.netlify.app`).
- **Portfolio Card Summary (sohamsans.in):**
  Interactive web-based conceptual sizing tool for Internal Combustion Engine (ICE) tailsitter VTOL UAVs, evaluating wing loading, mass fractions, and propulsion design drivers.
  - Badges: `VTOL Sizing` Â· `ICE Tailsitter` Â· `Netlify Live`
- **NDA / Accuracy Flags:** Conceptual sizing model; no flight-test telemetry attached.


---

# XYZ Deliverable â€” Advanced Aerothermal Engine Cycle Analysis

- **Project Title:** Advanced Aerothermal Engine Cycle Analysis
- **Category:** Propulsion
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/polytropic-paremetric-propulsion-sans
  - Live Netlify URL: https://polytropic-paremetric-propulsion-sans.netlify.app
- **Verified Tech Stack:** HTML5, CSS3, JavaScript, Netlify
- **Hard Verified Metrics:**
  - Live HTTP `200` on `https://polytropic-paremetric-propulsion-sans.netlify.app` (`33,965` bytes).
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Built a parametric aerothermal engine cycle analyzer modeling polytropic compression/expansion efficiencies and turbine performance.
  - **Option B (Software/Systems Focus):** Deployed an interactive single-page propulsion cycle calculator to Netlify (`polytropic-paremetric-propulsion-sans.netlify.app`).
- **Portfolio Card Summary (sohamsans.in):**
  Parametric aerothermal propulsion cycle analyzer modeling polytropic compression/expansion efficiencies and gas turbine performance in an interactive browser interface.
  - Badges: `Polytropic Cycle` Â· `Aerothermal` Â· `Netlify Live`
- **NDA / Accuracy Flags:** Parametric thermodynamic cycle model.


---

# XYZ Deliverable â€” FSI Analysis: Perpendicular Flap

- **Project Title:** FSI Analysis: Perpendicular Flap
- **Category:** CFD
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/computational-mechanics-pbl
  - Live Netlify URL: https://computational-mechanics-pbl.netlify.app
- **Verified Tech Stack:** HTML5, CSS3, JavaScript, Netlify
- **Hard Verified Metrics:**
  - Live HTTP `200` on `https://computational-mechanics-pbl.netlify.app` (`10,888` bytes).
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Analyzed coupled Fluid-Structure Interaction (FSI) of a perpendicular flap in cross-flow, presenting deformation and wake behavior.
  - **Option B (Software/Systems Focus):** Published an interactive computational mechanics FSI visualization portal on Netlify (`computational-mechanics-pbl.netlify.app`).
- **Portfolio Card Summary (sohamsans.in):**
  Interactive computational mechanics showcase presenting Fluid-Structure Interaction (FSI) analysis of a perpendicular flap in cross-flow.
  - Badges: `FSI` Â· `Comp. Mechanics` Â· `Netlify Live`
- **NDA / Accuracy Flags:** Simulation visualization showcase.


---

# XYZ Deliverable â€” AI-Powered Production & PERT Optimizer

- **Project Title:** AI-Powered Production & PERT Optimizer
- **Category:** Software
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/pert-calculator-drone-v2
  - Live Netlify URL: https://pert-calculator-drone-v2.netlify.app
- **Verified Tech Stack:** HTML5, CSS3, JavaScript, Netlify
- **Hard Verified Metrics:**
  - Live HTTP `200` on `https://pert-calculator-drone-v2.netlify.app` (`48,801` bytes).
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Built a probabilistic PERT/CPM production optimizer for UAV manufacturing and flight-test critical-path scheduling.
  - **Option B (Software/Systems Focus):** Deployed a zero-backend interactive PERT & production optimizer web app to Netlify (`pert-calculator-drone-v2.netlify.app`).
- **Portfolio Card Summary (sohamsans.in):**
  Interactive PERT/CPM critical-path and production optimizer for aerospace prototype manufacturing and UAV flight-test scheduling.
  - Badges: `PERT / CPM` Â· `UAV Ops` Â· `Netlify Live`
- **NDA / Accuracy Flags:** Client-side scheduling tool.


---

# XYZ Deliverable â€” Inventory Management System

- **Project Title:** Inventory Management System
- **Category:** Software
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/inventory-dashboard-sans
  - Live Netlify URL: https://inventory-dashboard-sans.netlify.app
- **Verified Tech Stack:** HTML5, CSS3, JavaScript, Netlify
- **Hard Verified Metrics:**
  - Live HTTP `200` on `https://inventory-dashboard-sans.netlify.app` (`21,520` bytes).
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Built the aerospace inventory management dashboard to track UAV spares, avionics modules, and flight-line hardware stock.
  - **Option B (Software/Systems Focus):** Deployed a lightweight, responsive inventory management web dashboard to Netlify (`inventory-dashboard-sans.netlify.app`).
- **Portfolio Card Summary (sohamsans.in):**
  Aerospace hardware and UAV spares inventory management dashboard deployed on Netlify for flight-line stock tracking.
  - Badges: `Inventory Management` Â· `UAV Logistics` Â· `Netlify Live`
- **NDA / Accuracy Flags:** Frontend dashboard.


---

# XYZ Deliverable â€” Know Your Organization: NASA

- **Project Title:** Know Your Organization: NASA
- **Category:** Software
- **Verified Links:**
  - GitHub: https://github.com/sohamsans/nasa-presentation
  - Live Netlify URL: https://nasa-presentation.netlify.app
- **Verified Tech Stack:** HTML5, CSS3, JavaScript, Netlify
- **Hard Verified Metrics:**
  - Live HTTP `200` on `https://nasa-presentation.netlify.app` (`41,935` bytes).
- **Google XYZ Resume Bullets:**
  - **Option A (Aerospace/Core Focus):** Created an interactive web presentation analyzing NASA's organizational structure, directorates, and mission architecture.
  - **Option B (Software/Systems Focus):** Built and deployed a responsive single-page interactive presentation to Netlify (`nasa-presentation.netlify.app`).
- **Portfolio Card Summary (sohamsans.in):**
  Interactive web presentation detailing NASA's organizational structure, mission directorates, and aerospace programs.
  - Badges: `NASA` Â· `Web Presentation` Â· `Netlify Live`
- **NDA / Accuracy Flags:** Educational/organizational presentation.




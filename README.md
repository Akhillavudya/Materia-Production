# Materia

**A conversational agent that does real computational-materials work.** You describe the
material and the task in plain English; Materia picks the right tool, runs it, and hands
back the files a DFT or MLP workflow actually needs — POSCAR, INCAR, KPOINTS, POTCAR,
relaxed structures, phonon bands, elastic tensors, migration barriers.

Not a chatbot that explains materials science. A chatbot that **performs** it: 23
production tools over `pymatgen` / `ASE` / `phonopy` and six machine-learned interatomic
potentials, with long simulations running as tracked async jobs.

<p align="center">
  <img src="docs/media/screenshots/00-landing-hero.png" width="900" alt="Materia landing page: Discover, simulate, and analyze materials — just by chatting">
</p>

<p align="center">
  <b><a href="#see-it-work--19-recorded-clips">▶ Watch it work (19 clips)</a></b> ·
  <a href="#how-it-works">Architecture</a> ·
  <a href="#the-23-tools">The 23 tools</a> ·
  <a href="#does-it-actually-work-validation">Validation</a> ·
  <a href="#run-it-yourself">Run it</a>
</p>

---

## Contents

| | |
|---|---|
| [What it looks like](#what-it-looks-like) | The UI, end to end, including the 3D viewer |
| [See it work](#see-it-work--19-recorded-clips) | 19 screen recordings, one per tool |
| [How it works](#how-it-works) | Agent loop, SSE protocol, plan→confirm gate |
| [The 23 tools](#the-23-tools) | Full tool surface |
| [Async job system](#async-job-system) | Celery / Redis / Postgres, live progress |
| [What it produces](#what-it-produces) | Real output from real runs |
| [Validation](#does-it-actually-work-validation) | T1–T5: accuracy, reliability, scaling |
| [Stack](#stack) | Backend, frontend, desktop |
| [Run it yourself](#run-it-yourself) | Docker in one command |
| [Who it's for](#who-its-for) | Academics, industry, materials engineers |
| [Repo map](#repo-map) | Where everything lives |

---

## What it looks like

**The whole loop, in twelve seconds** — type a question, the agent picks a tool, results
come back as structured cards:

<p align="center">
  <img src="docs/media/hero-search-to-structure.gif" width="820" alt="Searching the Materials Project for LiCoO2 from the chat box and getting ranked results back">
</p>

<table>
<tr>
<td width="50%"><img src="docs/media/screenshots/01-new-session.png" alt="New session greeting with example prompts"></td>
<td width="50%"><img src="docs/media/screenshots/02-search-results.png" alt="Materials Project search results table"></td>
</tr>
<tr>
<td><b>A session starts empty.</b> Upload a POSCAR/CIF, or just ask for a material by name — the agent decides which of the 23 tools to reach for.</td>
<td><b>Multi-database search.</b> One query hits Materials Project, C2DB and OQMD; results come back as ranked cards with <code>material_id</code>, symmetry and energy above hull.</td>
</tr>
<tr>
<td><img src="docs/media/screenshots/03-vasp-inputs-chat.png" alt="Generated VASP input deck in chat"></td>
<td><img src="docs/media/screenshots/04-manual-tool-card.png" alt="Manual VASP input card with parameters"></td>
</tr>
<tr>
<td><b>A complete VASP deck from one sentence.</b> INCAR, KPOINTS, POSCAR and POTCAR, with the agent flagging that the POTCAR ENCUT floor (649 eV) exceeds its own default — the kind of thing that silently ruins a calculation.</td>
<td><b>Every tool is also a form.</b> Prefer clicking to typing? The right panel exposes 17 of the 23 tools as parameter cards, and manual runs post into the same chat timeline.</td>
</tr>
<tr>
<td><img src="docs/media/screenshots/06-jobs-dashboard.png" alt="Async jobs dashboard"></td>
<td><img src="docs/media/screenshots/05-inline-file-viewer.png" alt="Inline POSCAR file viewer"></td>
</tr>
<tr>
<td><b>Long runs become jobs.</b> Relaxation, MD, phonons, elastic, SQS and NEB are queued to a Celery worker with live phase-aware progress — the chat stays usable while they run.</td>
<td><b>Nothing is a black box.</b> Every generated file opens in a resizable inline viewer, so you can read the POSCAR the agent just wrote before you trust it.</td>
</tr>
</table>

### Structures are inspected, not imagined

<p align="center">
  <img src="docs/media/screenshots/21-structure-viewer.png" width="900" alt="Built-in 3D structure viewer showing a 152-atom LiCoO2 supercell in ball-and-stick style">
</p>

A VESTA-style viewer is built in, so the thing the agent just produced is something you can
actually look at — here a 152-atom Co₄₈Li₈O₉₆ cell with its unit cell and boundary atoms
drawn. Five render styles (ball-and-stick, space-filling, **coordination polyhedra**,
wireframe, stick), on-the-fly supercell expansion, atom labels, axes and PNG export. The
polyhedra are computed client-side as a convex hull over periodic images, so rotating is
instant and nothing round-trips to the server.

---

## See it work — 19 recorded clips

Nineteen screen recordings, **16 min 34 s total**, cut from a single unedited session.
Every clip starts from the same 12-atom conventional **LiCoO₂** cell (R-3m, #166), so the
series doubles as one continuous cathode study: delithiation, Ni doping, (001) surface
chemistry, Li migration, DFT+U inputs, Li/Ni disorder.

**Click any thumbnail to play.** The full shooting script, with the exact prompt and
manual-card values behind every clip, is in
[`docs/tutorial/TUTORIAL_23_CLIPS.md`](docs/tutorial/TUTORIAL_23_CLIPS.md); the per-clip
write-ups are in [`docs/tutorial/README.md`](docs/tutorial/README.md).

### Act 1 — Get a structure in

| | |
|---|---|
| [<img src="docs/media/thumbs/thumb-clip-04-search-materials.jpg" width="380">](docs/tutorial/clips/clip-04-search-materials.mp4)<br>**4 · Search the databases** · `search_materials` · 12s | [<img src="docs/media/thumbs/thumb-clip-05-analyze-symmetry.jpg" width="380">](docs/tutorial/clips/clip-05-analyze-symmetry.mp4)<br>**5 · Find the space group** · `analyze_symmetry` · 13s |

### Act 2 — Reshape the cell

| | |
|---|---|
| [<img src="docs/media/thumbs/thumb-clip-06-make-supercell.jpg" width="380">](docs/tutorial/clips/clip-06-make-supercell.mp4)<br>**6 · Build a supercell** · `make_supercell` · 37s | [<img src="docs/media/thumbs/thumb-clip-07-convert-structure.jpg" width="380">](docs/tutorial/clips/clip-07-convert-structure.mp4)<br>**7 · Export to CIF** · `convert_structure` · 33s |

### Act 3 — Point defects

| | |
|---|---|
| [<img src="docs/media/thumbs/thumb-clip-08-create-vacancy.jpg" width="380">](docs/tutorial/clips/clip-08-create-vacancy.mp4)<br>**8 · Lithium vacancies** · `create_vacancy` · 1m02s | [<img src="docs/media/thumbs/thumb-clip-09-create-substitution.jpg" width="380">](docs/tutorial/clips/clip-09-create-substitution.mp4)<br>**9 · Dope Co with Ni** · `create_substitution` · 47s |
| [<img src="docs/media/thumbs/thumb-clip-10-create-interstitial.jpg" width="380">](docs/tutorial/clips/clip-10-create-interstitial.mp4)<br>**10 · Add an interstitial** · `create_interstitial` · 35s | |

### Act 4 — Surfaces

| | |
|---|---|
| [<img src="docs/media/thumbs/thumb-clip-11-make-slab.jpg" width="380">](docs/tutorial/clips/clip-11-make-slab.mp4)<br>**11 · Cut a (001) surface** · `make_slab` · 48s | [<img src="docs/media/thumbs/thumb-clip-12-add-vacuum.jpg" width="380">](docs/tutorial/clips/clip-12-add-vacuum.mp4)<br>**12 · Set the vacuum gap** · `add_vacuum` · 43s |
| [<img src="docs/media/thumbs/thumb-clip-13-add-adsorbate.jpg" width="380">](docs/tutorial/clips/clip-13-add-adsorbate.mp4)<br>**13 · Adsorb a molecule** · `add_adsorbate` · 1m03s | |

### Act 5 — VASP inputs

| | |
|---|---|
| [<img src="docs/media/thumbs/thumb-clip-14-generate-vasp-inputs.jpg" width="380">](docs/tutorial/clips/clip-14-generate-vasp-inputs.mp4)<br>**14 · Full deck with DFT+U** · `generate_vasp_inputs` · 1m05s | [<img src="docs/media/thumbs/thumb-clip-15-generate-poscar.jpg" width="380">](docs/tutorial/clips/clip-15-generate-poscar.mp4)<br>**15 · Just the POSCAR** · `generate_poscar` · 24s |
| [<img src="docs/media/thumbs/thumb-clip-16-generate-kpoints.jpg" width="380">](docs/tutorial/clips/clip-16-generate-kpoints.mp4)<br>**16 · Choose your k-mesh** · `generate_kpoints` · 33s | |

### Act 6 — Simulations (async jobs)

| | |
|---|---|
| [<img src="docs/media/thumbs/thumb-clip-17-optimize-structure.jpg" width="380">](docs/tutorial/clips/clip-17-optimize-structure.mp4)<br>**17 · Relax it with MACE** · `optimize_structure` · 1m39s | [<img src="docs/media/thumbs/thumb-clip-18-run-md-simulation.jpg" width="380">](docs/tutorial/clips/clip-18-run-md-simulation.mp4)<br>**18 · Heat it to 800 K** · `run_md_simulation` · 1m36s |
| [<img src="docs/media/thumbs/thumb-clip-19-compute-elastic-tensor.jpg" width="380">](docs/tutorial/clips/clip-19-compute-elastic-tensor.mp4)<br>**19 · Elastic moduli** · `compute_elastic_tensor` · 1m13s | [<img src="docs/media/thumbs/thumb-clip-20-compute-phonons.jpg" width="380">](docs/tutorial/clips/clip-20-compute-phonons.mp4)<br>**20 · Phonon bands & DOS** · `compute_phonons` · 1m02s |

### Act 7 — Disordered alloys

| | |
|---|---|
| [<img src="docs/media/thumbs/thumb-clip-22-list-sublattices.jpg" width="380">](docs/tutorial/clips/clip-22-list-sublattices.mp4)<br>**22 · Find the sublattices** · `list_sublattices` · 42s | [<img src="docs/media/thumbs/thumb-clip-23-generate-sqs.jpg" width="380">](docs/tutorial/clips/clip-23-generate-sqs.mp4)<br>**23 · Model a random alloy** · `generate_sqs` · 1m47s |

> **Clips 1–3** (`read_file`, `list_files`, `list_models`) and **clip 21** (`compute_neb`)
> are not yet recorded. All four tools are shipped and tested — see the
> [NEB results below](#what-it-produces) for real `compute_neb` output.

<!-- ─────────────────────────────────────────────────────────────────────────────
     INLINE PLAYERS (optional, 5-minute job — see docs/issues_solved/
     issue-github-readme-video-embeds.md for why it has to be done by hand)

     GitHub only plays <video> whose src is a github.com/user-attachments URL.
     To add true inline players for the four headline clips:
       1. Open this README in the github.com web editor (Edit button, pencil icon).
       2. Drag clip-14, clip-18, clip-20 and clip-23 into the editor one at a time.
       3. GitHub replaces each drop with a user-attachments URL — paste those below.
       4. Commit.
     Until then the thumbnails above work everywhere, so this is pure upside.

     <video src="PASTE_URL_FOR_CLIP_14" controls width="760"></video>
──────────────────────────────────────────────────────────────────────────── -->

---

## How it works

<p align="center">
  <img src="docs/media/figures/architecture.png" width="780" alt="Materia system architecture">
</p>

A single **native function-calling loop** — no planner/picker/executor graph, no regex
intent parsing, no JSON-forcing prompts. The model is handed all 23 tool schemas and
calls them directly, up to `MAX_TURNS=6` per user message.

```
user message
   │
   ▼
agent/graph.py ── SYSTEM_PROMPT + 23 JSON tool schemas
   │                    │
   │                    ├─ FallbackProvider: Gemini ──429──▶ Ollama (local)
   │                    │                      └─ multi-key pool rotates on rate limit
   ▼                    ▼
 tool call ──▶ tool_registry ──▶ pymatgen / ASE / phonopy / MACE / MatterSim
   │                                   │
   │                              instant tool ──▶ files written, active structure updated
   │                              heavy tool  ──▶ Celery job enqueued, job_id returned
   ▼
 SSE stream ──▶ React UI (tokens, tool status, file cards, job cards)
```

**Three design decisions worth defending in an interview:**

**1. The contract is the single source of truth.** Every tool's arguments are a Pydantic
model in `tools/contracts.py`. The LLM-facing JSON schemas are *derived* from those models,
and `graph.py` runs an **import-time drift guard** that refuses to boot if the registry and
the schemas disagree. This came from a real bug: four tools were executable but never
declared to the model, so it invented plausible-but-wrong arguments for them.

**2. Plan → confirm before anything multi-step.** A prompt needing ≥2 tools doesn't just
run. A tools-free planner proposes the sequence, the UI renders a plan card, and nothing
executes until the user clicks Confirm. Irreversible structure edits don't happen on a
model's guess.

**3. Free-tier by default, with a real fallback.** Gemini is the hosted provider; a
multi-key pool rotates on 429 and falls through to a local Ollama model when the hosted
path is exhausted. Users bring their own keys (any number per provider), stored
Fernet-encrypted at the field level.

<p align="center">
  <img src="docs/media/figures/agent-lifecycle.png" width="720" alt="Agent request lifecycle">
</p>

### The streaming protocol

Everything the UI shows arrives over one SSE stream from `/api/chat`:

```
data: {"type":"token","value":"..."}    text token
data: {"type":"status","value":"..."}   spinner label
data: [TOOL_START:<tool_name>]
data: [TOOL_END:<tool_name>:<status>]
data: [FILES:{...}]                     result card (job_id rides inside)
data: [PLAN:{...}]                      proposed plan → confirm gate
data: [NEED_API_KEY:<service>]
data: [SESSION:<session_id>]
data: [DONE]
```

---

## The 23 tools

| Group | Tools |
|---|---|
| **Search & session** | `search_materials` (MP · C2DB · OQMD) · `read_file` · `list_files` · `list_models` |
| **Symmetry & format** | `analyze_symmetry` · `convert_structure` |
| **Cell building** | `make_supercell` · `add_vacuum` · `make_slab` · `add_adsorbate` |
| **Defects** | `create_vacancy` · `create_substitution` · `create_interstitial` |
| **VASP inputs** | `generate_vasp_inputs` (DFT+U, POTCAR) · `generate_poscar` · `generate_kpoints` |
| **Simulations** *(async jobs)* | `optimize_structure` · `run_md_simulation` (NVE/NVT/NPT) · `compute_elastic_tensor` · `compute_phonons` · `compute_neb` |
| **Disordered alloys** | `list_sublattices` (Wyckoff) · `generate_sqs` |

<img src="docs/media/screenshots/08-tool-palette.png" width="100%" alt="Right-panel tool palette">

Six machine-learned potentials back every simulation: **MACE** (`mp-0b3`, `mpa-0`,
`omat-0`, `matpes-pbe-omat-ft`) and **MatterSim** (`v1.0.0-1M`, `v1.0.0-5M`), selectable
per run.

---

## Async job system

<p align="center">
  <img src="docs/media/figures/job-system.png" width="760" alt="Async job system architecture">
</p>

Phonons on a 48-atom supercell don't finish inside an HTTP request. Heavy tools return a
`job_id` immediately and run on a **Celery worker** backed by **Redis**, with state in
**Postgres** (SQLite fallback for local dev and the desktop build).

- **Phase-aware progress** — a NEB job reports *endpoint relax → image interpolation →
  climbing image*, not one bar that restarts three times.
- **A convergence report per job** — every heavy run writes `convergence_report.md`
  alongside its data, so results are auditable rather than just plotted.
- **JSONB-safe results** — every write passes through a sanitizer; this exists because
  MatterSim returns `float32`, which silently crashed job storage while MACE worked fine.

<img src="docs/media/screenshots/07-job-outputs.png" width="100%" alt="MD job output files">

---

## What it produces

Real output from real runs in this repository — not illustrations.

<table>
<tr>
<td width="50%"><img src="docs/media/results/md-nvt-800K.png" alt="MD energy and temperature traces"></td>
<td width="50%"><img src="docs/media/results/neb-mep.png" alt="NEB minimum energy path"></td>
</tr>
<tr>
<td><b>NVT molecular dynamics.</b> Potential energy and temperature against time with rolling means, auto-plotted at the end of every MD job.</td>
<td><b>NEB migration barrier.</b> Minimum-energy path with the saddle located at <b>0.413 eV</b>, plus a Hessian check on the transition state and a ready-to-run VASP NEB deck.</td>
</tr>
<tr>
<td><img src="docs/media/results/phonon-band-dos.png" alt="Phonon band structure and DOS"></td>
<td><img src="docs/media/results/relax-convergence.png" alt="Relaxation convergence"></td>
</tr>
<tr>
<td><b>Phonon band structure + DOS.</b> Finite-displacement phonons via phonopy, with seekpath choosing the high-symmetry path automatically.</td>
<td><b>Relaxation convergence.</b> Energy and max force per optimizer step against the 0.02 eV/Å target — so "it converged" is something you can check, not something you're told.</td>
</tr>
</table>

---

## Does it actually work? (validation)

Five validation tiers, all run, harnesses in `backend/scripts/validation/`, full results in
[`docs/validation_results/`](docs/validation_results/).

| Tier | What was measured | Result |
|---|---|---|
| **T1** | 6 ML potentials × 10 materials = **60 relaxations** vs Materials Project DFT | mean \|Δvolume\| **2.65 %**, mean \|Δbulk modulus\| **8.3 %**, all converged |
| **T2** | Every structure tool on real cells | **23/23 pass** (found and fixed a buried-adsorbate bug) |
| **T3** | Generated VASP decks checked against reference | **21/21 pass** |
| **T4** | Agent picks the right tool, 39 graded prompts | Gemini **100 %** tool selection (37/37) and **100 %** argument accuracy, 2.09 s mean latency |
| **T5** | 6 MLPs timed from 8 → 1024 atoms, **48 measurements** | near-linear scaling (MACE ~N^0.93, MatterSim ~N^0.85) vs DFT's O(N³); fastest ~9.8k atom-steps/s |

<table>
<tr>
<td width="50%"><img src="docs/media/figures/t1-volume-parity.png" alt="T1 volume parity plot"></td>
<td width="50%"><img src="docs/media/figures/t5-scaling.png" alt="T5 scaling plot"></td>
</tr>
<tr>
<td><b>T1 parity.</b> Relaxed volume against the MP DFT reference for all 60 runs.</td>
<td><b>T5 scaling.</b> Wall time against system size for all six potentials.</td>
</tr>
</table>

T4 also covers the offline path: a local **Ollama `qwen3:14b`** reaches **92 %** tool
selection. Getting there was instructive — it scored **0 %** at first, because Ollama
silently truncates a 23-tool payload at its default 4k context. Raising `num_ctx` to 16384
and disabling think-mode took it 0 % → 41 % → 92 %, and every fix stayed provider-scoped so
the shared system prompt never changed.

**Test net:** 22 backend unit tests (auth, capability gates, path safety, encryption,
config, health) + 4 frontend Vitest tests, `ruff` on `F,E9`, all wired into GitHub Actions.

---

## Stack

| Layer | Choices |
|---|---|
| **Backend** | FastAPI (async) · SQLAlchemy + Alembic · Postgres (`asyncpg` web / `psycopg2` worker) with SQLite fallback · Celery + Redis · JWT auth + Google sign-in · Fernet field encryption · ~17.2k lines of Python |
| **Agent** | Native function calling · pluggable `LLMProvider` (Gemini → Ollama) · multi-key pool with 429 rotation · ~10.6k-token tool payload |
| **Science** | pymatgen · ASE · phonopy + seekpath · mp-api · MACE (`mace-torch`) · MatterSim · CPU-only torch |
| **Frontend** | React 19 + Vite · streaming SSE client · 3Dmol.js viewer with client-side coordination polyhedra · hand-built landing and auth pages · no router, no state library · ~11k lines |
| **Desktop** | Electron shell + PyInstaller-frozen backend, jobs run inline, first-run model downloader |
| **Deploy** | Docker Compose: `postgres` · `redis` · `api` · `worker` · `caddy` (auto-HTTPS) · running on an Oracle A1 ARM instance (4 OCPU / 24 GB) |

---

## Run it yourself

```bash
git clone https://github.com/Akhillavudya/Materia-Production.git
cd Materia-Production
cp .env.template .env        # fill JWT_SECRET_KEY, FIELD_ENCRYPTION_KEY, POSTGRES_PASSWORD
docker compose up -d --build
```

Then open <http://localhost> and sign up with the invite code from your `.env`. Add a free
Gemini API key in Settings — Materia is **bring-your-own-key**, so no provider credentials
ship with the app.

<table>
<tr>
<td width="50%"><img src="docs/media/screenshots/19-signin.png" alt="Materia sign-in screen"></td>
<td width="50%"><img src="docs/media/screenshots/20-signup.png" alt="Materia account creation screen with invite code"></td>
</tr>
<tr>
<td><b>Sign in.</b> Email and password, or Google via a GIS ID token verified server-side before a JWT is issued.</td>
<td><b>Register.</b> Signup is invite-gated by configuration (<code>SIGNUP_MODE=invite</code>) and flips to open with one environment variable — no code change, no redeploy of the image.</td>
</tr>
</table>

<details>
<summary><b>Local development without Docker</b></summary>

```bash
# backend — SQLite + inline jobs, no Postgres or Redis needed
cd backend
pip install -r requirements.txt
DATABASE_URL= uvicorn app.main:app --reload

# frontend
cd frontend
npm install && npm run dev
```

Signup requires a password of at least 8 characters. Licensed VASP POTCAR files are never
baked into the image — they are mounted at runtime via `PMG_VASP_PSP_DIR`.

</details>

<details>
<summary><b>Running the tests</b></summary>

```bash
cd backend  && pip install -r requirements-test.txt && pytest
cd frontend && npm test
ruff check backend --select F,E9
```

</details>

---

## Repo map

```
backend/app/
  agent/         native function-calling loop, providers, tool schemas + registry
  tools/         contracts.py (single source of truth) + 23 tool implementations
  services/      search/ (MP, C2DB, OQMD) · vasp/ · simulation/ · structure/ · storage/
  jobs/          Celery queue, runners, worker, progress, result store
  api/           thin HTTP layer: auth, chat, keys, upload, files, jobs, models, health
  database/      SQLAlchemy models + Alembic migrations
frontend/src/
  api/           HTTP client + SSE parser
  features/      chat · files · sessions · viewer · settings · models · auth · landing
desktop/         Electron shell + PyInstaller backend
docs/
  tutorial/      19 clips, shooting script, standalone HTML gallery
  validation_results/   T1–T5 data, reports and plots
  issues_solved/        postmortems: symptom → root cause → fix → verification
paper/           manuscript, figures and tables (in preparation)
```

---

## Who it's for

<p align="center">
  <img src="docs/media/screenshots/00b-landing-audience.png" width="900" alt="Built for serious researchers — academics, industries, materials engineers">
</p>

---

## Status

Materia was built solo during a three-month on-site research internship and is the subject
of a first-author paper in preparation. The deployment is currently invite-gated while the
manuscript is under review; signup opens publicly afterwards.

A standalone HTML gallery of all 19 clips lives at `docs/tutorial/clips/index.html` — open
it locally, or publish it with GitHub Pages (Settings → Pages → `main` / `/docs`) to get a
link where every clip plays in the browser with no download.

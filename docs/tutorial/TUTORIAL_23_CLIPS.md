# Materia — 23-Tool Video Tutorial Script

**One material for the whole series:** the **12-atom conventional LiCoO2 cell**
returned by `search_materials` in Clip 4 — Li3 Co3 O6, space group **R-3m (#166)**,
a = b = 2.8113 Å, c = 13.9095 Å, γ = 120°, 3 formula units (primitive cell = 4 atoms).
Save it as `LiCoO2_conv.vasp`; it is the **base cell for every clip**.

Why this material works: it is the classic layered Li-ion **cathode**, so every tool maps
onto a real research question — delithiation (vacancy), Ni-doping (substitution), Li
migration barrier (NEB), (001) surface chemistry (slab + adsorbate), Co needing DFT+U
(VASP inputs), Li/Ni disorder (SQS). At 12 atoms even phonons and SQS finish fast.

---

## Recording rules (apply to every clip)

1. **Reset the active structure before every clip.** Upload `LiCoO2_conv.vasp` (Upload
   row, top of the right panel), or ask: *Read the uploaded LiCoO2 POSCAR and make it the
   active structure.* Most tools **overwrite the active POSCAR**, so without a reset each
   clip inherits the previous clip's output — that is how Clip 6 run twice turned 2×2×1
   into 4×4×1. Check the `active:` label reads 12 atoms before you hit record.
2. **Never start a clip from a supercell or slab.** Clips 18 and 21 build their own
   supercell as step 1; the rest are written for the 12-atom cell.
3. **Prompts are single-action on purpose.** A prompt that needs ≥2 tools triggers the
   **plan card** (Confirm / Cancel). Clips 1–23 are single-tool except where noted
   ("plan card appears" — show the Confirm click).
4. **Two takes per tool:** (a) chat prompt, (b) the same run from the right-panel
   **Run a tool** card. 17 of the 23 tools have a manual card; the other 6 are chat-only
   (marked *chat-only*).
5. **Clip length:** 40–90 s. For background jobs, cut to the finished job card + result
   files rather than waiting in real time.
6. **End every clip on the result**: the new structure in the viewer, or the generated
   files in the right panel.

### What must be active before each clip

| Clips | Active structure before you hit record |
|-------|----------------------------------------|
| 1, 2 | the uploaded file itself (Clip 1 is the upload) |
| 3, 4 | nothing — neither tool needs a structure |
| 5–17, 19, 20, 22, 23 | **12-atom `LiCoO2_conv.vasp`** |
| 18, 21 | **12-atom `LiCoO2_conv.vasp`** — the plan card builds the 2×2×1 supercell itself |
| closing clip | **12-atom `LiCoO2_conv.vasp`** |

In other words: **every structure clip starts from the same 12-atom cell.** Never start
from a supercell, a slab, a defected cell or an SQS result — each tool overwrites the
active POSCAR, so an un-reset session silently compounds the previous clip's edit.

---

# ACT 1 — Session, files and models (clips 1–4)

## Clip 1 — “Upload & Read Your Structure”
**Tool:** `read_file`
**Start from:** an **empty session**. This clip *is* the upload — drop in the CIF you exported in Clip 7.
**Chat prompt**
```
Read the uploaded structure file and tell me what this material is.
```
**Manual:** *chat-only* (uploading via the Upload row does the same thing).
**Show:** drag-drop of the CIF → agent reply naming LiCoO2, 12 atoms, lattice.
**Description:**
> Every Materia session starts with a structure. `read_file` parses an uploaded
> POSCAR/CONTCAR/CIF/XYZ, makes it the session's **active structure**, and reports the
> formula, atom count and lattice. Everything else in this tutorial — defects, slabs,
> VASP decks, simulations — chains off this one file.

## Clip 2 — “See Everything in the Session”
**Tool:** `list_files`
**Start from:** the session left over from Clip 1 (one uploaded file in it).
**Chat prompt**
```
What files do I have in this session?
```
**Manual:** *chat-only* (the right panel's file list is the visual equivalent).
**Show:** run clip 1 first so there is something to list; then the file table.
**Description:**
> `list_files` is the session inventory: every uploaded and generated file with its type,
> upload time and a one-line description. Use it when a session has grown long and you
> need to know which POSCAR is currently active.

## Clip 3 — “Pick Your ML Potential”
**Tool:** `list_models`
**Start from:** anything — `list_models` needs no structure. An empty session is fine.
**Chat prompt**
```
Which machine-learned potential models can I use?
```
**Manual:** *chat-only* (the same list feeds the **Model** dropdown on every heavy card).
**Show:** the MACE + MatterSim list, and the default highlighted.
**Description:**
> All fast simulations in Materia run on machine-learned interatomic potentials.
> `list_models` shows the installed MACE and MatterSim checkpoints and which one is the
> default — this is the model you pick for relaxation, MD, elastic, phonon, SQS and NEB.

## Clip 4 — “Search the Materials Databases”
**Tool:** `search_materials`
**Start from:** an **empty session** — no structure needed, the search creates one.
**Chat prompt**
```
Search the Materials Project for LiCoO2 and show me the matches.
```
**Manual:** *chat-only*.
**Show:** result cards with material ids; point out that an id can be used instead of an
uploaded file.
**Description:**
> `search_materials` queries Materials Project, C2DB and OQMD by formula, elements or
> property filters. It is the alternative entry point to uploading a file: pick a
> `material_id` from the results and feed it straight into POSCAR/VASP generation.
> Comparing the database LiCoO2 with our own 12-atom cell is a good sanity check.

---

# ACT 2 — Inspect and reshape the cell (clips 5–7)

## Clip 5 — “Find the Space Group”
**Tool:** `analyze_symmetry`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
What is the space group of this structure? Also save the primitive cell.
```
**Manual:** *chat-only*.
**Show:** R-3m (#166), point group, crystal system, then 12 atoms → **4-atom primitive**.
**Description:**
> `analyze_symmetry` reports space group, point group, crystal system and the
> primitive/conventional site counts, and can save the standard cell as the new active
> structure. Our 12-atom conventional cell collapses to a 4-atom rhombohedral primitive
> cell — the same physics, 3× cheaper, which is exactly what you want before a phonon run.

## Clip 6 — “Build a Supercell”
**Tool:** `make_supercell`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first. Run it **once**; running it twice gives 4×4×1, not 2×2×1.
**Chat prompt**
```
Make a 2x2x1 supercell of this structure.
```
**Manual:** **Supercell** card → Scaling `2 2 1` → Run.
**Show:** 12 → 48 atoms in the viewer; mention `2` (uniform), `2 2 1` (per-axis) and the
9-number matrix form.
**Description:**
> `make_supercell` replicates the cell and saves the result as the active POSCAR, so it
> chains directly into defects, MD or VASP. Scaling accepts a single factor, three
> per-axis factors, or a full 3×3 matrix for non-diagonal cells such as √3×√3. Supercells
> are how you make a defect *dilute* — an isolated vacancy needs room around it.

## Clip 7 — “Export to CIF”
**Tool:** `convert_structure`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first. If you shot this straight after Clip 6 you converted the *supercell* — reset and re-shoot.
**Chat prompt**
```
Convert this structure to CIF.
```
**Manual:** **Convert Format** card → Format `cif` → Run.
**Show:** the new `.cif` in the file panel; open it in the inline viewer.
**Description:**
> `convert_structure` writes the current structure in another format — POSCAR, CIF, XYZ,
> CSSR or JSON — without touching the active structure. This is the export step: CIF for
> VESTA and journals, XYZ for visualisation and ML tooling.

---

# ACT 3 — Point defects (clips 8–10)

## Clip 8 — “Make Lithium Vacancies”
**Tool:** `create_vacancy`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Remove 1 Li atom to create a lithium vacancy.
```
**Manual:** **Vacancy** card → Element `Li`, How many `1` → Run.
**Show:** 12 → 11 atoms; formula becomes Li2Co3O6 (Li0.67CoO2).
**Description:**
> `create_vacancy` deletes atoms of a chosen element — a number, or `all`. For a cathode
> this *is* charging: pulling 1 of 3 Li out of LiCoO2 gives Li0.67CoO2. The tool edits the
> current cell, and this 12-atom cell only holds 3 Li, so the defect is *concentrated* —
> run `make_supercell` first when you want an isolated, dilute vacancy.

## Clip 9 — “Dope Cobalt with Nickel”
**Tool:** `create_substitution`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Replace 1 Co atom with Ni.
```
**Manual:** **Substitution** card → From `Co`, To `Ni`, How many `1` → Run.
**Show:** composition change Li3Co2NiO6; new element colour in the viewer.
**Description:**
> `create_substitution` swaps one element for another on the existing sites. Replacing one
> of the three Co with Ni (33 %) turns LiCoO2 into the doped chemistry behind real NMC/NCA
> cathodes — the fastest way to screen a dopant before spending DFT time on it.

## Clip 10 — “Add an Interstitial Atom”
**Tool:** `create_interstitial`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Insert 1 Li interstitial into this structure.
```
**Manual:** **Interstitial** card → Insert element `Li`, How many `1` → Run.
**Show:** 12 → 13 atoms; the extra Li sitting in a Voronoi void.
**Description:**
> `create_interstitial` finds Voronoi interstitial sites and inserts atoms there — the
> over-stoichiometric partner to a vacancy. Interstitials matter for Li insertion,
> hydrogen storage and self-diffusion; combine with `generate_vasp_inputs(charge=…)` to
> make the defect charged.

---

# ACT 4 — Surfaces (clips 11–13)

## Clip 11 — “Cut a (001) Surface”
**Tool:** `make_slab`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Cut a (0 0 1) slab from this structure, 2 layers thick.
```
**Manual:** **Make Slab** card → Miller `0 0 1`, Layers `2`, Min vacuum `15` → Run.
**Show:** the 8-atom (001) surface with vacuum; this cell has **2 distinct (001)
terminations**, so re-run with `shift` to expose the other one.
**Description:**
> `make_slab` cuts a surface along any Miller index. `layers` counts **complete
> structural repeat units**, not atomic planes, so stoichiometry stays intact — 2 layers
> of LiCoO2 means 2 full Li–O–Co–O stacks. Vacuum is already included, and `shift`
> selects which termination you expose.

## Clip 12 — “Set the Vacuum Gap”
**Tool:** `add_vacuum`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Set the vacuum along c to exactly 20 Å, centred.
```
**Manual:** **Add Vacuum** card → Axis `c`, Thickness `20`, Side `both` → Run.
**Show:** the c lattice parameter growing; slab centred in the box.
**Description:**
> `add_vacuum` sets the vacuum gap along an axis to an **exact** thickness, regardless of
> what padding already exists, and can place it centred, on top or below. Use it for 2D
> layers, isolated molecules, or to converge a surface calculation against vacuum size.
> Do not stack it on a `make_slab` result — slabs already carry their own vacuum.

## Clip 13 — “Put a Molecule on the Surface”
**Tool:** `add_adsorbate`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Adsorb H2O on the (0 0 1) surface of this structure, 2 layers thick, 2 Å above an ontop site.
```
**Manual:** **Add Adsorbate** card → Molecule `H2O`, Site `ontop`, Distance `2.0`,
Relax unchecked → Run.
**Show:** the water molecule landing on the slab; mention the `relax` checkbox
(AdsorbML-style job that searches sites and returns the lowest adsorption energy).
**Description:**
> `add_adsorbate` places a molecule on a surface. Given a bulk input it cuts the slab for
> you, then puts the molecule on a symmetry-reduced site — or on a specific atom index
> you name. Instant mode is geometric placement for a quick look; ticking **Relax** runs
> an AdsorbML-style background search that relaxes many placements with an ML potential
> and returns the most stable one. Surface water on a cathode is a real degradation
> question.

---

# ACT 5 — VASP input generation (clips 14–16)

## Clip 14 — “Full VASP Deck with DFT+U”
**Tool:** `generate_vasp_inputs`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Generate VASP relaxation inputs for this structure with DFT+U.
```
**Manual:** **VASP Inputs** card → Task `relaxation`, Functional `pbe`, DFT+U ✓ → Run.
**Show:** POSCAR + INCAR + KPOINTS (+ POTCAR) appearing; open the INCAR and point at
LDAU / LDAUU on Co.
**Description:**
> `generate_vasp_inputs` writes a complete, physically sensible VASP input set. Pick a
> task — static, relaxation, band, DOS, AIMD, elastic, DFPT phonon, dielectric, Bader,
> ELF, work function — then stack modifiers on top: functional (PBE/HSE06/SCAN), vdW,
> spin-orbit, dipole correction, solvent, charge, and Hubbard U. LiCoO2 is the textbook
> case for +U: plain PBE badly under-describes the localised Co 3d states.

## Clip 15 — “Just the POSCAR”
**Tool:** `generate_poscar`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Give me just the POSCAR for this structure.
```
**Manual:** **Generate POSCAR** card → Run.
**Show:** the single POSCAR file, opened inline.
**Description:**
> `generate_poscar` writes only the structure file — no INCAR, KPOINTS or POTCAR. Use it
> when you already have a workflow and only need the geometry, or to convert a database
> hit into a clean POSCAR.

## Clip 16 — “Choose Your K-Mesh”
**Tool:** `generate_kpoints`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Write a KPOINTS file with an exact 9 9 2 gamma-centred mesh.
```
**Manual:** **Generate KPOINTS** card → Exact mesh `9 9 2`, Γ-centered ✓ → Run.
**Show:** the KPOINTS file; then re-run with Accuracy `High` to contrast density-based
generation.
**Description:**
> `generate_kpoints` writes the k-mesh alone. Either choose a density — Low (1000 kppa),
> Medium (3000), High (5000) or a custom value — and let it derive the grid from the cell,
> or pass an exact mesh when a convergence study demands one. Note the anisotropy: with
> a = 2.81 Å and c = 13.91 Å, `9 9 2` samples all three axes evenly in reciprocal space.

---

# ACT 6 — Machine-learning simulations (clips 17–21)

> These five are **background jobs**: the chat returns a `job_id` immediately and the
> Jobs panel tracks progress. Record the launch, then cut to the finished job.

## Clip 17 — “Relax It with MACE”
**Tool:** `optimize_structure`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Relax this structure with MACE.
```
**Manual:** **Optimize** card → Model `mace…`, fmax `0.02`, Optimizer `FIRE` → Run.
**Show:** job card → running → done; the relaxed CONTCAR and the energy/force trace.
**Description:**
> `optimize_structure` runs an ASE geometry relaxation on a machine-learned potential —
> seconds to minutes instead of DFT hours. Always relax before phonons, elastic or NEB:
> those properties are derivatives of the energy surface and are meaningless at a
> structure that still has residual forces on it.

## Clip 18 — “Heat It to 800 K”
**Tool:** `run_md_simulation`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first. The plan builds the 2×2×1 supercell itself.
**Chat prompt**
```
Make a 2x2x1 supercell, then run NVT molecular dynamics at 800 K for 500 steps.
```
*(two tools → the **plan card** appears; show the Confirm click)*
**Manual:** run the **Supercell** card (`2 2 1`) first, then **Molecular Dynamics** →
Ensemble `nvt`, Thermostat `langevin`, Temp `800`, Steps `500`, Δt `1.0` → Run.
**Show:** the trajectory and the temperature/energy curves; mention NVE and NPT.
**Description:**
> `run_md_simulation` does finite-temperature dynamics (NVT, NPT or NVE) with an ML
> potential. At 800 K you can watch Li hop between sites — the microscopic origin of the
> ionic conductivity that makes this material a cathode. Supercell first: 12 atoms is too
> cramped for a hop to look like anything. Keep the step count small for a demo;
> production runs are tens of thousands of steps.

## Clip 19 — “Measure the Elastic Moduli”
**Tool:** `compute_elastic_tensor`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Compute the elastic tensor of this structure.
```
**Manual:** **Elastic Tensor** card → Model default, fmax `0.01` → Run.
**Show:** the 6×6 C_ij matrix plus bulk, shear and Young's moduli and Poisson ratio.
**Description:**
> `compute_elastic_tensor` strains the cell in every symmetry-required direction, fits
> the stress response and reports the full elastic tensor with derived moduli. For a
> layered oxide the anisotropy is the story: stiff in-plane Co–O bonding, soft across the
> Li interlayer gap — which is why these cathodes crack on cycling.

## Clip 20 — “Phonon Bands & DOS”
**Tool:** `compute_phonons`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Compute the phonon band structure and DOS using a 3 3 1 supercell.
```
**Manual:** **Phonons** card → Supercell `3 3 1`, Disp `0.01`, Mesh `20` → Run.
**Show:** the phonon bands + DOS plot; check for imaginary (negative) branches.
**Description:**
> `compute_phonons` uses finite displacements through phonopy on an ML potential to get
> the phonon band structure and DOS. Two practical notes: **relax first**, and **state the
> supercell** — 3×3×1 gives an 8.4 Å in-plane cutoff over 108 atoms, while the default
> 3×3×3 would pointlessly repeat an already-long 13.9 Å c-axis (324 atoms). Imaginary
> modes mean the structure is dynamically unstable, not that the run failed.

## Clip 21 — “The Li Migration Barrier”
**Tool:** `compute_neb`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first. The plan builds the 2×2×1 supercell itself.
**Chat prompt**
```
Make a 2x2x1 supercell, then compute the Li migration barrier with NEB.
```
*(two tools → the **plan card** appears)*
**Manual:** **Supercell** card (`2 2 1`) first, then **NEB** → endpoints from `element`,
Migrating element `Li`,
Images `8`, Climbing image ✓, Confirm saddle ✓ → Run.
**Show:** the energy profile with the barrier in eV, the `neb_path.xyz` animation, and
the VASP decks zip.
**Description:**
> `compute_neb` measures the energy barrier an ion crosses to hop between sites. Name the
> migrating element and it builds the vacancy-mediated endpoints itself, relaxes them,
> finds the minimum-energy path with a climbing image, and confirms the saddle with a
> Hessian. Supercell first — a vacancy in the 12-atom cell is a 33 % Li deficiency and the
> barrier would be physically wrong. This number decides how fast the battery can charge.
> You can also supply your own start and end structures instead.

---

# ACT 7 — Random alloys (clips 22–23)

## Clip 22 — “Find the Sublattices”
**Tool:** `list_sublattices`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
List the sublattices of this structure.
```
**Manual:** the **Detect sublattices** button on the SQS card.
**Show:** the Li, Co and O Wyckoff sites with their multiplicities.
**Description:**
> `list_sublattices` breaks a structure into its symmetry-distinct Wyckoff sites and shows
> which element occupies each. It is the step you run *before* SQS: you cannot ask for a
> random alloy until you know which site you are randomising. LiCoO2 gives three —
> Li, Co and O.

## Clip 23 — “Model a Random Alloy”
**Tool:** `generate_sqs`
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Generate an SQS with 50% Ni on the Co sublattice, 2x2x1 supercell.
```
**Manual:** **SQS** card → Sublattice composition `Co=Co0.5,Ni0.5`, Supercell `2 2 1`,
Relax ✓, Budget `600` → Run.
**Show:** the mcsqs search progress, then the relaxed disordered LiCo0.5Ni0.5O2 cell.
**Description:**
> `generate_sqs` builds a Special Quasi-random Structure with ATAT mcsqs: a small
> periodic cell whose correlation functions mimic a truly random alloy, so you can model
> disorder with one DFT calculation instead of thousands. Starting from an ordinary
> ordered structure, you just declare the target composition per sublattice
> (`Co=Co0.5,Ni0.5`), and the result is relaxed with an ML potential — 2×2×1 keeps it at
> 48 atoms. This is how you get a realistic Li(Co,Ni)O2 model.

---

## Optional closing clip — “One Prompt, Three Tools”
**Shows:** the multi-tool plan gate (recommended)
**Start from:** 12-atom `LiCoO2_conv.vasp` — reset the active structure first.
**Chat prompt**
```
Take this structure, remove 1 Li, substitute 1 Co with Ni, and generate VASP relaxation inputs with DFT+U.
```
**Show:** the **plan card** listing the three tool calls → **Confirm** → the chained run,
ending on the final structure and the VASP files.
**Description:**
> Materia does not run multi-step work blindly. Any request needing two or more tools is
> first proposed as a **plan** you approve or cancel, then executed as one chain — each
> tool handing its structure to the next. This clip is the whole tutorial in one prompt:
> defect, dopant and DFT deck for a Ni-doped, partially delithiated LiCoO2 cathode.

---

## Cheat sheet — 23 prompts, copy-paste order

| # | Clip title | Tool | Prompt |
|---|------------|------|--------|
| 1 | Upload & Read Your Structure | read_file | Read the uploaded LiCoO2 POSCAR and tell me what this material is. |
| 2 | See Everything in the Session | list_files | What files do I have in this session? |
| 3 | Pick Your ML Potential | list_models | Which machine-learned potential models can I use? |
| 4 | Search the Materials Databases | search_materials | Search the Materials Project for LiCoO2 and show me the matches. |
| 5 | Find the Space Group | analyze_symmetry | What is the space group of this structure? Also save the primitive cell. |
| 6 | Build a Supercell | make_supercell | Make a 2x2x1 supercell of this structure. |
| 7 | Export to CIF | convert_structure | Convert this structure to CIF. |
| 8 | Make a Lithium Vacancy | create_vacancy | Remove 1 Li atom to create a lithium vacancy. |
| 9 | Dope Cobalt with Nickel | create_substitution | Replace 1 Co atom with Ni. |
| 10 | Add an Interstitial Atom | create_interstitial | Insert 1 Li interstitial into this structure. |
| 11 | Cut a (001) Surface | make_slab | Cut a (0 0 1) slab from this structure, 2 layers thick. |
| 12 | Set the Vacuum Gap | add_vacuum | Set the vacuum along c to exactly 20 Å, centred. |
| 13 | Put a Molecule on the Surface | add_adsorbate | Adsorb H2O on the (0 0 1) surface of this structure, 2 layers thick, 2 Å above an ontop site. |
| 14 | Full VASP Deck with DFT+U | generate_vasp_inputs | Generate VASP relaxation inputs for this structure with DFT+U. |
| 15 | Just the POSCAR | generate_poscar | Give me just the POSCAR for this structure. |
| 16 | Choose Your K-Mesh | generate_kpoints | Write a KPOINTS file with an exact 9 9 2 gamma-centred mesh. |
| 17 | Relax It with MACE | optimize_structure | Relax this structure with MACE. |
| 18 | Heat It to 800 K | run_md_simulation | Make a 2x2x1 supercell, then run NVT molecular dynamics at 800 K for 500 steps. |
| 19 | Measure the Elastic Moduli | compute_elastic_tensor | Compute the elastic tensor of this structure. |
| 20 | Phonon Bands & DOS | compute_phonons | Compute the phonon band structure and DOS using a 3 3 1 supercell. |
| 21 | The Li Migration Barrier | compute_neb | Make a 2x2x1 supercell, then compute the Li migration barrier with NEB. |
| 22 | Find the Sublattices | list_sublattices | List the sublattices of this structure. |
| 23 | Model a Random Alloy | generate_sqs | Generate an SQS with 50% Ni on the Co sublattice, 2x2x1 supercell. |
| — | One Prompt, Three Tools | (plan gate) | Take this structure, remove 1 Li, substitute 1 Co with Ni, and generate VASP relaxation inputs with DFT+U. |

**Chat-only (no manual card):** read_file, list_files, list_models, search_materials,
analyze_symmetry, list_sublattices (Detect-sublattices button on the SQS card).

**Shooting order note:** clips 4–7 were shot first. Record clips 1–3 last, uploading the
CIF exported in Clip 7 — the series then closes the loop: search → edit → export →
re-import.

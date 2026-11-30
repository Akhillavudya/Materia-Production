# Materia — tutorial clips

Nineteen screen-recorded clips, one per tool, cut from a single 21m 49s session
recorded 2026-08-23. Every clip starts from the 12-atom conventional LiCoO2 cell
(`LiCoO2_conv.vasp`, R-3m #166, a = 2.8113 Å, c = 13.9095 Å) unless noted.

**Not yet recorded:** clips 1–3 (`read_file`, `list_files`, `list_models`) and
clip 21 (`compute_neb`). Shoot clips 1–3 last, uploading the CIF exported in Clip 7.

> **Why thumbnails and not players?** GitHub strips `<video>` tags whose `src` is a
> repository path, so an inline player here would render empty. Clicking a thumbnail
> opens the mp4 in GitHub's own viewer, which plays it. For true inline playback see
> [`docs/issues_solved/issue-github-readme-video-embeds.md`](../../issues_solved/issue-github-readme-video-embeds.md).

Full shooting script with prompts and manual-card values: [`../TUTORIAL_23_CLIPS.md`](../TUTORIAL_23_CLIPS.md)

## Index

| # | Clip | Tool | Length | File |
|---|------|------|--------|------|
| 4 | Search the Materials Databases | `search_materials` | 12s | [clip-04-search-materials.mp4](clip-04-search-materials.mp4) |
| 5 | Find the Space Group | `analyze_symmetry` | 13s | [clip-05-analyze-symmetry.mp4](clip-05-analyze-symmetry.mp4) |
| 6 | Build a Supercell | `make_supercell` | 37s | [clip-06-make-supercell.mp4](clip-06-make-supercell.mp4) |
| 7 | Export to CIF | `convert_structure` | 33s | [clip-07-convert-structure.mp4](clip-07-convert-structure.mp4) |
| 8 | Make Lithium Vacancies | `create_vacancy` | 1m 02s | [clip-08-create-vacancy.mp4](clip-08-create-vacancy.mp4) |
| 9 | Dope Cobalt with Nickel | `create_substitution` | 47s | [clip-09-create-substitution.mp4](clip-09-create-substitution.mp4) |
| 10 | Add an Interstitial Atom | `create_interstitial` | 35s | [clip-10-create-interstitial.mp4](clip-10-create-interstitial.mp4) |
| 11 | Cut a (001) Surface | `make_slab` | 48s | [clip-11-make-slab.mp4](clip-11-make-slab.mp4) |
| 12 | Set the Vacuum Gap | `add_vacuum` | 43s | [clip-12-add-vacuum.mp4](clip-12-add-vacuum.mp4) |
| 13 | Put a Molecule on the Surface | `add_adsorbate` | 1m 03s | [clip-13-add-adsorbate.mp4](clip-13-add-adsorbate.mp4) |
| 14 | Full VASP Deck with DFT+U | `generate_vasp_inputs` | 1m 05s | [clip-14-generate-vasp-inputs.mp4](clip-14-generate-vasp-inputs.mp4) |
| 15 | Just the POSCAR | `generate_poscar` | 24s | [clip-15-generate-poscar.mp4](clip-15-generate-poscar.mp4) |
| 16 | Choose Your K-Mesh | `generate_kpoints` | 33s | [clip-16-generate-kpoints.mp4](clip-16-generate-kpoints.mp4) |
| 17 | Relax It with MACE | `optimize_structure` | 1m 39s | [clip-17-optimize-structure.mp4](clip-17-optimize-structure.mp4) |
| 18 | Heat It to 800 K | `run_md_simulation` | 1m 36s | [clip-18-run-md-simulation.mp4](clip-18-run-md-simulation.mp4) |
| 19 | Measure the Elastic Moduli | `compute_elastic_tensor` | 1m 13s | [clip-19-compute-elastic-tensor.mp4](clip-19-compute-elastic-tensor.mp4) |
| 20 | Phonon Bands & DOS | `compute_phonons` | 1m 02s | [clip-20-compute-phonons.mp4](clip-20-compute-phonons.mp4) |
| 22 | Find the Sublattices | `list_sublattices` | 42s | [clip-22-list-sublattices.mp4](clip-22-list-sublattices.mp4) |
| 23 | Model a Random Alloy | `generate_sqs` | 1m 47s | [clip-23-generate-sqs.mp4](clip-23-generate-sqs.mp4) |

**19 clips · 16m 34s total · 28.5 MB**

---

# ACT 1 — Get a structure in

## Clip 4 — Search the Materials Databases

[<img src="../../media/thumbs/thumb-clip-04-search-materials.jpg" width="640" alt="Play clip-04-search-materials.mp4">](clip-04-search-materials.mp4)

▶ Play on GitHub · [clip-04-search-materials.mp4](clip-04-search-materials.mp4)

**Tool:** `search_materials` · **Length:** 12s · **Source:** 0:00–0:12

`search_materials` queries Materials Project, C2DB and OQMD by formula, elements or property filters. It is the alternative entry point to uploading a file: pick a `material_id` from the results and feed it straight into POSCAR/VASP generation. Comparing the database LiCoO2 with our uploaded CONTCAR is a good sanity check.

---

# ACT 2 — Inspect and reshape the cell

## Clip 5 — Find the Space Group

[<img src="../../media/thumbs/thumb-clip-05-analyze-symmetry.jpg" width="640" alt="Play clip-05-analyze-symmetry.mp4">](clip-05-analyze-symmetry.mp4)

▶ Play on GitHub · [clip-05-analyze-symmetry.mp4](clip-05-analyze-symmetry.mp4)

**Tool:** `analyze_symmetry` · **Length:** 13s · **Source:** 0:54–1:07

`analyze_symmetry` reports space group, point group, crystal system and the primitive/conventional site counts, and can save the standard cell as the new active structure. Our 48-atom CONTCAR collapses to a 4-atom rhombohedral primitive cell — the same physics, 12× cheaper, which is exactly what you want before a phonon run.

---

## Clip 6 — Build a Supercell

[<img src="../../media/thumbs/thumb-clip-06-make-supercell.jpg" width="640" alt="Play clip-06-make-supercell.mp4">](clip-06-make-supercell.mp4)

▶ Play on GitHub · [clip-06-make-supercell.mp4](clip-06-make-supercell.mp4)

**Tool:** `make_supercell` · **Length:** 37s · **Source:** 1:12–1:49

`make_supercell` replicates the cell and saves the result as the active POSCAR, so it chains directly into defects, MD or VASP. Scaling accepts a single factor, three per-axis factors, or a full 3×3 matrix for non-diagonal cells such as √3×√3. Supercells are how you make a defect *dilute* — an isolated vacancy needs room around it.

---

## Clip 7 — Export to CIF

[<img src="../../media/thumbs/thumb-clip-07-convert-structure.jpg" width="640" alt="Play clip-07-convert-structure.mp4">](clip-07-convert-structure.mp4)

▶ Play on GitHub · [clip-07-convert-structure.mp4](clip-07-convert-structure.mp4)

**Tool:** `convert_structure` · **Length:** 33s · **Source:** 2:35–3:08

`convert_structure` writes the current structure in another format — POSCAR, CIF, XYZ, CSSR or JSON — without touching the active structure. This is the export step: CIF for VESTA and journals, XYZ for visualisation and ML tooling.

---

# ACT 3 — Defect engineering

## Clip 8 — Make Lithium Vacancies

[<img src="../../media/thumbs/thumb-clip-08-create-vacancy.jpg" width="640" alt="Play clip-08-create-vacancy.mp4">](clip-08-create-vacancy.mp4)

▶ Play on GitHub · [clip-08-create-vacancy.mp4](clip-08-create-vacancy.mp4)

**Tool:** `create_vacancy` · **Length:** 1m 02s · **Source:** 3:13–4:15

`create_vacancy` deletes atoms of a chosen element — a number, or `all`. For a cathode this *is* charging: pulling 1 of 3 Li out of LiCoO2 gives Li0.67CoO2. The tool edits the current cell, and this 12-atom cell only holds 3 Li, so the defect is *concentrated* — run `make_supercell` first when you want an isolated, dilute vacancy.

---

## Clip 9 — Dope Cobalt with Nickel

[<img src="../../media/thumbs/thumb-clip-09-create-substitution.jpg" width="640" alt="Play clip-09-create-substitution.mp4">](clip-09-create-substitution.mp4)

▶ Play on GitHub · [clip-09-create-substitution.mp4](clip-09-create-substitution.mp4)

**Tool:** `create_substitution` · **Length:** 47s · **Source:** 4:22–5:09

`create_substitution` swaps one element for another on the existing sites. Replacing one of the three Co with Ni (33 %) turns LiCoO2 into the doped chemistry behind real NMC/NCA cathodes — the fastest way to screen a dopant before spending DFT time on it.

---

## Clip 10 — Add an Interstitial Atom

[<img src="../../media/thumbs/thumb-clip-10-create-interstitial.jpg" width="640" alt="Play clip-10-create-interstitial.mp4">](clip-10-create-interstitial.mp4)

▶ Play on GitHub · [clip-10-create-interstitial.mp4](clip-10-create-interstitial.mp4)

**Tool:** `create_interstitial` · **Length:** 35s · **Source:** 5:15–5:50

`create_interstitial` finds Voronoi interstitial sites and inserts atoms there — the over-stoichiometric partner to a vacancy. Interstitials matter for Li insertion, hydrogen storage and self-diffusion; combine with `generate_vasp_inputs(charge=…)` to make the defect charged.

---

# ACT 4 — Surfaces and adsorption

## Clip 11 — Cut a (001) Surface

[<img src="../../media/thumbs/thumb-clip-11-make-slab.jpg" width="640" alt="Play clip-11-make-slab.mp4">](clip-11-make-slab.mp4)

▶ Play on GitHub · [clip-11-make-slab.mp4](clip-11-make-slab.mp4)

**Tool:** `make_slab` · **Length:** 48s · **Source:** 5:55–6:43

`make_slab` cuts a surface along any Miller index. `layers` counts **complete structural repeat units**, not atomic planes, so stoichiometry stays intact — 2 layers of LiCoO2 means 2 full Li–O–Co–O stacks. Vacuum is already included, and `shift` selects which termination you expose.

---

## Clip 12 — Set the Vacuum Gap

[<img src="../../media/thumbs/thumb-clip-12-add-vacuum.jpg" width="640" alt="Play clip-12-add-vacuum.mp4">](clip-12-add-vacuum.mp4)

▶ Play on GitHub · [clip-12-add-vacuum.mp4](clip-12-add-vacuum.mp4)

**Tool:** `add_vacuum` · **Length:** 43s · **Source:** 6:48–7:31

`add_vacuum` sets the vacuum gap along an axis to an **exact** thickness, regardless of what padding already exists, and can place it centred, on top or below. Use it for 2D layers, isolated molecules, or to converge a surface calculation against vacuum size. Do not stack it on a `make_slab` result — slabs already carry their own vacuum.

---

## Clip 13 — Put a Molecule on the Surface

[<img src="../../media/thumbs/thumb-clip-13-add-adsorbate.jpg" width="640" alt="Play clip-13-add-adsorbate.mp4">](clip-13-add-adsorbate.mp4)

▶ Play on GitHub · [clip-13-add-adsorbate.mp4](clip-13-add-adsorbate.mp4)

**Tool:** `add_adsorbate` · **Length:** 1m 03s · **Source:** 7:35–8:17 + 9:38–9:59  *(two takes joined)*

`add_adsorbate` places a molecule on a surface. Given a bulk input it cuts the slab for you, then puts the molecule on a symmetry-reduced site — or on a specific atom index you name. Instant mode is geometric placement for a quick look; ticking **Relax** runs an AdsorbML-style background search that relaxes many placements with an ML potential and returns the most stable one. Surface water on a cathode is a real degradation question.

---

# ACT 5 — VASP input generation

## Clip 14 — Full VASP Deck with DFT+U

[<img src="../../media/thumbs/thumb-clip-14-generate-vasp-inputs.jpg" width="640" alt="Play clip-14-generate-vasp-inputs.mp4">](clip-14-generate-vasp-inputs.mp4)

▶ Play on GitHub · [clip-14-generate-vasp-inputs.mp4](clip-14-generate-vasp-inputs.mp4)

**Tool:** `generate_vasp_inputs` · **Length:** 1m 05s · **Source:** 10:05–11:10

`generate_vasp_inputs` writes a complete, physically sensible VASP input set. Pick a task — static, relaxation, band, DOS, AIMD, elastic, DFPT phonon, dielectric, Bader, ELF, work function — then stack modifiers on top: functional (PBE/HSE06/SCAN), vdW, spin-orbit, dipole correction, solvent, charge, and Hubbard U. LiCoO2 is the textbook case for +U: plain PBE badly under-describes the localised Co 3d states.

---

## Clip 15 — Just the POSCAR

[<img src="../../media/thumbs/thumb-clip-15-generate-poscar.jpg" width="640" alt="Play clip-15-generate-poscar.mp4">](clip-15-generate-poscar.mp4)

▶ Play on GitHub · [clip-15-generate-poscar.mp4](clip-15-generate-poscar.mp4)

**Tool:** `generate_poscar` · **Length:** 24s · **Source:** 0:18–0:42

`generate_poscar` writes only the structure file — no INCAR, KPOINTS or POTCAR. Use it when you already have a workflow and only need the geometry, or to convert a database hit into a clean POSCAR.

---

## Clip 16 — Choose Your K-Mesh

[<img src="../../media/thumbs/thumb-clip-16-generate-kpoints.jpg" width="640" alt="Play clip-16-generate-kpoints.mp4">](clip-16-generate-kpoints.mp4)

▶ Play on GitHub · [clip-16-generate-kpoints.mp4](clip-16-generate-kpoints.mp4)

**Tool:** `generate_kpoints` · **Length:** 33s · **Source:** 11:17–11:29 + 11:57–12:18  *(two takes joined)*

`generate_kpoints` writes the k-mesh alone. Either choose a density — Low (1000 kppa), Medium (3000), High (5000) or a custom value — and let it derive the grid from the cell, or pass an exact mesh when a convergence study demands one. Note the anisotropy: with a = 2.81 Å and c = 13.91 Å, `9 9 2` samples all three axes evenly in reciprocal space.

---

# ACT 6 — Machine-learning simulations

## Clip 17 — Relax It with MACE

[<img src="../../media/thumbs/thumb-clip-17-optimize-structure.jpg" width="640" alt="Play clip-17-optimize-structure.mp4">](clip-17-optimize-structure.mp4)

▶ Play on GitHub · [clip-17-optimize-structure.mp4](clip-17-optimize-structure.mp4)

**Tool:** `optimize_structure` · **Length:** 1m 39s · **Source:** 12:25–14:04

`optimize_structure` runs an ASE geometry relaxation on a machine-learned potential — seconds to minutes instead of DFT hours. Always relax before phonons, elastic or NEB: those properties are derivatives of the energy surface and are meaningless at a structure that still has residual forces on it.

---

## Clip 18 — Heat It to 800 K

[<img src="../../media/thumbs/thumb-clip-18-run-md-simulation.jpg" width="640" alt="Play clip-18-run-md-simulation.mp4">](clip-18-run-md-simulation.mp4)

▶ Play on GitHub · [clip-18-run-md-simulation.mp4](clip-18-run-md-simulation.mp4)

**Tool:** `run_md_simulation` · **Length:** 1m 36s · **Source:** 14:08–15:44

`run_md_simulation` does finite-temperature dynamics (NVT, NPT or NVE) with an ML potential. At 800 K you can watch Li hop between sites — the microscopic origin of the ionic conductivity that makes this material a cathode. Supercell first: 12 atoms is too cramped for a hop to look like anything. Keep the step count small for a demo; production runs are tens of thousands of steps.

---

## Clip 19 — Measure the Elastic Moduli

[<img src="../../media/thumbs/thumb-clip-19-compute-elastic-tensor.jpg" width="640" alt="Play clip-19-compute-elastic-tensor.mp4">](clip-19-compute-elastic-tensor.mp4)

▶ Play on GitHub · [clip-19-compute-elastic-tensor.mp4](clip-19-compute-elastic-tensor.mp4)

**Tool:** `compute_elastic_tensor` · **Length:** 1m 13s · **Source:** 15:52–17:05

`compute_elastic_tensor` strains the cell in every symmetry-required direction, fits the stress response and reports the full elastic tensor with derived moduli. For a layered oxide the anisotropy is the story: stiff in-plane Co–O bonding, soft across the Li interlayer gap — which is why these cathodes crack on cycling.

---

## Clip 20 — Phonon Bands & DOS

[<img src="../../media/thumbs/thumb-clip-20-compute-phonons.jpg" width="640" alt="Play clip-20-compute-phonons.mp4">](clip-20-compute-phonons.mp4)

▶ Play on GitHub · [clip-20-compute-phonons.mp4](clip-20-compute-phonons.mp4)

**Tool:** `compute_phonons` · **Length:** 1m 02s · **Source:** 17:18–18:20

`compute_phonons` uses finite displacements through phonopy on an ML potential to get the phonon band structure and DOS. Two practical notes: **relax first**, and **state the supercell** — 3×3×1 gives an 8.4 Å in-plane cutoff over 108 atoms, while the default 3×3×3 would pointlessly repeat an already-long 13.9 Å c-axis (324 atoms). Imaginary modes mean the structure is dynamically unstable, not that the run failed.

---

# ACT 7 — Alloys and disorder

## Clip 22 — Find the Sublattices

[<img src="../../media/thumbs/thumb-clip-22-list-sublattices.jpg" width="640" alt="Play clip-22-list-sublattices.mp4">](clip-22-list-sublattices.mp4)

▶ Play on GitHub · [clip-22-list-sublattices.mp4](clip-22-list-sublattices.mp4)

**Tool:** `list_sublattices` · **Length:** 42s · **Source:** 19:08–19:50

`list_sublattices` breaks a structure into its symmetry-distinct Wyckoff sites and shows which element occupies each. It is the step you run *before* SQS: you cannot ask for a random alloy until you know which site you are randomising. LiCoO2 gives three — Li, Co and O.

---

## Clip 23 — Model a Random Alloy

[<img src="../../media/thumbs/thumb-clip-23-generate-sqs.jpg" width="640" alt="Play clip-23-generate-sqs.mp4">](clip-23-generate-sqs.mp4)

▶ Play on GitHub · [clip-23-generate-sqs.mp4](clip-23-generate-sqs.mp4)

**Tool:** `generate_sqs` · **Length:** 1m 47s · **Source:** 19:57–21:44

`generate_sqs` builds a Special Quasi-random Structure with ATAT mcsqs: a small periodic cell whose correlation functions mimic a truly random alloy, so you can model disorder with one DFT calculation instead of thousands. Starting from an ordinary ordered structure, you just declare the target composition per sublattice (`Co=Co0.5,Ni0.5`), and the result is relaxed with an ML potential — 2×2×1 keeps it at 48 atoms. This is how you get a realistic Li(Co,Ni)O2 model.

---

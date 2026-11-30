# Materia — video tutorial

Nineteen screen-recorded clips, **16 min 34 s**, one per tool, cut from a single unedited
21 min 49 s session recorded 2026-08-23. Every clip starts from the same 12-atom
conventional **LiCoO₂** cell (`LiCoO2_conv.vasp`, R-3m #166, a = 2.8113 Å, c = 13.9095 Å),
so the series reads as one continuous cathode study rather than 19 disconnected demos.

## Three ways to watch

| | |
|---|---|
| **[Per-clip write-ups →](clips/README.md)** | Every clip with a thumbnail, the tool it demonstrates, its length, and a paragraph on what the tool is actually for. Start here. |
| **[Standalone gallery →](clips/index.html)** | A self-contained HTML page with sticky navigation, search and native playback. Open it locally, or publish `docs/` with GitHub Pages for a shareable link where every clip plays in the browser. |
| **[Shooting script →](TUTORIAL_23_CLIPS.md)** | The recording protocol: exact chat prompt and manual-card values per clip, what must be the active structure before each take, and the reset rules. Use this to re-shoot or extend the series. |

## Coverage

| Act | Clips | Tools |
|---|---|---|
| 1 — Session, files, models | 1–3 *(not yet recorded)* | `read_file` · `list_files` · `list_models` |
| 1 — Search | 4 | `search_materials` |
| 2 — Inspect & reshape | 5–7 | `analyze_symmetry` · `make_supercell` · `convert_structure` |
| 3 — Point defects | 8–10 | `create_vacancy` · `create_substitution` · `create_interstitial` |
| 4 — Surfaces | 11–13 | `make_slab` · `add_vacuum` · `add_adsorbate` |
| 5 — VASP inputs | 14–16 | `generate_vasp_inputs` · `generate_poscar` · `generate_kpoints` |
| 6 — Simulations | 17–21 | `optimize_structure` · `run_md_simulation` · `compute_elastic_tensor` · `compute_phonons` · `compute_neb` *(21 not yet recorded)* |
| 7 — Alloys & disorder | 22–23 | `list_sublattices` · `generate_sqs` |

**Recorded: 19 of 23.** Clips 1–3 are session-level UI actions; clip 21 (`compute_neb`) is
the one scientific tool still missing a recording — real NEB output from the shipped tool
is shown in the [root README](../../README.md#what-it-produces).

## A note on embedding

GitHub's Markdown sanitizer strips `<video>` elements whose `src` is a repository path, so
an inline player committed to a `.md` file renders as an empty box. Clicking a thumbnail
opens the mp4 in GitHub's own file viewer, which plays it. The full explanation and the
one method that *does* produce inline players is in
[`issue-github-readme-video-embeds.md`](../issues_solved/issue-github-readme-video-embeds.md).

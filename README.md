# HIBS_dMRI

HIBS_dMRI manages diffusion MRI (dMRI) data organised in BIDS format while keeping large raw volumes out of version control. Only light-weight scripts, documentation, and reproducible outputs are committed.

## Repository layout
- `sub-0100*/` — subject-level BIDS directories with diffusion metadata.
- `install.sh` — bootstrap script mirroring the Homebrew installer to set up tooling.
- Future analysis notebooks, pipelines, and reports will live alongside this README.

## Data management rules
- Raw dMRI volumes (`*.nii.gz`) and DSI Studio derivatives (`*.src.gz`, `*.fib.gz`) remain untracked.
- Place source acquisitions under `data/raw/` to keep the repository focused on analysis artifacts.
- Ignore platform artefacts such as `.DS_Store` and `Thumbs.db` to preserve a clean history.

## Getting started
1. Review `install.sh` before executing it in your local environment.
2. Populate `data/raw/` with anonymised raw volumes (they will not be committed).
3. Add analysis scripts or notebooks, committing only deterministic, reproducible outputs.

## Collaboration notes
- Keep commits focused with descriptive messages covering the analytical step taken.
- Use feature branches and pull requests when experimenting with new pipelines.

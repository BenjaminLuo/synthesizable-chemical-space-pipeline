# Expanding Synthesizable Chemical Space

A multi-stage computational drug discovery pipeline that generates seed molecules with PrexSyn, expands them using four molecular modification backends (CReM, mmpdb, JT-VAE, and Lib-INVENT), and evaluates synthesizability and drug-likeness with AiZynthFinder.

Built for UofT `CSC2541H` (Machine Learning for Drug Discovery).

![Pipeline Information Flow](docs/milestone_one/assets/info-flow-diagram.jpg)

## Overview

Generative models can propose novel molecules, but many outputs are difficult to synthesize or drift away from target properties. This pipeline tests whether post-hoc molecular modification expands the set of synthesizable, property-conserving candidates around PrexSyn seeds better than repeated sampling alone. We benchmark two rule-based methods (CReM fragment substitution and mmpdb matched molecular pairs) and two learned methods (JT-VAE latent-space perturbation and Lib-INVENT scaffold decoration) across 1,000 property specifications.

## Benchmark Results

Overall comparison across 1,000 property specifications (passing filters: AiZynthFinder depth 3 synthesizability, ECFP4 Tanimoto >= 0.30, and physicochemical desirability >= 0.50):

| Method | Approach | Hit Rate (%) | Expansion Factor | Substructural Conservation | Physicochemical Conservation | QED | Diversity |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline (PrexSyn) | Repeated sampling | 3.5 | 1.50 | 0.656 | 0.780 | 0.623 | 0.875 |
| **CReM** | Rule-based fragment substitution | **5.7** | **6.94** | 0.577 | 0.681 | 0.682 | 0.859 |
| **JT-VAE** | Continuous latent space | 5.1 | 5.89 | 0.499 | 0.836 | **0.706** | 0.846 |
| **mmpdb** | Matched molecular pairs | 4.1 | 4.65 | 0.651 | 0.717 | 0.648 | 0.860 |
| **Lib-INVENT** | Learned scaffold decoration | 0.3 | 1.09 | 0.559 | **0.858** | 0.636 | 0.771 |

<details>
<summary>Synthesizability Depth Sensitivity (AiZynthFinder Depths 1, 3, 6)</summary>

| Method | Depth 1 Hit Rate (%) | Depth 3 Hit Rate (%) | Depth 6 Hit Rate (%) | Change (1 to 3) |
| :--- | :---: | :---: | :---: | :---: |
| Baseline (PrexSyn) | 1.9 | 3.5 | 3.9 | +1.6 pp (+85%) |
| CReM | 2.2 | 5.7 | 6.4 | +3.6 pp (+166%) |
| mmpdb | 1.5 | 4.1 | 4.7 | +2.6 pp (+179%) |
| JT-VAE | 1.7 | 5.1 | 5.7 | +3.4 pp (+198%) |
| Lib-INVENT | 0.3 | 0.3 | 0.4 | +0.1 pp (+31%) |

Full LaTeX result tables and interactive HTML comparisons are in `docs/milestone_two/sections/results-tables.tex`, `docs/method_comparison.html`, and `docs/visualization.html`.

</details>

## Architecture

```mermaid
flowchart LR
    A[Property Spec] --> B[Generation<br/>PrexSyn]
    B --> C[Modification<br/>CReM / mmpdb / JT-VAE / Lib-INVENT]
    C --> D[Evaluation<br/>AiZynthFinder + QED / Tanimoto]
```

## Tech Stack

- **Generation & Evaluation:** Python 3.11, PrexSyn (Docker API), AiZynthFinder, RDKit
- **Modification Backends:** CReM, `mmpdb`, JT-VAE (Python 3.10 isolated env + vendored `mol_opt` submodule), Lib-INVENT (Python 3.7 env)
- **Environments & Tooling:** Conda, Docker, Git LFS, Jupyter

## Getting Started

### 1. Clone the Repository

Because each backend requires its own Python version, environments are isolated under `envs/`. JT-VAE also uses a git submodule (`mol_opt`), and Lib-INVENT weights are tracked via Git LFS.

```bash
# Standard clone with submodules (skip LFS smudge if you do not need the 90MB Lib-INVENT weights)
GIT_LFS_SKIP_SMUDGE=1 git clone --recurse-submodules https://github.com/BenjaminLuo/synthesizable-chemical-space-pipeline.git
cd synthesizable-chemical-space-pipeline
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

### 2. Set Up Conda Environments

| Module | Environment | Python | Setup |
| :--- | :--- | :---: | :--- |
| PrexSyn, AiZynthFinder, CReM, mmpdb | `prexsyn_env` | 3.11 | `conda env create -f envs/env_prexsyn.yml` |
| Lib-INVENT | `libinvent_env` | 3.7 | `conda env create -f envs/env_libinvent.yml` |
| JT-VAE | `.venv-jtvae` | 3.10 | `bash scripts/setup_jt_vae_env.sh` |

See `src/modifications/README.md` for full backend usage, checkpoint paths, and pipeline execution commands.

## Project Structure

```text
.
├── src/
│   ├── generation/       # PrexSyn generative model and Docker API
│   ├── modifications/    # CReM, mmpdb, JT-VAE, and Lib-INVENT backends
│   ├── evaluation/       # AiZynthFinder retrosynthesis, QED and Tanimoto scoring
│   └── utils/            # Shared preprocessing and featurization utilities
├── envs/                 # Conda environment specs
├── scripts/              # Setup and helper scripts
├── notebooks/            # Exploratory and scoring notebooks
├── data/                 # Fragment databases and intermediate artifacts
└── docs/                 # Milestone write-ups, figures, and HTML visualizations
```

## License

Licensed under the [MIT License](LICENSE).

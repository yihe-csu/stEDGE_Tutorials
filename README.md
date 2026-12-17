<p align="center">
  <img src="./docs/source/Figures/Logo.png" alt="stEDGE logo" width="30%">
</p>

# stEDGE Tutorials

[![Documentation Status](https://readthedocs.org/projects/stedge-tutorials/badge/?version=latest)](https://stedge-tutorials.readthedocs.io/en/latest/)

This repository contains tutorial documentation for **stEDGE**, an edge-guided framework for multiscale reconstruction of hierarchical spatial domains and transition interfaces in spatial transcriptomics.

**Documentation:** <https://stedge-tutorials.readthedocs.io/en/latest/>

## Tutorials

The documentation includes installation instructions, five platform workflow tutorials, and three downstream spatial analysis tutorials:

### Platform workflows
- **Tutorial 1:** Mouse embryo MOSTA data — step-by-step walkthrough of the full stEDGE workflow
- **Tutorial 2:** Crohn's disease Visium data
- **Tutorial 3:** Human breast cancer Visium data
- **Tutorial 4:** Mouse cerebellum Slide-seqV2 data
- **Tutorial 5:** Human fibrotic lung Xenium data

### Downstream analysis APIs
- **Tutorial 6:** Tissue-wide interface classification, cross-boundary gene gradients, and ordered spatial transition series (`V10A14-143_A`)
- **Tutorial 7:** Parent–branch gene program decoupling and cross-section projection (`V10A14-143_A` → `V11Y24-010_B`)
- **Tutorial 8:** Compact focus extraction, concentric core–ring topology, and closed-ring gradients (`SSc_1_1_2`)

## Getting started

### Prerequisites

- Python 3.10+
- [stEDGE](https://github.com/yihe-csu/stEDGE) installed (see main repository for instructions)

### Install dependencies

```bash
pip install -r requirements.txt
```

### Public datasets and local data setup

The tutorial notebooks use publicly available spatial transcriptomics datasets described in the manuscript and Supplementary Tables 1–2. After downloading and preprocessing the corresponding datasets, place the required input files in the local `data/` directory using the structure shown below.

| Tutorial | Dataset | Local data directory | Public source |
|----------|---------|----------------------|---------------|
| Tutorial 1 | Mouse embryo Stereo-seq | `data/Mouse_embryo/` | MOSTA atlas (Chen et al., Cell 2022), CNGBdb |
| Tutorial 2 | Crohn's disease spatial transcriptomics | `data/Crohn_disease/` | Kong et al., Nature Genetics 2025 |
| Tutorial 3 | Human breast cancer Visium | `data/Human_Breast_Cancer/` | 10x Genomics public resources |
| Tutorial 4 | Mouse brain Slide-seqV2 | `data/Mouse_Brain/` | Stickels et al., Nature Biotechnology 2021, Broad Institute Single-Cell Portal |
| Tutorial 5 | Human fibrotic lung Xenium | `data/Lung/` | Markov et al., GEO: GSE303048 |

Public dataset sources:

- **Mouse embryo (Data 1–9):** MOSTA atlas (Chen et al., Cell 2022), available from the China National GeneBank Database (CNGBdb):  
  https://db.cngb.org/stomics/mosta/

- **Crohn's disease (Data 10–11):** Human intestinal spatial transcriptomics datasets from Kong et al. (Nature Genetics 2025).

- **Human breast cancer (Data 12 and Data 16):** Publicly available 10x Genomics human breast cancer spatial gene expression datasets.

- **Mouse brain (Data 13–14):** Slide-seqV2 hippocampus and cerebellum datasets from Stickels et al. (Nature Biotechnology 2021), available from the Broad Institute Single-Cell Portal:  
  https://singlecell.broadinstitute.org/single_cell/study/SCP815

- **Human fibrotic lung (Data 15 and Data 17):** Xenium sections SSc_1_1_2 and SSc_1_1_1 from Markov et al., available from NCBI GEO under accession **GSE303048**.

Please refer to the manuscript and Supplementary Tables 1–2 for the complete dataset descriptions and source information.

> **Note:** The tutorial notebooks expect locally prepared input files under the directory structure above. Depending on the original public data format, preprocessing or file-format conversion may be required before running a tutorial.


### Configure paths

Before running a notebook, adjust the `file_fold` and `output_dir` variables at the top of each notebook to point to your local data and output locations.

### Open the notebooks

```bash
jupyter lab docs/source/
```

## Build documentation locally

```bash
cd docs
pip install -r requirements.txt
make html
```

On Windows:

```powershell
cd docs
.\make.bat html
```

Open `docs/build/html/index.html` in your browser.

## Main repository

The main stEDGE code repository: <https://github.com/yihe-csu/stEDGE>

## Citation

If you use stEDGE in your work, please cite:

He, Y. **stEDGE enables edge-guided multiscale reconstruction of hierarchical spatial domains and transition interfaces in spatial transcriptomics**. 2026.

Citation information will be updated upon publication.

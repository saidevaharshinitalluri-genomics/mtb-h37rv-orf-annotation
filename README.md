# Structural and Functional Annotation of Uncharacterized ORFs in *Mycobacterium tuberculosis* H37Rv

An integrated computational pipeline combining sequence curation, AlphaFold 3D structural quality gating, Foldseek structural homology, machine-learning binding pocket prediction, protein-protein interaction mapping, and host non-homology screening to prioritize uncharacterized *M. tuberculosis* H37Rv proteins as putative therapeutic targets.

## Workflow Overview

1. **Dataset Curation:** 137 uncharacterized ORFs (97 conserved hypothetical, 40 hypothetical) sourced from MycoBrowser and UniProtKB.
2. **Structural Quality Filtering:** Retained 85 high-confidence AlphaFold models (sequence length 50-500 aa; mean pLDDT >= 50).
3. **3D Homology & Pocket Profiling:** Queried PDB100 via **Foldseek** and predicted ligand-binding cavities using **PrankWeb (P2Rank)**.
4. **Systems & Localization Integration:** Mapped pathway context via **STRING**, genetic essentiality via **MtbTnDB (Tn-Seq)**, and cellular accessibility via **PSORTb 3.0**.
5. **Composite Prioritization & Validation:** Ranked candidates using the weighted Composite Evidence Score (`CES = 0.40*S + 0.30*E + 0.15*N + 0.15*L`) and verified pathogen specificity via **BLASTp** against *Homo sapiens* RefSeq.

## Top Ranked Candidates

| Rank | Protein ID | Composite Evidence Score (CES) | Category |
| :---: | :---: | :---: | :--- |
| 1 | Rv0496 | 92.85 | Conserved hypothetical protein |
| 2 | Rv1109c | 91.70 | Hypothetical protein |
| 3 | Rv0454 | 90.65 | Conserved hypothetical protein |
| 4 | Rv0448c | 89.55 | Conserved hypothetical protein |
| 5 | Rv0790c | 88.95 | Conserved hypothetical protein |

## Repository Structure

- `notebooks/` - Google Colab / Jupyter workflow for data processing and automated Excel reporting
- `data/` - Curated *M. tuberculosis* H37Rv hypothetical and conserved hypothetical protein dataset
- `results/` - Formatted multi-sheet Excel output

## Tools & Libraries

- **Bioinformatics:** UniProtKB, MycoBrowser, AlphaFold DB, Foldseek (PDB100), PrankWeb (P2Rank), STRING, PSORTb 3.0, NCBI BLASTp
- **Python:** `pandas`, `numpy`, `biopython`, `openpyxl`, `requests`

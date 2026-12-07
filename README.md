# *Cassia angustifolia* HDF fibroblast study — molecular docking workflow

This repository contains a reproducible, three-stage computational workflow for preparing phytochemical ligands, docking them to human interleukin-6 (IL-6; PDB ID **1ALU**), preparing docked complexes, and analysing protein–ligand contacts with PLIP. The computational work forms part of a broader human dermal fibroblast (HDF) study.

> **Research-use note:** the three files in `original_notebooks/` are preserved as uploaded. The notebooks in `notebooks/` are newly organized implementations of the finalized methodology supplied for this project. New standardized runs may not reproduce the historical docking scores exactly. Do not replace original manuscript results with newly generated results without comparison and author approval.

## Repository contents

```text
cassia-angustifolia-hdf-study/
├── README.md
├── data/
│   └── ligands.csv
├── notebooks/
│   ├── 01_ligand_preparation_and_docking.ipynb
│   ├── 02_pose_conversion_and_complex_preparation.ipynb
│   └── 03_plip_interaction_analysis.ipynb
├── original_notebooks/
│   ├── Dr_saba3.ipynb
│   ├── dr_saba.ipynb
│   └── Dr_saba2.ipynb
├── results/
├── figures/
└── environment/
```

## Compounds included

The manifest includes the 15 compounds and PubChem CIDs recorded in the original docking notebook. PubChem properties are retrieved again at runtime and saved with the generated structures. Confirm chemical identity, stereochemistry and compound provenance against the source literature before publication.

| Compound | PubChem CID | Class |
|---|---:|---|
| Quercimeritrin | 5282160 | Flavonoid glycoside |
| Sennoside B | 91440 | Anthraquinone glycoside |
| Rutin | 5280805 | Flavonoid glycoside |
| Emodin 8 O glucoside | 99649 | Anthraquinone glycoside |
| Scutellarein | 5281697 | Flavonoid |
| Sennoside A | 73111 | Anthraquinone glycoside |
| Quercetin | 5280343 | Flavonoid |
| Rhein | 10168 | Anthraquinone |
| Tinnevellin glucoside | 157631 | Anthraquinone glycoside |
| Sennoside C | 46173829 | Anthraquinone glycoside |
| Kaempferol | 5280863 | Flavonoid |
| Aloe emodin | 10207 | Anthraquinone |
| Sennoside D | 46173830 | Anthraquinone glycoside |
| Chrysophanol | 10208 | Anthraquinone |
| Physcion | 10639 | Anthraquinone |

## Finalized docking methodology

- **Target:** human IL-6 crystal structure, PDB **1ALU**.
- **Site:** Site I, defined in the supplied method by Phe74, Gln75, Phe78, Leu178, Arg179, Arg182 and Gln183.
- **Grid centre:** X = −7.778, Y = −16.108, Z = 4.846 Å.
- **Grid dimensions:** 30 × 30 × 20 Å.
- **Docking engine:** AutoDock Vina.
- **Output poses:** 9 per ligand.
- **Ligand preparation:** PubChem CID retrieval; RDKit ETKDGv3 conformer generation; MMFF94s minimization when parameters are available, otherwise UFF; fixed random seed; up to 2,000 optimization iterations; SDF output.
- **Receptor preparation:** PDBFixer missing-residue/atom assessment and repair, removal of heterogens/waters, hydrogen addition with OpenMM, and PDBQT conversion with Meeko.
- **Interaction analysis:** Discovery Studio visualization and PLIP analysis of docked complexes.

**Parameter qualification:** the supplied manuscript method specifies nine poses but does not state Vina exhaustiveness. Notebook 01 explicitly sets exhaustiveness to 8 and records it in `docking_config.json`; this is a documented setting for the new run, not a verified historical parameter.

## How to run (Google Colab)

Run the notebooks in numerical order.

### 1. Ligand preparation and docking

1. Open `notebooks/01_ligand_preparation_and_docking.ipynb` in Google Colab.
2. Run the installation and configuration cells.
3. Upload `data/ligands.csv` when prompted.
4. Run the cells sequentially. Inspect PDBFixer warnings and verify the receptor before docking.
5. Download `docking_outputs.zip` at the end. This archive is the input for Notebook 02.

### 2. Pose conversion and complex preparation

1. Open `notebooks/02_pose_conversion_and_complex_preparation.ipynb`.
2. Run all cells and upload `docking_outputs.zip`.
3. Download `plip_complexes.zip`. It contains one rank-1 complex PDB for each ligand.

### 3. PLIP interaction analysis

1. Open `notebooks/03_plip_interaction_analysis.ipynb`.
2. Run all cells and upload `plip_complexes.zip`.
3. Download `plip_reports_all_compounds.zip`. Inspect the text and XML reports for all compounds before extracting manuscript interaction claims.

## Outputs

Notebook 01 generates ligand SDF/PDBQT files, prepared receptor PDB/PDBQT, a PubChem metadata manifest, ligand-preparation log, docking configuration JSON, all nine pose scores per compound, and Vina pose files. Notebook 02 generates rank-1 ligand PDBs and 15 receptor–ligand complex PDBs. Notebook 03 generates PLIP reports and a run-status summary.

## Reproducibility and interpretation

- The random seeds, grid, pose count, exhaustiveness and ligand preparation settings are recorded in the workflow.
- Software versions should be captured from each runtime before final publication; the notebooks install packages but do not claim that the environment is fully frozen.
- Docking affinity is a scoring-function estimate, not an experimental binding affinity, dissociation constant, or proof of biological activity.
- PLIP reports geometrically defined contacts for the input pose. It does not establish binding experimentally.
- The manually reported residue-interaction table and new PLIP outputs must remain separate until compared and verified.
- Inspect receptor chain selection, missing-residue modelling, ligand protonation/tautomeric state, PDB conversion and PLIP ligand recognition.
- Do not publish unpublished raw data, manuscript drafts, or restricted collaborator material without the required permission.

## Software

RDKit, PDBFixer, OpenMM, Meeko, AutoDock Vina, Open Babel and PLIP. The precise installed versions should be recorded when the final analyses are run.

## References and software documentation

- RCSB Protein Data Bank: https://www.rcsb.org/structure/1ALU
- PubChem PUG REST: https://pubchem.ncbi.nlm.nih.gov/docs/pug-rest
- RDKit: https://www.rdkit.org/docs/
- AutoDock Vina: https://autodock-vina.readthedocs.io/
- Meeko: https://meeko.readthedocs.io/
- PDBFixer: https://github.com/openmm/pdbfixer
- PLIP: https://plip-tool.biotec.tu-dresden.de/

## Status

This repository is a workflow scaffold. The notebooks have been structured for reproducible execution, but they have not been run end-to-end in the user's Google Colab environment. Validate each stage and inspect the generated structures and reports before citing results in a manuscript.

# Methods validation notes — do not omit before publication

1. The manuscript method supplied by the researcher specifies nine Vina poses but does not specify exhaustiveness. The new notebook sets it to 8 and labels this as a new-run choice, not a historical fact.
2. Verify whether the stated Site I residues and grid coordinates correspond to the exact chain and residue numbering of the 1ALU structure used. The notebook prints missing residues but does not automatically establish the biological relevance of the grid.
3. PDBFixer can model missing residues/atoms. Inspect its output; reconstructed regions are modelled, not crystallographically observed.
4. The 15 CIDs were copied from the original notebook's manifest. Verify every CID and stereochemical identity against the cited phytochemical literature.
5. The original PLIP notebook appears to analyse only a subset. The new PLIP notebook reruns the top-ranked pose for all 15 compounds; these outputs are new analysis.
6. The PLIP run and PDB conversion have not been validated in the user's environment. Inspect successful ligand recognition, XML/text outputs, atom/residue numbering and contact definitions.
7. Do not report the new outputs as the source of the previously manually tabulated interactions unless they are individually checked and reconciled.
8. The repository retains the three original notebooks unchanged as files. Their original outputs are not necessarily reproducible and their settings may differ from the new standardized workflow.

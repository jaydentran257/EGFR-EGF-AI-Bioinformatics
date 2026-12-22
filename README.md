# EGFR-EGF-AI-Bioinformatics

\# EGFR–EGF Binding Interface \& AI Analysis (AI in Bioinformatics Final)



\- \*\*Student:\*\* Tran Dinh Khoi (陳廷魁) | \*\*ID:\*\* 1153B020

\- \*\*Course:\*\* AI in Bioinformatics (NTOU)

\- \*\*Target Protein:\*\* Human EGFR (UniProt: P00533) \& EGF

\- \*\*Primary Complex:\*\* PDB `1IVO` (EGFR extracellular domain + EGF, 2:2 complex)

\- \*\*Reference Homework Context:\*\* PDB `1M17` (intracellular EGFR kinase domain + Erlotinib `AQ4`, documented in `HW261126\_1153B020\_2.docx`)



\## Pipeline (4 Steps)

1\. \*\*Preprocessing \& Cleaning:\*\* Download `1IVO.pdb`, remove `HOH` and non-protein heteroatoms, automatically identify EGFR/EGF chains and the closest interacting pair.

2\. \*\*3D Visualization (UCSF ChimeraX 1.12 \& py3Dmol):\*\* Map interface hydrogen bonds (`hbonds`) and close contacts (`≤ 4.0 Å`). See `EGFR\_EGF\_1IVO\_analysis.cxs`, `EGFR\_EGF\_1IVO\_analysis.cxc`, and `EGFR\_EGF\_demo.mp4`.

3\. \*\*Feature Extraction (Biopython):\*\* Calculate residue-pair distances (`≤ 4.0 Å`), H-bond/salt-bridge candidates, physicochemical properties, and buried surface area (`ΔSASA`). Outputs in `results/`.

4\. \*\*AI Functional Prediction (`ESM-2`):\*\* Perform \*in-silico\* alanine scanning (`facebook/esm2\_t6\_8M\_UR50D`) on the top 10 buried EGF interface residues.



\## Key Links \& Preview

\- \*\*Google Colab Notebook:\*\* \[<https://colab.research.google.com/drive/1RBRHHlYilHqwlnseZPCFizy5b2s2fbm0#scrollTo=vnmd6Vpi3KOd>]

\- \*\*Demo Video:\*\* `EGFR\_EGF\_demo.mp4` 



!\[EGFR-EGF Interface](images/EGFR\_EGF\_interface.png)


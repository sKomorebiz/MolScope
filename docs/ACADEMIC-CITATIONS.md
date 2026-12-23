# How to cite MolScope and the methods you use

Use the version that produced your results. For the current release, a suggested software citation is

> MolScope contributors (2026). *MolScope* (version 1.0.0) [Computer software]. [GitHub release](https://github.com/sKomorebiz/MolScope/releases/tag/v1.0.0).

The [citation metadata](../CITATION.cff) describes the software release. Also cite the original structures, datasets, rendering software and computational methods you used. For example, cite ColabFold when its service provided alignments for a local prediction.

## Molecular graphics and the example structure

- For figures rendered with PyMOL, cite *The PyMOL Molecular Graphics System*, giving the installed engine version and crediting Schrödinger, LLC. The workbench uses [Open-Source PyMOL](https://github.com/schrodinger/pymol-open-source).
- For the [quick start](Quick-Start.md), cite [PDB 5XNL](https://doi.org/10.2210/pdb5XNL/pdb) and [Su et al., Science (2017)](https://doi.org/10.1126/science.aan0327). Report the structure state, chain identifiers, heavy-atom cutoff, water setting and contact filters.

## Structure prediction and sequence alignments

- Jumper, J. et al. *Highly accurate protein structure prediction with AlphaFold*. Nature 596, 583–589 (2021). [Article](https://doi.org/10.1038/s41586-021-03819-2)
- Evans, R. et al. *Protein complex prediction with AlphaFold-Multimer*. bioRxiv (2021). [Preprint](https://doi.org/10.1101/2021.10.04.463034)
- Ahdritz, G. et al. *OpenFold: retraining AlphaFold2 yields new insights into its learning mechanisms and capacity for generalization*. Nature Methods 21, 1514–1524 (2024). [Article](https://doi.org/10.1038/s41592-024-02272-z)
- Mirdita, M. et al. *ColabFold: making protein folding accessible to all*. Nature Methods 19, 679–682 (2022). [Article](https://doi.org/10.1038/s41592-022-01488-1)
- Steinegger, M. & Söding, J. *MMseqs2 enables sensitive protein sequence searching for the analysis of massive data sets*. Nature Biotechnology 35, 1026–1028 (2017). [Article](https://doi.org/10.1038/nbt.3988)
- Abramson, J. et al. *Accurate structure prediction of biomolecular interactions with AlphaFold 3*. Nature 630, 493–500 (2024). [Article](https://doi.org/10.1038/s41586-024-07487-w)

For Windows · ColabFold CUDA (AF2) or Windows·GPU (AF3), record the [colabfold-cuda implementation](https://github.com/sokrypton/colabfold-cuda/tree/1063c96361a3f01bae8139e7cb04099545cca011) and the selected model and weights. For AF3 cross-chain runs, cite the [AF_unmasked cross-chain template method](https://github.com/clami66/AF_unmasked/blob/0bab9d1a67937f67814dcbeee45726ae6b2c19de/AF3_cross_chain_templates.patch) and report the template chains. Cite OpenFold for the Windows AF2 OpenFold workflow. Include the alignment source, database release or search date, seed, recycles and template settings. Identify the source of imported structures.

## Molecular docking

- Ohue, M. et al. *MEGADOCK 4.0: an ultra–high-performance protein–protein docking software for heterogeneous supercomputers*. Bioinformatics 30, 3281–3283 (2014). [Article](https://doi.org/10.1093/bioinformatics/btu532)
- Yan, Y. et al. *The HDOCK server for integrated protein–protein docking*. Nature Protocols 15, 1829–1852 (2020). [Article](https://doi.org/10.1038/s41596-020-0312-x)
- Trott, O. & Olson, A. J. *AutoDock Vina: improving the speed and accuracy of docking with a new scoring function, efficient optimization, and multithreading*. Journal of Computational Chemistry 31, 455–461 (2010). [Article](https://doi.org/10.1002/jcc.21334)
- Eberhardt, J. et al. *AutoDock Vina 1.2.0: New Docking Methods, Expanded Force Field, and Python Bindings*. Journal of Chemical Information and Modeling 61, 3891–3898 (2021). [Article](https://doi.org/10.1021/acs.jcim.1c00203)
- Morris, G. M. et al. *AutoDock4 and AutoDockTools4: Automated Docking with Selective Receptor Flexibility*. Journal of Computational Chemistry 30, 2785–2791 (2009). [Article](https://doi.org/10.1002/jcc.21256)
- Santos-Martins, D. et al. *Accelerating AutoDock4 with GPUs and Gradient-Based Local Search*. Journal of Chemical Theory and Computation 17, 1060–1073 (2021). [Article](https://doi.org/10.1021/acs.jctc.0c01006)
- Tang, S. et al. *Vina-GPU 2.1: Towards Further Optimizing Docking Speed and Precision of AutoDock Vina and Its Derivatives*. IEEE/ACM Transactions on Computational Biology and Bioinformatics 21, 2382–2393 (2024). [Article](https://doi.org/10.1109/TCBB.2024.3467127)

Cite the applicable AutoDock4 and AutoDock-GPU papers for AutoDock-GPU runs. For Vina-GPU 2.1, cite both the Vina method and the GPU implementation.

## Molecular dynamics

Identify the engine, version, force field, preparation software, integration settings and trajectory selection. Cite the methods specific to the analysis. The [GROMACS reference manual](https://manual.gromacs.org/current/reference-manual/references.html) and [MDAnalysis citation guidance](https://www.mdanalysis.org/pages/citations/) give the relevant references.

## Molecular dynamics figure methods

The workbench draws new figures from the user's numeric tables. The reference implementations and their scientific definitions can be inspected with the original articles.

- Kretsch et al., Nature (2025). Time-resolved structural deviations and nucleotide-specific fluctuation profiles. [Paper](https://doi.org/10.1038/s41586-025-08855-w) · [Author notebooks and data](https://github.com/DasLab/Water-CryoEM-ribozyme/tree/d470420b9dfa178876493c4e282611fecf86db1e/analysis)
- Tesei et al., Nature (2024). Radius-of-gyration distributions. [Paper](https://doi.org/10.1038/s41586-023-07004-5) · [Figure 1b notebook](https://github.com/KULL-Centre/_2023_Tesei_IDRome/blob/b31c09d59f7bc9d1fe97838af9c87d9d39e92d32/seq_conf_prop.ipynb)
- Lewis et al., Science (2025). Common-coordinate distributions and relative conformational free energy. The paper uses time-lagged independent components. MolScope uses the common PCA specified in the study. [Paper](https://doi.org/10.1126/science.adv9817) · [Author plotting functions](https://github.com/microsoft/bioemu-benchmarks/blob/63edbfa2ee5f489d66a4bece96f242a1d28e567d/bioemu_benchmarks/eval/md_emulation/plot.py)
- Akkermans et al., Cell (2022). Hydrogen-bond persistence at an interface. MolScope reports frame occupancy of distinct residue pairs using the thresholds recorded in the analysis. [Paper](https://doi.org/10.1016/j.cell.2022.09.025) · [Referenced method notebook](https://github.com/MChavent/Hbond-analysis/blob/25930ee1d64c1783f399cff530c5f3b3bd6e49b4/H-bond_analysis.ipynb)
- Hu et al., Nature Communications (2025). Protein–DNA heavy-atom contacts and site-resolved dynamics. The article counts atom pairs within 4 Å. The MolScope occupancy heatmap counts each residue–nucleotide pair once per frame. [Figure 5](https://www.nature.com/articles/s41467-025-67425-w/figures/5) · [Trajectories and notebooks](https://doi.org/10.5281/zenodo.15234989)
- Armeev et al., Nature Communications (2021). Sequence profiles of stable protein–DNA contacts and DNA-end time courses. The workbench uses the saved residue-pair occupancy, preserves individual chains and exposes the occupancy threshold. [Paper](https://doi.org/10.1038/s41467-021-22636-9) · [Author plotting notebook](https://github.com/intbio/Armeev_et_al_2021/blob/a9763a6087cc6bb879017502440992639af9413b/analysis_scripts_examples/trajectory_analysis.ipynb) · [Plot data](https://github.com/intbio/Armeev_et_al_2021/tree/a9763a6087cc6bb879017502440992639af9413b/dat)

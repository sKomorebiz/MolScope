# Inspect a photosystem II interface

Which residues on chains `1` and `3` lie within 4.0 Å of each other? Use the bundled cryo-EM structure of the stacked photosystem II–LHCII supercomplex from pea (*Pisum sativum*) to find out.

## 1. Open the structure

Choose **Open example → 5XNL** on the welcome screen. In **1 Import and inspect**, check that `5XNL.cif` is the current analysis model. Select state **1** and keep the original B-factors. The model contains **56 chains and 98,986 atoms**.

## 2. Select the chains

Select **Next** to open **2 Choose components**. Set **Calculation range** to **Custom range** and choose **Chain groups** for both sides. Clear previous selections. Select chain `1` on **Side A** and chain `3` on **Side B**. Check that the panel shows **1 ↔ 3**.

## 3. Calculate contacts

Select **Next** to open **3 Interface analysis**. Set **Distance threshold** to **4.0 Å**, turn off **Include crystallographic waters** and choose **Calculate interface contacts**. Under **Interaction types in preview and figures**, select only **Geometric contact** and **Putative hydrogen bond**.

## 4. Interpret the results

| Measure in MolScope 1.0.0 | Expected result |
| --- | ---: |
| Distinct residue pairs | 56 |
| Interface residues across both chains | 51 |
| Entries in **Results and log** | 60 |
| Minimum distance between `1:THR57` and `3:GLY59` | 2.618 Å |

The table has 60 entries for 56 pairs because a pair can meet more than one contact definition. For example, `1:THR57` and `3:GLY59` appear twice. The chain selection includes cofactors such as chlorophyll. Inspect the local geometry before assigning a hydrogen bond.

## 5. Save the analysis

Press **Ctrl+S** to save a `.mscope` project. Choose **Export image** to save a figure. For reproducibility, record the input structure, MolScope version, state, chain IDs, distance threshold, water setting and interaction filters.

[Coordinates (PDB 5XNL)](https://www.rcsb.org/structure/5XNL) · [Su et al., Science (2017)](https://doi.org/10.1126/science.aan0327) · [Density map (EMD-6741)](https://www.ebi.ac.uk/emdb/EMD-6741)

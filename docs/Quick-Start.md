# Inspect a photosystem II interface

[MolScope](../README.md) · [Installation](Installation.md) · [Method references](ACADEMIC-CITATIONS.md)

Which residues on chains `1` and `3` of a plant photosystem complex approach one another within 4.0 Å? This example uses the bundled cryo-EM coordinates of the stacked photosystem II–LHCII supercomplex from pea (*Pisum sativum*). It runs locally in MolScope 1.0.0.

## 1. Open the coordinates

Choose **Open example** on the welcome screen and select **5XNL**. You can also use **Import / open** to load `examples\experimental_5XNL\5XNL.cif` from the installation folder.

In **1 Import and inspect**, confirm that **5XNL.cif** is the current analysis model. Use structure state **1**. The bundled coordinate file contains **56 chains and 98,986 atoms**. For this experimental structure, keep the original B-factors.

## 2. Define the two sides

Select **Next** to open **2 Choose components**. Set **Calculation range** to **Custom range** and choose **Chain groups** on both sides. Clear any previous selections. Select only chain `1` on **Side A** and only chain `3` on **Side B**. The panel should read **1 ↔ 3**. These numbers are chain identifiers.

## 3. Calculate contacts

Select **Next** to open **3 Interface analysis**. Set **Distance threshold** to **4.0 Å** and turn off **Include crystallographic waters**. Choose **Calculate interface contacts**. Under **Interaction types in preview and figures**, select **Geometric contact** and **Putative hydrogen bond** only.

## 4. Read the results

| Check in MolScope 1.0.0 | Expected result |
| --- | ---: |
| Distinct residue pairs for the selected types | 56 |
| Interface residues across both chains | 51 |
| Entries in **Results and log** | 60 |
| Minimum distance for `1:THR57` and `3:GLY59` | 2.618 Å |

A residue pair can meet more than one contact definition. For example, `1:THR57` and `3:GLY59` appear twice in the detailed table. Count distinct pairs when reporting the size of this contact set. The chain-based selection retains non-water components such as chlorophyll, so the 56 pairs include contacts involving cofactors.

A short distance identifies a candidate interaction. Assess the local geometry and the experimental model before assigning a hydrogen bond or drawing conclusions about binding.

## 5. Save the analysis

Choose **Save project** or press **Ctrl+S** and save a `.mscope` file. Use **Export image** to save a figure. For a reproducible methods record, retain the input file, MolScope version, structure state, chain IDs, distance threshold, water setting and interaction filters.

**Data source.** [PDB entry 5XNL](https://www.rcsb.org/structure/5XNL) · [Su et al., Science (2017)](https://doi.org/10.1126/science.aan0327) · [EMD-6741](https://www.ebi.ac.uk/emdb/EMD-6741). The example contains deposited coordinates. The density map is available separately from EMDB.

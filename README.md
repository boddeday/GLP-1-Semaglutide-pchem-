# GLP-1-Semaglutide-pchem-
# Structural and Interaction Comparison of Semaglutide vs. Native GLP-1 at GLP-1R

**Authors:** <Yukthika Boddeda> & <Camber Rohlfs>  
**Course / Lab:** <CHEM 4538/5538>

---

## Overview
This repository contains the structural visualization files and quantitative analysis scripts used to investigate how semaglutide's chemical modifications (**Ala8 → Aib8**, **Lys26** 
Lys26 fatty-diacid spacer chain,  **Lys34 → Arg34**) influence its interactions with the glucagon-like peptide-1 receptor (**GLP-1R**) compared to native human **GLP-1**.

---

## Repository Contents
* `glp1r_sema_vs_glp1.pse` — Saved PyMOL session containing the aligned `7KI0` and `6X18` structures, first-shell <4.0 A pocket selections, and highlighted modification sites.
* `<interaction_analysis.ipynb>` — Python / Google Colab notebook used to compute RMSD, per-residue Ca shifts, and receptor–ligand contact metrics.
* `figures/` — High-resolution PNG figures used in the presentation.

---

## Input Data & Structural Models
All structural coordinates are publicly available from the **RCSB Protein Data Bank** and are fetched automatically by our scripts:
1. **PDB ID `7KI0`:** Active-state cryo-EM structure of **semaglutide** bound to human **GLP-1R–Gs**.
   * `chain R`: GLP-1R receptor
   * `chain P`: Semaglutide peptide ligand
2. **PDB ID `6X18`:** Active-state cryo-EM structure of **native GLP-1** bound to human **GLP-1R–Gs**.
   * `chain R`: GLP-1R receptor
   * `chain P`: Native GLP-1 peptide ligand

---

## Software & Environment Requirements
* PyMOL Open-Source
*  Google Colab
* **Python Libraries:** `numpy, pandas, matplotlib>`

---

## Step-by-Step Reproducibility Instructions

### Part 1: Reproducing the 3D Structural Analysis in PyMOL

#### Option A: Open the Saved PyMOL Session (Fastest)
1. Launch **PyMOL**.
2. Open `glp1r_sema_vs_glp1.pse` via **File → Open...** (or run `load glp1r_sema_vs_glp1.pse` in the PyMOL command line).
3. All alignments, colors, yellow first-shell pocket highlights, and camera views will load immediately.

#### Option B: Rebuild from Raw PDB Files from Scratch
Run the following native PyMOL commands in order (or execute `run reproduce_pymol_figures.pml`):
```text
reinitialize
fetch 7ki0
fetch 6x18
bg_color white

# Display only GLP-1R (chain R) and peptide ligands (chain P)
hide everything
show cartoon, (7ki0 or 6x18) and (chain R or chain P)
color gray80, (7ki0 or 6x18) and chain R
color teal, 7ki0 and chain P
color magenta, 6x18 and chain P

# Superimpose receptors on C-alpha atoms (yields RMSD = 0.321 A)
align 7ki0 and chain R and polymer.protein and name CA, 6x18 and chain R and polymer.protein and name CA

# Highlight first-shell receptor pocket residues within 4.0 A in yellow
select rec_near_sema, (7ki0 and chain R) within 4.0 of (7ki0 and chain P)
select rec_near_glp1, (6x18 and chain R) within 4.0 of (6x18 and chain P)
show sticks, rec_near_sema or rec_near_glp1
color yellow, (rec_near_sema or rec_near_glp1) and sidechain

# Display side chains at modified peptide positions (8, 26, and 34)
show sticks, ((7ki0 or 6x18) and chain P and resi 8+26+34)

# Frame binding pocket and export 300 DPI image
zoom (7ki0 and chain P) or (6x18 and chain P), 8
set antialias, 2
set ray_trace_mode, 1
set ray_shadows, on
png sema_vs_glp1_pocket.png, width=2400, height=1600, dpi=300, ray=1

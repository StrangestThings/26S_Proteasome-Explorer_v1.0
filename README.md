# 26S_Proteasome-Explorer_v1.0
Interactive, offline-capable 3D structural reference atlas of the human 26S proteasome (Cryo-EM, PDB 6MSB) running from a single HTML file


# SCYRUS Proteasome Explorer 1.0

**An interactive, self-contained 3D structural reference atlas of the human 26S proteasome (*Homo sapiens*, Cryo-EM, PDB 6MSB).**

[![Version](https://img.shields.io/badge/version-1.0-59ede5?style=flat-square)](#)
[![PDB](https://img.shields.io/badge/PDB-6MSB-blue?style=flat-square)](https://doi.org/10.2210/pdb6msb/pdb)
[![EMDB](https://img.shields.io/badge/EMDB-EMD--9216-blue?style=flat-square)](https://www.ebi.ac.uk/emdb/EMD-9216)
[![Runtime](https://img.shields.io/badge/runtime-Single--File%20HTML%20%7C%20Offline-brightgreen?style=flat-square)](#quick-start)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

<!-- Optional: Add a screenshot of the main interface here -->
<!-- ![SCYRUS Proteasome Explorer 1.0 Interface](assets/preview.png) -->

---

## Overview

**SCYRUS Proteasome Explorer** is a zero-dependency, browser-based 3D molecular viewer and structural reference atlas dedicated to the human 26S proteasome. The entire application—3D coordinate meshes, sequence mappings, secondary-structure assignments, SASA values, color legends, and curated annotations—is bundled into a **single offline-capable HTML file**.

No server, installation, account, or internet connection is required (internet access is only needed when opening external literature or database links).

### Structural Dataset at a Glance

| Parameter | Value |
| :--- | :--- |
| **Structure** | Human 26S proteasome (single 19S regulatory particle), Cryo-EM |
| **Source Entry** | RCSB PDB `6MSB` / `EMD-9216` (Dong et al., *Nature* 2019) |
| **Reported Resolution** | 3.0 Å |
| **Proteasome Chains** | 46 (28 in 20S core + 18 in 19S regulator) |
| **Subunit Types** | 32 |
| **Modeled Residues** | 13,349 |
| **Protein Atoms** | 103,548 (heavy atoms; hydrogens absent) |
| **Auxiliary / Bound Layers** | 2 Ubiquitin chains (`u`, `w`), 4 ATP, 2 ADP, 5 Mg²⁺, 1 Zn²⁺ (Rpn11) |

---

## Key Features

* **Two Workflow Modes:**
  * **Explore:** Studio lighting and smooth automatic rotation for presentations and visual discovery.
  * **Research:** Paused motion, neutral lighting, and direct access to the **Inspect** panel for reproducible measurements.
* **Six Molecular Representations (Keys `1`–`6`):**
  1. **Surface** – Approximate solvent-excluded surface (1.4 Å probe).
  2. **SAS** – Solvent-accessible envelope colored by hydrophobicity.
  3. **Ribbon** – Secondary structure trace (α-helices, β-strands with C-terminal arrows, loops).
  4. **Residues** – Heavy-atom centroid beads scaled by atom count.
  5. **Spacefill** – Van der Waals packing spheres.
  6. **Atoms** – Individual heavy atoms and inferred intra-chain bonds.
* **Ten Color Schemes & Interactive Filtering:**
  * Subunit, Amino acid, Secondary structure (8 DSSP classes), Element, Hydrophobicity (Kyte–Doolittle, −4.5 to +4.5), Charge, Polarity, Chemical class, N→C position, and Accessibility (SASA, saturating at 160 Å²).
  * Click any swatch in **Key** to isolate/highlight specific categories, and toggle **Keep colors across views** for direct geometric comparisons.
* **Atlas & Dual-Numbered Sequence Strip:**
  * Instant search (`/`) by subunit name, gene symbol, alias, function, or UniProt accession (e.g., `β5`, `PSMB5`, `P28074`).
  * Compare proximal vs. distal 20S core copies using case-sensitive PDB author chain IDs (e.g., `R` vs. `r`).
  * Interactive sequence strip supporting both **PDB author** and canonical **UniProt** numbering with bidirectional hover synchronization.
* **Functional Anatomy & Oxidation Exposure:**
  * One-click highlights for all 6 catalytic Thr1 active sites (`β1 N/n`, `β2 O/o`, `β5 R/r`), ubiquitin receptors (`Rpn1`, `Rpn10`), `Rpn11` catalytic Zn²⁺, `AAA+` ATPase motor (`Rpt1`–`Rpt6`), `α`-gates, inner chamber, axial channel (12 Å), and 19S/20S interface contacts (4.5 Å).
  * **Oxidation & Exposure** tool ranking Cys, Met, and Tyr residues by whole-residue SASA (0–200 Å²) calculated in the intact deposited complex.
* **Quantitative Inspection & Geometry:**
  * **Residue lens** displaying dual identifiers, chemical class, DSSP assignment, SASA, and Kyte–Doolittle score.
  * **Distance**, **Angle**, and **Signed Dihedral** measurements always computed from the original deposited coordinates—even in **Exploded view**.
  * **Local environment** scanner (2–10 Å radius) with filters for *Neighbors*, *Other chains*, and *H-bond candidates* (N/O donor–acceptor screen, 2.4–3.5 Å).
* **Layers, Clipping & Publication-Ready Export:**
  * **Explode / Assemble** view separating the 19S regulator and the four 20S rings.
  * **Cut from front** clipping plane, global/per-chain opacity sliders, and isolation of bound nucleotides, ions, and ubiquitin.
  * High-resolution **PNG export** (2,048 px or 4,096 px longest edge) without UI clutter, supporting *White*, *Transparent*, *Black*, and *Deep space* backgrounds, WebGL 2 *Depth of field*, optional scale bar, and measurement/site markers.

---

## Quick Start

1. **Download** the latest release archive (`.zip`) from the [Releases](https://github.com/<USERNAME>/SCYRUS-Proteasome-Explorer/releases) page or clone this repository.
2. **Extract** all files into a local folder (keep the PDF manuals beside the HTML file for offline reference).
3. **Open** `SCYRUS-Proteasome-Explorer-1.0.html` by double-clicking it or via *File → Open* in a modern desktop browser (Chrome, Edge, Firefox, Safari) with JavaScript and hardware acceleration enabled.
   * *Note:* Avoid cloud previewers (e.g., Google Drive or GitHub raw views), which strip JavaScript and WebGL execution.

### Essential Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `/` | Open Atlas search (`Enter` selects first match) |
| `1` – `6` | Switch molecular view (Surface, SAS, Ribbon, Residues, Spacefill, Atoms) |
| `+` / `-` | Zoom in / out |
| `Arrow keys` | Rotate model (when canvas has focus via `Tab`) |
| `Space` | Pause / resume automatic rotation |
| `Enter` | Select previewed chain or return from selection |
| `Esc` | Step back / close key or lens / exit full screen |

---

## Repository Contents

```text
SCYRUS-Proteasome-Explorer/
├── SCYRUS-Proteasome-Explorer-1.0.html                 # Main standalone 3D web application
├── SCYRUS-Proteasome-Explorer-1.0-Help-DE-EN.html      # Bilingual interactive help & reference
├── SCYRUS-Proteasome-Explorer-1.0-User-Manual.pdf      # English User Manual (18 pages)
├── SCYRUS-Proteasome-Explorer-1.0-Benutzerhandbuch.pdf # German User Manual (18 pages)
├── CITATION.cff                                        # Citation metadata
├── LICENSE                                             # MIT License & data attribution
└── README.md                                           # Project documentation

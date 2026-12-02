<html>
<body>
<!--StartFragment--><h1><span>Peptide Descriptors</span></h1><h2><span>1. Overview</span></h2><p><span>This page documents the peptide descriptors calculated using the </span><a href="https://github.com/althonos/peptides.py"><code><span>peptides</span></code></a><span> Python library.</span></p><p><span>The dataset contains </span><strong><span>102 numerical descriptors divided into 17 descriptor groups</span></strong><span>. Each descriptor represents a numerical property or a combination of physicochemical, structural or sequence-related properties of amino acids.</span></p><p><span>The original column names are preserved exactly as returned by the library. This documentation is intended as a reference for understanding the existing descriptors. It does not modify the dataset or perform feature selection or dimensionality reduction.</span></p><h2><span>2. Descriptor Groups</span></h2><h3><span>2.1. Atchley Factors (AF1–AF5)</span></h3><p><strong><span>Columns:</span></strong><span> </span><code><span>AF1</span></code><span>, </span><code><span>AF2</span></code><span>, </span><code><span>AF3</span></code><span>, </span><code><span>AF4</span></code><span>, </span><code><span>AF5</span></code></p><p><span>Atchley Factors were derived using multivariate analysis of 494 physical properties of the 20 amino acids.</span></p><p><span>They represent five main dimensions:</span></p>
Descriptor | Meaning
-- | --
AF1 | Polarity, accessibility and hydrophobicity
AF2 | Propensity for secondary structure
AF3 | Molecular size
AF4 | Codon composition
AF5 | Electrostatic charge

<h2><span>4. Important Notes</span></h2><ul><li><p><span>All original descriptor column names are preserved.</span></p></li><li><p><span>Each descriptor is calculated using the </span><code><span>peptides</span></code><span> Python library.</span></p></li><li><p><span>Descriptor components belonging to the same group should not automatically be interpreted as independent physical measurements.</span></p></li><li><p><span>Some descriptor systems provide only a general interpretation of their components, rather than a precise individual interpretation.</span></p></li><li><p><span>This page documents the descriptors and does not perform feature selection, normalization, dimensionality reduction or PCA.</span></p></li><li><p><span>The exact definitions should be checked against the installed library version when necessary.</span></p></li></ul><h2><span>5. References</span></h2><ul><li><p><a href="https://github.com/althonos/peptides.py"><span>Peptides.py – GitHub repository</span></a></p></li><li><p><a href="https://peptides.readthedocs.io/"><span>Peptides.py – Documentation</span></a></p></li><li><p><span>Atchley et al. (2005), </span><em><span>Solving the protein sequence metric problem</span></em><span>.</span></p></li><li><p><span>Kidera et al. (1985), </span><em><span>Statistical Analysis of the Physical Properties of the 20 Naturally Occurring Amino Acids</span></em><span>.</span></p></li><li><p><span>Georgiev (2009), </span><em><span>Interpretable Numerical Descriptors of Amino Acid Space</span></em><span>.</span></p></li><li><p><span>Barley et al. (2018), </span><em><span>Improved Descriptors for the Quantitative Structure–Activity Relationship Modeling of Peptides and Proteins</span></em><span>.</span></p></li></ul><!--EndFragment-->
</body>
</html># Peptide Descriptors

## 1. Overview

This page documents the peptide descriptors calculated using the [`[peptides](https://github.com/althonos/peptides.py)`](https://github.com/althonos/peptides.py) Python library.

The dataset contains **102 numerical descriptors divided into 17 descriptor groups**. Each descriptor represents a numerical property or a combination of physicochemical, structural or sequence-related properties of amino acids.

The original column names are preserved exactly as returned by the library. This documentation is intended as a reference for understanding the existing descriptors. It does not modify the dataset or perform feature selection or dimensionality reduction.

## 2. Descriptor Groups

### 2.1. Atchley Factors (AF1–AF5)

**Columns:** `AF1`, `AF2`, `AF3`, `AF4`, `AF5`

Atchley Factors were derived using multivariate analysis of 494 physical properties of the 20 amino acids.

They represent five main dimensions:

| Descriptor | Meaning |
|---|---|
| AF1 | Polarity, accessibility and hydrophobicity |
| AF2 | Propensity for secondary structure |
| AF3 | Molecular size |
| AF4 | Codon composition |
| AF5 | Electrostatic charge |

Each value represents the average Atchley factor for the amino acids in the peptide.

### 2.2. BLOSUM Indices (BLOSUM1–BLOSUM10)

**Columns:** `BLOSUM1`–`BLOSUM10`

BLOSUM indices are derived from the BLOSUM62 substitution matrix and physicochemical properties of amino acids.

They describe amino-acid relationships using numerical indices obtained through a VARIMAX analysis.

The ten components represent different dimensions of amino-acid properties. Individual components do not have simple standalone physical interpretations.

### 2.3. Cruciani Properties (PP1–PP3)

**Columns:** `PP1`, `PP2`, `PP3`

Cruciani properties are based on principal component scores derived from interactions between amino-acid residues and different chemical groups, also called probes.

These probes include charged ions and chemical groups such as methyl and hydroxyl groups.

The three components summarize different dimensions of these molecular interactions.

### 2.4. FASGAI Vectors (F1–F6)

**Columns:** `F1`–`F6`

FASGAI stands for *Factor Analysis Scales of Generalized Amino Acid Information*.

These descriptors represent several characteristics of amino acids:

- Hydrophobicity
- Alpha-helix and turn propensities
- Molecular bulk
- Amino-acid composition
- Local flexibility
- Electronic properties

The six components provide a numerical representation of these properties.

### 2.5. Kidera Factors (KF1–KF10)

**Columns:** `KF1`–`KF10`

Kidera Factors were derived through multivariate analysis of 188 physical properties of amino acids.

| Descriptor | Meaning |
|---|---|
| KF1 | Helix / bend preference |
| KF2 | Side-chain size |
| KF3 | Extended structure preference |
| KF4 | Hydrophobicity |
| KF5 | Double-bend preference |
| KF6 | Partial specific volume |
| KF7 | Flat extended structure preference |
| KF8 | Occurrence in alpha regions |
| KF9 | pK-C |
| KF10 | Surrounding hydrophobicity |

### 2.6. MS-WHIM Scores (MSWHIM1–MSWHIM3)

**Columns:** `MSWHIM1`, `MSWHIM2`, `MSWHIM3`

MS-WHIM descriptors are derived from 36 electrostatic potential properties associated with the three-dimensional structures of the 20 natural amino acids.

They provide a numerical representation of molecular surface and electrostatic characteristics.

The three components describe different dimensions of these properties.

### 2.7. E Descriptors (E1–E5)

**Columns:** `E1`, `E2`, `E3`, `E4`, `E5`

These five components are included in the descriptor output returned by the `peptides` library.

Their precise definition and component-level interpretation should be verified against the documentation for the installed library version before assigning physical meanings to individual components.

### 2.8. Physical Descriptors (PD1–PD2)

**Columns:** `PD1`, `PD2`

Physical descriptors were developed as an improvement over existing PCA-derived amino-acid descriptors, including Z-scales, MS-WHIM and T-scales.

| Descriptor | Meaning |
|---|---|
| PD1 | Residue volume |
| PD2 | Hydrophilicity |

### 2.9. PRIN Components (PRIN1–PRIN3)

**Columns:** `PRIN1`, `PRIN2`, `PRIN3`

PRIN components were constructed using Principal Component Analysis (PCA) on different amino-acid properties.

| Descriptor | Meaning |
|---|---|
| PRIN1 | Hydrophobicity |
| PRIN2 | Residue size |
| PRIN3 | Amino-acid pK values |

These are descriptors already provided by the library; they are not PCA results calculated in this project.

### 2.10. ProtFP Descriptors (ProtFP1–ProtFP8)

**Columns:** `ProtFP1`–`ProtFP8`

ProtFP descriptors were constructed from a large initial selection of amino-acid indices obtained from the AAindex database.

They provide a numerical representation of amino-acid properties for protein descriptor-based modelling.

The descriptor set is described as a whole; individual components do not have a simple standalone physical interpretation.

### 2.11. Sneath Vectors (SV1–SV4)

**Columns:** `SV1`, `SV2`, `SV3`, `SV4`

Sneath vectors were obtained through PCA applied to the phi coefficient, using binary representations of 134 physical and chemical amino-acid properties.

| Descriptor | Meaning |
|---|---|
| SV1 | Mainly aliphatic properties |
| SV2 | Putative representation of the number of reactive groups |
| SV3 | Aromatic properties |
| SV4 | Uncertain interpretation |

### 2.12. ST-scales (ST1–ST8)

**Columns:** `ST1`–`ST8`

ST-scales were developed using 827 properties of amino acids.

These properties mainly include:

- Constitutional properties
- Topological properties
- Geometrical properties
- Hydrophobic properties
- Electronic properties
- Steric properties

The eight components represent different dimensions of this descriptor system. Individual component interpretations are not specified here.

### 2.13. SVGER Descriptors (SVGER1–SVGER11)

**Columns:** `SVGER1`–`SVGER11`

SVGER descriptors were developed using three types of molecular descriptors calculated for the 20 proteinogenic amino acids.

| Components | Description |
|---|---|
| SVGER1–SVGER6 | Geometrical descriptors |
| SVGER7–SVGER9 | Eigenvalue descriptors |
| SVGER10–SVGER11 | Randić descriptors |

These descriptors represent structural and mathematical characteristics of amino acids.

### 2.14. T-scales (T1–T5)

**Columns:** `T1`–`T5`

T-scales are based on 67 topological descriptors of amino acids.

They describe molecular topology using the connectivity of amino-acid structures, without explicitly considering their three-dimensional properties.

The five components represent different dimensions of this topological descriptor system.

### 2.15. VHSE-scales (VHSE1–VHSE8)

**Columns:** `VHSE1`–`VHSE8`

VHSE stands for *Vectors of Hydrophobic, Steric and Electronic properties*.

These descriptors were derived using PCA on 50 physicochemical variables of amino acids.

| Descriptor | Meaning |
|---|---|
| VHSE1–VHSE2 | Hydrophobic properties |
| VHSE3–VHSE4 | Steric properties |
| VHSE5–VHSE8 | Electronic properties |

### 2.16. VSTPV Descriptors (VSTPV1–VSTPV6)

**Columns:** `VSTPV1`–`VSTPV6`

VSTPV stands for *Vector of Structural and Topological Variables*.

These descriptors were derived using PCA on 85 structural variables of 166 amino acids.

They provide a numerical representation of structural and topological amino-acid properties.

### 2.17. Z-scales (Z1–Z5)

**Columns:** `Z1`–`Z5`

Z-scales were developed using physicochemical properties of amino acids, including NMR and thin-layer chromatography (TLC) data.

| Descriptor | Meaning |
|---|---|
| Z1 | Lipophilicity |
| Z2 | Steric properties, including steric bulk and polarizability |
| Z3 | Electronic properties, including polarity and charge |
| Z4 | Electronegativity, heat of formation, electrophilicity and hardness |
| Z5 | Electronegativity, heat of formation, electrophilicity and hardness |

## 3. Descriptor Summary

The dataset contains 102 descriptors from 17 descriptor groups.

| Descriptor group | Number of components |
|---|---:|
| Atchley Factors | 5 |
| BLOSUM Indices | 10 |
| Cruciani Properties | 3 |
| FASGAI Vectors | 6 |
| Kidera Factors | 10 |
| MS-WHIM Scores | 3 |
| E Descriptors | 5 |
| Physical Descriptors | 2 |
| PRIN Components | 3 |
| ProtFP Descriptors | 8 |
| Sneath Vectors | 4 |
| ST-scales | 8 |
| SVGER Descriptors | 11 |
| T-scales | 5 |
| VHSE-scales | 8 |
| VSTPV Descriptors | 6 |
| Z-scales | 5 |
| **Total** | **102** |

## 4. Important Notes

- All original descriptor column names are preserved.
- Each descriptor is calculated using the `peptides` Python library.
- Descriptor components belonging to the same group should not automatically be interpreted as independent physical measurements.
- Some descriptor systems provide only a general interpretation of their components, rather than a precise individual interpretation.
- This page documents the descriptors and does not perform feature selection, normalization, dimensionality reduction or PCA.
- The exact definitions should be checked against the installed library version when necessary.

## 5. References

- [[Peptides.py – GitHub repository](https://github.com/althonos/peptides.py)](https://github.com/althonos/peptides.py)
- [[Peptides.py – Documentation](https://peptides.readthedocs.io/)](https://peptides.readthedocs.io/)
- Atchley et al. (2005), *Solving the protein sequence metric problem*.
- Kidera et al. (1985), *Statistical Analysis of the Physical Properties of the 20 Naturally Occurring Amino Acids*.
- Georgiev (2009), *Interpretable Numerical Descriptors of Amino Acid Space*.
- Barley et al. (2018), *Improved Descriptors for the Quantitative Structure–Activity Relationship Modeling of Peptides and Proteins*.
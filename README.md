# Detecting European Eels (*Anguilla anguilla*) in North London Using Molecular Methods: qPCR versus LAMP

---

## Overview

This repository contains all data files and analysis scripts used in a dissertation comparing quantitative PCR (qPCR) and loop-mediated isothermal amplification (LAMP) for the detection of European eel (*Anguilla anguilla*) environmental DNA (eDNA) in North London.

All analyses were performed in Python 3 using Google Colab. Scripts are provided as Jupyter notebooks (.ipynb) and can be run directly in Google Colab or locally with the dependencies listed below.

---

## Repository Contents

### Notebooks

| File | Description |
|------|-------------|
| `Standard_curve.ipynb` | Extracts qPCR and LAMP well data from QuantStudio PDF exports, cleans and structures the data, generates standard curves with linear regression, and calculates slope, R², and amplification efficiency for both primer sets and both ST1–ST6 and ST1–ST4 ranges |
| `Melt_Curve.ipynb` | Generates melt curve plots (-dF/dT vs temperature) for qPCR (D-loop and cytochrome b) and LAMP assays, and produces melt temperature scatter plots for specificity analysis |

### Data Files

| File | Description |
|------|-------------|
| `Cleaned_qPCR_Data_Full.csv` | Cleaned well-level qPCR data extracted from the QuantStudio 7 Pro PDF export, including Cq values, Amp Status, and Melt Temperature for D-loop and cytochrome b standards |
| `Cleaned_LAMP_Data_Full.csv` | Cleaned well-level LAMP data extracted from the QuantStudio 7 Pro PDF export, including Cq (pseudo-cycle), Amp Status, and Melt Temperature for the D-loop dilution series |
| `qpcr_melt_data.csv` | Raw fluorescence derivative (-dF/dT) melt curve data exported from QuantStudio for qPCR reactions, used for melt curve plotting |
| `lamp_melt_data.csv` | Raw fluorescence derivative (-dF/dT) melt curve data exported from QuantStudio for LAMP reactions, used for melt curve plotting |

### Source PDFs

| File | Description |
|------|-------------|
| `qpcr_regenerated.pdf` | Original QuantStudio 7 Pro PDF export for the qPCR run, used as input for automated data extraction in Standard_curve.ipynb |
| `LAMP_regenerated.pdf` | Original QuantStudio 7 Pro PDF export for the LAMP run, used as input for automated data extraction in Standard_curve.ipynb |

---

## Methods Summary

### qPCR
- Instrument: Applied Biosystems QuantStudio 7 Pro
- Chemistry: SYBR Green
- Primer sets: D-loop (AngAng_qPCRDloop_F/R, designed in this study) and cytochrome b (Aangcytb1F/R; Weldon et al., 2020)
- Standard curve: six-point ten-fold serial dilution, 3,000,000–30 copies per reaction (3 µL template volume)
- Positive call criteria: Cq < 38 AND melt peak within ±1.5°C of reference Tm

### LAMP
- Instrument: Applied Biosystems QuantStudio 7 Pro (isothermal mode)
- Mastermix: OptiGene GspSSD2.0 (ISO-004)
- Primer set: D-loop four-primer set (Spielmann et al., 2019)
- Standard curve: six-point ten-fold serial dilution, 5,000,000–50 copies per reaction (5 µL template volume)
- Positive call criteria: amplification before 55 min AND melt peak within ±1.5°C of reference Tm (83.3°C)

---

## Key Results

| Assay | LOD3 (copies/reaction) | R² (ST1–ST4) | Efficiency (ST1–ST4) |
|-------|------------------------|--------------|----------------------|
| qPCR D-loop | 3,000 | 0.984 | 91.1% |
| qPCR Cytochrome b | 300 | 0.989 | 104.6% |
| LAMP D-loop | 50,000 | 0.945 | — |

qPCR achieved a one-log lower limit of detection than LAMP. The D-loop qPCR primer set was selected as the preferred assay for future environmental sample analysis on the basis of its specificity across the full dilution range.

---

## Dependencies

Install the required Python packages before running the notebooks:

```bash
pip install pdfplumber pandas numpy matplotlib seaborn scipy adjustText
```

Or in Google Colab, run at the top of each notebook:

```python
!pip install pdfplumber adjustText -q
```

---

## How to Run

1. Clone or download this repository.
2. Upload all files to your Google Drive or local working directory.
3. Open `Standard_curve.ipynb` in Google Colab or Jupyter.
4. Ensure the PDF source files and CSV data files are in the same directory as the notebook.
5. Run all cells in order.
6. Repeat for `Melt_Curve.ipynb`.

---

## References

- Spielmann, G. et al. (2019) Food Control, 101, pp. 156–162. https://doi.org/10.1016/j.foodcont.2019.02.022
- Weldon, L. et al. (2020) Environmental DNA, 2(4), pp. 587–600. https://doi.org/10.1002/edn3.91

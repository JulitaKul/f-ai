# f-ai
F-AI: Fluorescence Image Analyzer (v1.1.0)
# F-AI — Fluorescence Image Analyzer

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Browser-based tool for quantitative fluorescence microscopy image analysis.  
No installation. No data upload. All processing runs locally in your browser.

> **Important — version 1.1.0 (November 2026).** Versions 0.1.0–0.1.2 contained segmentation errors:
> nuclei were thresholded on the grayscale composite instead of the nuclear (DAPI) channel, and the
> "membrane ring" and "cytoplasm" compartments were placed outside the cells. Ratios (M/C, N/C) and
> localization calls obtained with v0.1.x are not reliable. Please re-analyze your images with v1.1.0.
> Details: [CHANGELOG.md](CHANGELOG.md).

**Intended use:** rapid, installation-free screening and quality control of fluorescence images, and teaching.
Quantitative conclusions should be confirmed with established platforms (CellProfiler, Fiji, Cellpose, or
commercial software).

---

## Live application

**[Launch F-AI →](https://julitakul.github.io/fluorescent-ai/)**

Or download `index.html` from this repository and open it in your browser.

---

## What it does

F-AI segments nuclei and cells in multichannel fluorescence microscopy images and computes per-cell
quantitative metrics: the ring-to-cytoplasm intensity ratio (M/C ratio), the nucleus-to-cytoplasm ratio
(N/C ratio), and a subcellular localization class.

**Analysis pipeline (v1.1.0):**
1. Background subtraction with a minimum filter (flat-kernel approximation of rolling-ball subtraction)
2. Nucleus detection: Otsu thresholding of the nuclear channel (default blue/DAPI), hole filling, minimum nuclear area
3. Cell bodies: signal-channel foreground (pixels > factor × Otsu), each pixel assigned to the nearest nucleus
   along an in-mask (geodesic) path; cells touching the image border are excluded
4. Compartments: an inner cortical ring (default 8 px inside the cell boundary); cytoplasm = cell − nucleus − ring
5. Per-cell intensity measurement (nucleus, ring, cytoplasm, background) and M/C and N/C ratios
   (reported as NA when the cytoplasm is empty or at background)
6. Rule-based localization classification with confidence scoring

The tool uses classical, deterministic image analysis; no machine-learning model is used.

**Localization classes returned:**
- Plasma membrane — M/C ratio > 1.4
- Nucleus — N/C ratio > 1.5
- Cytoplasm — M/C and N/C both near 1.0
- Mitochondria-like — high cytoplasmic texture score
- Uncertain — confidence below 0.55

Note: with a stain that labels both cortex and cytoplasm (e.g. phalloidin), most cells are expected to be "uncertain".

---

## How to use

1. Open the live link above in any modern browser (Chrome, Firefox, Edge, Safari)
2. Upload a JPG or PNG fluorescence image by clicking or drag and drop
3. Choose the signal channel and the nuclear channel; adjust ring width, cell threshold factor and maximal reach if needed
4. Click **Analyze image**
5. Inspect the segmentation overlay (always check it) and the M/C heatmap
6. Download the results as CSV (the file records the version and all parameters)

No account, no login, no installation required.  
Your images never leave your computer.

---

## Supported formats

| Format | Supported |
|--------|-----------|
| JPG / JPEG | ✓ |
| PNG | ✓ |
| TIFF | — not supported in browsers |

If your microscope exports TIFF files, open them in FIJI and save as PNG
via File → Save As → PNG before uploading.

---

## Output

- Segmentation overlay — cell boundaries in white, inner cortical ring in yellow, nuclei in magenta
- M/C heatmap — each cell coloured by its M/C ratio (blue = low, red = high)
- Per-cell results table — M/C ratio, N/C ratio, area, localization class, confidence
- CSV download — per-cell metrics including nucleus, ring and cytoplasm areas, ready for GraphPad Prism, R or Excel

---

## Limitations

- Nuclei are detected by a global Otsu threshold; dimly stained nuclei may be missed, and cells without a detected nucleus are not analyzed
- Boundaries between touching cells are approximated by geodesic partition from the nuclei
- Compartments are geometric (fixed-width ring); M/C and N/C depend on ring width and cell spreading
- 2D, 8-bit JPG/PNG images, downsampled to 600 px on the longest side

---

## Citation
Kulbacka J., Szlasa W., Kulbacki M. (2026). F-AI: Fluorescence Image Analyzer (v1.1.0). GitHub. https://github.com/JulitaKul/f-ai

Archived v1.1.0 (software, data and analysis scripts): https://doi.org/10.5281/zenodo.24778689

Earlier version: v0.1.2, DOI: 10.5281/zenodo.19597282 (superseded, see the notice above).

---

## Funding

This research was funded by the European Union (NextGenerationEU) as part of the National Recovery and Resilience Plan, supported by the Medical Research Agency. 
Project number KPOD.07.07-IW.07-0072/24 (PI: J. Kulbacka). Acronym: Onko-SPARK.

---
## Contact

Julita Kulbacka  
Department of Molecular and Cellular Biology, 
Faculty of Pharmacy  
Wroclaw Medical University, Poland  
julita.kulbacka@umw.edu.pl

---
## License

MIT — free for academic and non-commercial use.

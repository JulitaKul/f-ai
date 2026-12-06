# Changelog — F-AI

## v1.1.0 — November 2026

Corrected release. Versions 0.1.0–0.1.2 are referred to as "version 1.0" in the manuscript
submitted to Cytometry Part A; this release is "version 1.1".

### Fixed
- **Nuclear segmentation:** Otsu threshold is now applied to the nuclear channel (default blue/DAPI).
  In v0.1.x it was applied to the grayscale composite, so in DAPI/phalloidin images the "nuclei" were whole fluorescent cell bodies.
- **Cell segmentation:** cell bodies are segmented in the signal channel (pixels > 0.5 × Otsu) and each pixel is assigned
  to the nucleus with the shortest in-mask (geodesic) path, up to 150 px. In v0.1.x the cell was the object dilated by
  ring + dilation width (8 + 18 px), with pixels assigned to the nearest centroid.
- **Membrane/cortex ring:** an 8-px band **inside** the cell boundary (v0.1.x: a band outside the segmented object).
- **Cytoplasm:** cell − nucleus − ring (v0.1.x: a band 8–26 px outside the object, mostly background).
- **Ratios with empty cytoplasm:** reported as NA (v0.1.x: set to 1).
- **Background normalization:** by the global maximum (v0.1.x: maximum of the first 50,000 pixels).
- **Image-level median:** true median of analyzable cells (v0.1.x: upper-middle element, fallback values included).

### Added
- Nuclear-channel selector, cell threshold factor, maximal reach, option to exclude border cells.
- CSV columns: nucleus, ring and cytoplasm areas; version; all parameters.
- Footer states that no machine-learning model is used.

### Recommendation
Results (M/C, N/C, localization calls, cell areas) obtained with v0.1.x should be re-analyzed with v1.1.0.

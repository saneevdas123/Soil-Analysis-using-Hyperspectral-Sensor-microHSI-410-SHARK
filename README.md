<div align="center">

# 🌱 Soil Hyperspectral Analysis

### UAV hyperspectral imaging → soil property maps, management zones, and explainable AI

**Corning microHSI 410 SHARK · VNIR 400–1000 nm · 150 bands**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/soil-hsi-analysis/blob/main/soil_hsi_analysis.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6-F7931E?logo=scikitlearn&logoColor=white)
![SHAP](https://img.shields.io/badge/XAI-SHAP%200.46-8A2BE2)
![Spectral](https://img.shields.io/badge/Spectral%20Python-0.23.1-2E8B57)
![Platform](https://img.shields.io/badge/runs%20on-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

<img src="docs/images/overview_maps.jpg" alt="Seven maps of the same UAV flight strip: true-colour RGB, soil mask, relative SOC, relative moisture, K-means zones, RX anomaly and spectral heterogeneity" width="100%">

<sub>One 5000 × 682 px flight strip, seven views. From left: true colour, analysed soil pixels, relative organic carbon, relative moisture, five K-means management zones, RX anomalies and local heterogeneity.</sub>

</div>

---

## 📖 Table of contents

- [Overview](#-overview)
- [Key features](#-key-features)
- [Pipeline](#-pipeline)
- [Results gallery](#-results-gallery)
- [Getting started](#-getting-started)
- [Input data](#-input-data)
- [Outputs](#-outputs)
- [Methods in detail](#-methods-in-detail)
- [Accuracy and limitations](#%EF%B8%8F-accuracy-and-limitations)
- [Calibrating with lab samples](#-calibrating-with-lab-samples)
- [Troubleshooting](#-troubleshooting)
- [Project structure](#-project-structure)
- [Roadmap](#-roadmap)
- [Citation](#-citation)
- [License](#-license)

---

## 🔭 Overview

This repository contains an end-to-end, single-notebook pipeline for **characterising bare soil from a UAV-acquired hyperspectral cube**. It takes a raw ENVI cube from a **Corning microHSI 410 SHARK** VNIR sensor and produces:

- 🗺️ **Relative maps of 7 soil properties**: organic carbon, clay, moisture, iron oxides, CEC, pH and total nitrogen
- 📊 **7 spectral indices** tuned for soil
- 🧩 **Unsupervised management zones** ready for targeted soil sampling
- 🔍 **SHAP explanations** showing which wavelengths drive each map
- 🧪 **Advanced spectral analytics**: PCA, RX anomaly detection, Spectral Angle Mapper, continuum-removed iron-mineral band depths and more

The pipeline is built to be **robust to real-world field data**. It auto-detects reversed band order, works on raw digital numbers (DN), NUC-corrected or reflectance input, and processes the cube in memory-mapped tiles so it never has to load the full cube into RAM.

> **Design principle: be honest about what the data can say.** Without a white reference panel or lab samples, absolute nutrient values cannot be reliably recovered from VNIR data. So instead of inventing numbers, the pipeline reports **scale-invariant relative scores (0–100 percentile within the scene)**. These are still directly useful for zoning and sampling, and it includes a [calibration template](#-calibrating-with-lab-samples) to convert them into absolute values once lab data is available.

---

## ✨ Key features

| | Feature | Why it matters |
|---|---|---|
| 🔄 | **Automatic band-order detection** | Some Corning files store bands in scan order (1000 → 400 nm). A physical sanity test (R₈₀₀ ≥ R₆₇₀) catches and fixes this automatically. |
| 📐 | **Calibration-free preprocessing** | Per-pixel mean normalisation + Savitzky–Golay smoothing + SNV keeps spectral *shape* and removes dependence on absolute radiometry. |
| 🧠 | **RAM-aware tiling** | Tile size is computed from available memory, so the same notebook runs on a laptop or a High-RAM Colab instance. |
| 🎭 | **Diagnostic soil mask** | Removes vegetation (NDVI > 0.25), shadow and saturation with thresholds learned from the scene itself, and reports exactly how many pixels each filter removed. |
| 🔬 | **Explainable AI** | Random Forest surrogates + SHAP (global bar, beeswarm and single-pixel explanations) show which wavelengths each map responds to. |
| 🗺️ | **Georeferenced output** | Uses the per-pixel IGM file so every map is plotted in geographic coordinates. |
| 🖼️ | **Publication-ready figures** | Every figure is saved at **800 DPI**. |
| 🧾 | **Machine-readable reports** | A summary CSV and a plain-text report are written alongside the figures. |

---

## 🧭 Pipeline

```mermaid
flowchart LR
    A[ENVI cube<br/>.hsi + .hdr] --> B[Band-order<br/>auto-detect]
    I[IGM file<br/>lon / lat] --> G
    B --> C[Preprocess<br/>normalise · smooth · SNV]
    C --> D[Soil mask<br/>veg · shadow · saturation]
    D --> E[7 spectral<br/>indices]
    D --> F[7 relative<br/>soil properties]
    F --> S[SHAP<br/>explainability]
    D --> P[PCA]
    P --> K[K-means<br/>zones]
    P --> H[Heterogeneity]
    D --> R[RX anomaly · SAM ·<br/>band depths · red-edge]
    E & F & S & K & H & R --> G[Georeferenced maps<br/>CSV + text report]
```

| Step | Notebook section | What happens |
|:---:|---|---|
| 1 | Install dependencies | Pins `spectral` and `shap`; prints all library versions |
| 2 | Mount Google Drive | Finds the cube, header and IGM in `MyDrive/HSI_Soil/` (prefers `*_vnir_nuc` if present) |
| 3 | Open cube | Memory-mapped ENVI read with `spectral` |
| 4 | Tile sizing | Picks rows-per-tile from free RAM |
| 5 | Load IGM | Reads per-pixel coordinates; handles 2- or 3-band IGMs |
| 6 | Band order + preprocessing | Reverse check, good-band window 420–980 nm, normalisation, smoothing, SNV |
| 7 | Plot defaults | 800 DPI `savefig`, aspect-correct map helper |
| 8 | RGB quicklook | Full-resolution true colour (R 670 / G 550 / B 490 nm) |
| 9 | Soil mask | Adaptive thresholds and a pixel-by-pixel breakdown |
| 10 | Mean spectrum | 5,000 sampled soil spectra with Fe³⁺, hematite, goethite and water features annotated |
| 11 | Spectral indices | BSI, NDI, RI, IO Ratio, Brightness, NDWI₉₇₀, CRWB₉₇₀ |
| 12 | Soil properties | Relative SOC, Clay, Moisture, FeOx, CEC, pH, Total N |
| 13–14 | SHAP | Global + local explanations |
| 15–21 | Advanced analytics | PCA, K-means, RX, red-edge slope, SAM, band depths, heterogeneity |
| 22 | Reports | `soil_analysis_summary.csv` + `soil_analysis_report.txt` |
| 23 | Calibration template | `fit_local_model()` for lab data (PLSR) |

---

## 🖼️ Results gallery

<table>
<tr>
<td width="50%"><img src="docs/images/mean_spectrum.png" alt="Mean soil spectrum with 10–90 percentile band and annotated absorption features"><br><sub><b>Mean soil spectrum</b> with the 10–90 % envelope and key VNIR absorption features.</sub></td>
<td width="50%"><img src="docs/images/zone_spectra.png" alt="Mean spectrum for each of the five K-means zones"><br><sub><b>Zone spectra:</b> the mean signature of each K-means management zone.</sub></td>
</tr>
<tr>
<td><img src="docs/images/shap_soc.png" alt="SHAP wavelength importance for soil organic carbon"><br><sub><b>Global SHAP:</b> wavelengths that drive the relative SOC map.</sub></td>
<td><img src="docs/images/local_shap_soc.png" alt="Local SHAP explanation for the highest-SOC pixel"><br><sub><b>Local SHAP:</b> why one pixel scored highest for SOC.</sub></td>
</tr>
</table>

<img src="docs/images/pca.jpg" alt="Five principal component maps with their spectral loadings" width="100%">
<sub><b>PCA:</b> the first five components (90.6 %, 6.5 %, 0.7 %, 0.5 % and 0.4 % of variance), with their spatial patterns on top and spectral loadings below.</sub>

<img src="docs/images/band_depths.jpg" alt="Continuum-removed band depth maps for hematite, goethite and FeO+OH" width="100%">
<sub><b>Iron-mineral band depths:</b> continuum-removed depth at 530 nm (hematite), 670 nm (goethite) and 900 nm (FeO + OH).</sub>

### Example run

| Metric | Value |
|---|---|
| Cube | 5000 lines × 682 samples × 150 bands (float32, BIP) |
| Wavelengths used | 140 bands, 421.5–977.4 nm |
| Pixels analysed as soil | **1,393,689 of 3,410,000 (40.9 %)** |
| Removed as vegetation / shadow / saturation | 58.3 % / 1.7 % / 0.9 % |
| PCA variance (PC1 + PC2) | 97.1 % |

---

## 🚀 Getting started

### Option A: Google Colab (recommended)

1. Click the **Open in Colab** badge at the top of this page.
2. Go to **Runtime → Change runtime type** and choose **High-RAM**. A GPU (T4 or L4) is optional; it only speeds up SHAP on very large samples.
3. Put your data in Google Drive under `MyDrive/HSI_Soil/` (see [Input data](#-input-data)).
4. Choose **Runtime → Run all** and allow Drive access when asked.

Results are written to `MyDrive/HSI_Soil/results/`.

### Option B: Run locally

```bash
git clone https://github.com/YOUR-USERNAME/soil-hsi-analysis.git
cd soil-hsi-analysis
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab soil_hsi_analysis.ipynb
```

When running locally, skip the `google.colab` drive-mount cell and set `DRIVE_DIR` to the folder that holds your data:

```python
DRIVE_DIR  = "/path/to/HSI_Soil"
RESULT_DIR = os.path.join(DRIVE_DIR, "results")
```

### Hardware

| Cube size | RAM | Notes |
|---|---|---|
| ~1 GB (5000 × 682 × 150) | 12 GB+ comfortable | Fits in a single tile on High-RAM Colab |
| Larger | Any | Tiling scales automatically; it is just slower |

---

## 📂 Input data

Place these files together in one folder (`MyDrive/HSI_Soil/` on Colab):

```
HSI_Soil/
├── <scene>_vnir.hsi          # ENVI binary cube           (required)
├── <scene>_vnir.hdr          # ENVI header w/ wavelengths (required)
├── <scene>_vnir_igm          # per-pixel geolocation       (optional)
├── <scene>_vnir_igm.hdr      # IGM header                  (optional)
└── <scene>_vnir_nuc.hsi/.hdr # NUC-corrected cube          (optional, preferred)
```

- The notebook automatically prefers `*_vnir_nuc.hdr` / `*_vnirNuc.hdr` when `USE_NUC = True`.
- Without an IGM, maps are drawn in pixel coordinates instead of longitude and latitude.
- Raw DN, NUC-corrected and reflectance cubes all work, because preprocessing only relies on spectral shape.

> ⚠️ **Hyperspectral cubes are not stored in this repository.** They are large (≈1 GB per scene) and are excluded by `.gitignore`.

---

## 📦 Outputs

All figures are saved as 800 DPI PNG files in `results/`:

| Group | Files |
|---|---|
| **Quicklooks** | `00_rgb_FULL_RESOLUTION.png` · `02_soil_mask.png` · `03_mean_spectrum.png` |
| **Spectral indices (7)** | `10_index_{BSI, NDI, RI, IO_Ratio, Brightness, NDWI970, CRWB970}.png` |
| **Soil properties (7)** | `20_soil_{SOC, Clay, Moisture, FeOx, CEC, pH, TotalN}_rel.png` |
| **Explainability** | `30_shap_bar_*.png` · `31_shap_beeswarm_*.png` · `40_local_shap_SOC_top_pixel.png` |
| **Advanced analytics** | `50_advanced_PCA.png` · `51_advanced_kmeans_zones.png` · `52_advanced_zone_spectra.png` · `53_advanced_RX_anomaly.png` · `54_advanced_redge_slope.png` · `55_advanced_SAM.png` · `56_advanced_band_depths.png` · `57_advanced_heterogeneity.png` |
| **Reports** | `soil_analysis_summary.csv` · `soil_analysis_report.txt` |

---

## 🔬 Methods in detail

<details>
<summary><b>Preprocessing</b></summary>

1. **Band-order check.** The mean DN at the bands listed as 670 nm and 800 nm is compared on a centre patch. Real surfaces have R₈₀₀ ≳ R₆₇₀, so if DN₈₀₀ < 0.7 × DN₆₇₀ the spectral axis is reversed.
2. **Good-band window.** Only 420–980 nm is kept, dropping the noisy detector edges (140 of 150 bands).
3. **Relative reflectance.** Each pixel spectrum is divided by its own mean.
4. **Smoothing.** Savitzky–Golay filter (window 11, polynomial order 2).
5. **SNV.** Standard normal variate is also computed for shape-only analyses.

</details>

<details>
<summary><b>Soil mask</b></summary>

A pixel is kept as soil when all of these are true:

- NDVI (800 / 670 nm) ≤ 0.25, so it is not vegetation
- Mean raw brightness is above the scene's 1st percentile, so it is not shadow
- Mean raw brightness is below the scene's 99th percentile, so it is not saturated
- All values are finite

The thresholds are learned from 200 randomly sampled rows, so they adapt to each flight.

</details>

<details>
<summary><b>Spectral indices</b></summary>

With R<sub>λ</sub> as relative reflectance at λ nm:

| Index | Formula | Measures |
|---|---|---|
| **BSI** | ((R₆₇₀+R₅₅₀) − (R₈₀₀+R₄₉₀)) / ((R₆₇₀+R₅₅₀) + (R₈₀₀+R₄₉₀)) | Bare-soil exposure |
| **NDI** | (R₈₀₀ − R₆₇₀) / (R₈₀₀ + R₆₇₀) | Residual vegetation |
| **RI** | R₆₇₀² / (R₄₉₀ · R₅₅₀³) | Redness, hematite / Fe³⁺ |
| **IO Ratio** | R₆₇₀ / R₅₅₀ | Iron-oxide proxy |
| **Brightness** | mean(R₅₀₀…R₈₀₀) | Overall albedo |
| **NDWI₉₇₀** | (R₈₆₀ − R₉₇₀) / (R₈₆₀ + R₉₇₀) | Moisture (970 nm water band) |
| **CRWB₉₇₀** | 1 − R₉₇₀ / continuum(860 → end) | Continuum-removed water depth |

</details>

<details>
<summary><b>Relative soil properties</b></summary>

Each property is a scale-invariant spectral proxy, ranked to a 0–100 percentile among the scene's soil pixels. A score of 100 means the highest value in this field and 0 the lowest.

| Property | Proxy | Confidence |
|---|---|:---:|
| Soil organic carbon | −(R₅₅₀ + R₆₇₀) / R₈₀₀ (visible darkening) | 🟢 High |
| Moisture | (R₈₆₀ − R₉₇₀) / (R₈₆₀ + R₉₇₀) | 🟢 High |
| Iron oxides | Redness index | 🟢 High |
| Clay | −(R₈₆₀ − R₆₇₀) / (R₈₆₀ + R₆₇₀) (flattened NIR slope) | 🟡 Medium |
| CEC | 0.6 · SOC + 0.4 · Clay | 🟡 Medium |
| pH | −SOC (indirect) | 🔴 Low |
| Total N | SOC (indirect, via C:N) | 🔴 Low |

**Confidence key.** 🟢 a direct, well-documented VNIR feature. 🟡 a partial VNIR feature that needs lab calibration. 🔴 no direct VNIR signal; inferred through correlation and indicative only.

</details>

<details>
<summary><b>Explainability (SHAP)</b></summary>

For each property, a Random Forest (120 trees, depth 10) is trained on 5,000 sampled spectra, using 70 bands evenly spaced between 422 and 973 nm. `shap.TreeExplainer` then produces:

- a **bar plot** of mean |SHAP| per wavelength (global importance)
- a **beeswarm** of how SHAP values are distributed across pixels
- a **local explanation** for the single highest-SOC pixel

The physically expected peaks are 550–700 nm for SOC, about 970 nm for moisture, and about 530 and 900 nm for iron oxides.

</details>

<details>
<summary><b>Advanced analytics</b></summary>

| Method | Purpose |
|---|---|
| **Incremental PCA** (5 PCs) | Main spectral patterns, computed tile by tile |
| **MiniBatch K-means** (5 zones, on PCs) | Unsupervised management zones, with a mean spectrum for each |
| **RX detector** (Mahalanobis distance) | Spectrally unusual pixels: rocks, residue, equipment, wet patches |
| **Red-edge slope** (700–840 nm) | Texture proxy: positive means sandier, negative means more clay |
| **Spectral Angle Mapper** | Angle to the scene's median soil spectrum |
| **Continuum-removed band depth** | Hematite (530 nm), goethite (670 nm), FeO + OH (900 nm) |
| **Local heterogeneity** | 25 px moving standard deviation of PC1, which highlights field boundaries |

</details>

---

## ⚠️ Accuracy and limitations

Please read this before using the maps for decisions.

- **The maps are relative, not absolute.** A SOC score of 80 means "higher than 80 % of soil pixels in this scene". It is not a percentage of organic carbon, and scores cannot be compared directly between flights.
- **No radiometric calibration.** The example cube is raw DN, with no `reflectance scale factor` in the header and no white reference panel.
- **High SHAP R² is expected and not a validation score.** The Random Forest learns a known formula from the same spectra (training R² ≈ 0.98–0.999). SHAP therefore shows *how each map is built*. It does not show that the map is predictive of measured soil chemistry.
- **pH and total N are indirect.** They have no direct VNIR absorption feature and are inferred from SOC.
- **VNIR only.** The strongest clay and carbonate features are beyond 1000 nm (SWIR), outside this sensor's range.

For decision-grade absolute values, calibrate with lab samples as described below.

---

## 🧪 Calibrating with lab samples

1. Use the **K-means zone map** to choose sampling sites, with 1–2 GPS-tagged samples per zone (5–10 in total).
2. Send them to a lab for SOC, N, pH, clay and any other properties you need.
3. Save a CSV with the sample coordinates and measured values:

```csv
lon,lat,SOC_pct_measured
85.71402,20.18951,1.24
85.71455,20.18977,0.87
...
```

4. Run the calibration cell:

```python
lab = pd.read_csv(os.path.join(DRIVE_DIR, "lab_samples.csv"))
pls_soc, rmse, r2 = fit_local_model(lab, "SOC_pct_measured")
```

`fit_local_model()` finds the nearest pixel to each sample through the IGM, fits a **Partial Least Squares Regression** and reports cross-validated R² and RMSE.

---

## 🛠️ Troubleshooting

| Symptom | Fix |
|---|---|
| `No *_vnir*.hdr file found` | Check that `HSI_Soil` sits directly under `My Drive`. |
| Out-of-memory crash | Switch to a High-RAM runtime, or lower `tile_rows` in section 4. |
| Mean spectrum looks wrong | Section 6 prints whether bands were reversed; check that the spectrum in section 10 looks physically reasonable. |
| Very small soil coverage | Read the mask breakdown in section 9. Dense vegetation is the usual cause. |
| Axis labels show latitude ≈ 85° | The IGM band order was misread; see *Known issues* below. |

### Known issues

- **Latitude and longitude can be swapped.** The coordinate-order heuristic in section 5 assumes |longitude| > |latitude|, which is not true for sites such as eastern India (lat ≈ 20°, lon ≈ 85°). For those sites the map axes are swapped. A fix is on the roadmap; for now, set `LAT = igm_arr[..., 0]` and `LON = igm_arr[..., 1]` manually if your IGM stores latitude first.

---

## 🗂️ Project structure

```
soil-hsi-analysis/
├── soil_hsi_analysis.ipynb   # the complete pipeline
├── requirements.txt          # Python dependencies
├── .gitignore                # keeps cubes and results out of git
├── README.md
└── docs/
    └── images/               # figures used in this README
```

---

## 🗺️ Roadmap

- [ ] Robust IGM latitude/longitude detection (e.g. via the header's `map info` or a range check)
- [ ] Empirical line calibration from in-scene reference panels
- [ ] GeoTIFF export of every map for use in QGIS / ArcGIS
- [ ] Split the notebook into a reusable Python package and a CLI
- [ ] SWIR (900–1700 nm) support for clay and carbonate features
- [ ] Multi-flight mosaicking with cross-scene normalisation

---

## 📚 Citation

If this work helps your research, please cite it:

```bibtex
@software{soil_hsi_analysis,
  author = {YOUR NAME},
  title  = {Soil Hyperspectral Analysis: UAV VNIR soil characterisation with explainable AI},
  year   = {2026},
  url    = {https://github.com/YOUR-USERNAME/soil-hsi-analysis}
}
```

### Built with

[Spectral Python](https://www.spectralpython.net/) · [scikit-learn](https://scikit-learn.org/) · [SHAP](https://github.com/shap/shap) · [NumPy](https://numpy.org/) · [SciPy](https://scipy.org/) · [Matplotlib](https://matplotlib.org/) · [pandas](https://pandas.pydata.org/)

---

## 📄 License

This project is released under the MIT License; see [`LICENSE`](LICENSE) for details.

<div align="center">
<sub>Made with 🛰️ + 🌱 for precision agriculture</sub>
</div>

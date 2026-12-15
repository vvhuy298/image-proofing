<div align="center">

# Image Proofing

**Batch artwork proofing with reference matching, visual differences, and Japanese and English text checks.**

[Read the engineering case study](https://vvhuy298.github.io/image-proofing/)

</div>

---

**My role:** I designed the end-to-end system, from reference preparation and batch processing to review and export. Implementation was shared across the team.

**Status:** Documented from source review. The application tests and full processing pipeline have not been rerun for this write-up. Accuracy, throughput and production deployment remain unverified.

This repository contains the public case study and architecture image. Application source code, customer artwork, names, datasets and internal configuration are excluded.

## The application

A reviewer selects a reference set and an input folder. Python matches each image to a reference, aligns them, produces a difference heatmap and compares recognized text with a master wording spreadsheet. Laravel presents the results; an Excel workbook carries the images and checks into a review file.

<p align="center"><img src="docs/diagrams/architecture.png" alt="Laravel registers batches; scheduled commands run Python; Python writes image and spreadsheet results; Laravel imports CSV rows for web review." width="100%"></p>

## Processing

| Stage | Approach |
|---|---|
| Reference preparation | Extract SIFT descriptors and save a reusable NPZ index. |
| Matching | Rank references using accepted descriptor matches from OpenCV's brute-force matcher. |
| Visual comparison | Align with a RANSAC homography, compare masked pixels with shift tolerance, then produce a heatmap. |
| Text checks | Run Japanese and English PaddleOCR, normalize text and compare it with expected wording. |
| Review | Show input, reference, heatmap and text checks in the web UI and Excel workbook. |

## Verification and limits

The repository inspected for the case study contains 15 test methods across three image-correction PHP test files. This is a source count; the tests do not establish computer-vision accuracy. The default 99.94% value is a configurable visual alert threshold.

Reference selection still needs a calibrated rejection gate. Small edits can be suppressed by filtering, text checks have gaps, and interrupted or overlapping batches need stronger completion checks. The case study covers these limits and planned work on composite sheets, degraded inputs and PDF ingestion.

## Stack

`Laravel 10` · `Blade / AdminLTE` · `Python` · `OpenCV / SIFT` · `PaddleOCR` · `NumPy` · `pandas` · `XlsxWriter`

## Contents

| Path | What |
|---|---|
| [`docs/index.html`](docs/index.html) | Full case study, published with GitHub Pages |
| [`docs/diagrams/architecture.png`](docs/diagrams/architecture.png) | Architecture image |

---

<sub>© 2026 Huy Văn. Text and diagrams are licensed under <a href="LICENSE">CC BY 4.0</a>.</sub>

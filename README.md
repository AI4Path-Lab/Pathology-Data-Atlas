# Pathology Data Atlas

Single-page static atlas summarizing institutional and anatomical/cancer-type
composition of our multi-source histopathology report collection
(98,887 cleaned pathology reports across 8 data sources).

## View it

Enable GitHub Pages: **Settings → Pages → Build and deployment → Deploy from
a branch → `main` / `(root)`**. The page will then be live at
`https://ai4path-lab.github.io/Pathology-Data-Atlas/`.

Locally: `python3 -m http.server` from this directory, then open
`http://localhost:8000/index.html`.

## Contents

- `index.html` — the atlas page (vanilla JS + Chart.js via CDN, no build step)
- `atlas_data.json` — the underlying data (dataset/institution/organ/histology
  counts), regenerated from the cleaned report corpus

## Methodology notes

Anatomical site and histology-family labels are **keyword-tagged from free
text**, not coded against ICD-O/WHO Classification of Tumours — see the
"Data & Methodology Notes" section on the page itself for the full list of
caveats (REG2026/REG2025 structured-field overrides, TCGA/REG2025's
benchmark-only role, dataset-level institution granularity, etc.).

Regenerate `atlas_data.json` after re-cleaning the report corpus or adding a
new dataset with the extraction script in the source project
(`report_process/vis/extract_organ_histology.py`).

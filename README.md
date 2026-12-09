# Earthwork Quantity Calculator

A web tool for **earthwork quantity estimation** on canal, road and embankment projects — cross-section areas, volumes by two methods, a mass-haul diagram, and a priced earthwork BOQ in NPR. Built by **Prakash Saud**, B.Arch. student (3rd semester), Far Western University, School of Engineering, Mahendranagar, Nepal, from his estimation and site work on infrastructure placements.

**Live tool:** open `index.html` in any browser — no server or build step needed.

## What it does

- Enter cross-sections along a reach in either of two ways:
  - **By levels** — ground level and formation level at each chainage
  - **By depth** — centre depth of cut or fill at each chainage
- Set **formation width** and separate **side slopes for cut and fill**
- For every section it computes **cut area, fill area and top width**
- Volumes between sections by both standard methods:
  - **Average end-area method**
  - **Prismoidal method**
- **Chainage-wise volume table**, longitudinal profile and cross-section diagrams
- **Mass-haul diagram** for the reach
- **Swell/shrinkage balance** — borrow vs spoil verdict for the reach
- **Priced earthwork BOQ** in NPR with editable rates
- Built-in **canal and road sample reaches**, CSV download, copyable summary

## Verification

The built-in canal sample was checked by hand against the tool's output: section cut areas 2.340 / 3.634 / 5.115 / 1.875 m² and fill areas 1.035 / 2.584 m²; end-area totals cut 294.84 m³, fill 58.17 m³; prismoidal totals cut 281.44 m³, fill 48.78 m³ — all matching.

## Why this project

Earthwork quantities sit underneath canal and road estimates and running bills — core work in my on-the-job training at Mahakali Irrigation Project Stage-III, Mahendranagar (Jun–Sep 2025) and Mahakali River Training Project, Khalanga, Darchula (Apr–Jul 2023). This tool automates the standard section-and-volume calculations behind that work, with both volume methods shown side by side.

## Project structure

- `index.html` — the complete tool (HTML, CSS and JavaScript in one file)

## Related projects

- [Manning's Open-Channel Flow Calculator](https://github.com/prakashsaud319/manning-flow-calculator)
- [Surveying Level Book Calculator](https://github.com/prakashsaud319/surveying-level-book-calculator)
- [Concrete & BOQ Quantity Estimator](https://github.com/prakashsaud319/concrete-boq-quantity-estimator)
- [Lok Sewa Sub-Engineer Exam Prep](https://github.com/prakashsaud319/lok-sewa-sub-engineer-prep)

## Author

Prakash Saud — architecture undergraduate with a technical civil engineering background; strong in quantity estimation/BOQ, land surveying and site supervision.

- Portfolio: https://prakash-saud-portfolio.vercel.app/
- LinkedIn: https://linkedin.com/in/prakash-saud-93a282420

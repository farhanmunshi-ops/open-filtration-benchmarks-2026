# Open Home Environmental Filtration Benchmarks (2026)

Public, machine-readable engineering benchmarks comparing residential and light-commercial **water filtration systems** (against EPA 4.0 ppt PFAS / well iron tolerances) and **zero-ozone deep-bed activated carbon air purifiers** (sized strictly at 4 Air Changes per Hour / 4 ACH).

## Datasets Included
1. **`epa-pfas-2026-water-systems.csv`** (136 verified SKUs) — NSF/ANSI 58 & 53 PFAS drinking-water barriers, whole-house catalytic carbon / redox well tanks, GPM/GPD flow rates, parcel box counts, and 5-year filter TCO.
   - Live interactive Lab Report Matcher: https://watercaliber.com/pages/water-lab-matcher
   - Full Engineering Guides (28 articles): https://watercaliber.com/blogs/guides
2. **`4ach-deep-bed-carbon-air-purifiers.csv`** (130 verified SKUs) — Granular activated carbon weight (lbs), bed depth (inches), Medical/Super HEPA grades, filtered CFM, honest 4 ACH room square footage, and 5-year TCO across Airpura, AllerAir, and Austin Air.
   - Live interactive 4 ACH Room & CFM Calculator: https://cleanaircaliber.com/pages/air-pollutant-matcher
   - Full Engineering Guides (28 articles): https://cleanaircaliber.com/blogs/guides

## Core Reference Formulas
- **4 ACH Required Filtered CFM:** `CFM = (Room Sq Ft × Ceiling Height Ft × 4) ÷ 60`
- **Hardness Conversion:** `GPG = CaCO3 (ppm or mg/L) ÷ 17.1`
- **EPA 2026 PFAS Legal MCLs:** PFOA `4.0 ppt`, PFOS `4.0 ppt`, PFHxS / PFNA / GenX `10.0 ppt` → requires independently tested NSF/ANSI 58 RO at the drinking tap.

## License
CC0 1.0 Universal (public reference dataset maintained by WaterCaliber & CleanAirCaliber Engineering).

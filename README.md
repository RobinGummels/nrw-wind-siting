# Wind turbine siting in North Rhine-Westphalia, 1990–2024

This project compares site wind resources at 150 m (RQ1), changes in hub-height wind (RQ2), and spatial grouping of new turbines (RQ3) across seven complete commissioning cohorts from 1990 to 2024.

The [Quarto source](exploratory-analysis.qmd) generates the [three-page paper](exploratory-analysis.pdf), [standalone HTML](exploratory-analysis.html) and CSVs. The HTML has four expandable R excerpts and the full QMD under **Code → View Source**, available offline.

The analysis uses Energieatlas NRW WFS records retrieved on 20 December 2026 (editions `20261101` and `20261201`), Windatlas NRW 2025 and Geobasis NRW DVG2 (2025-11-12). The original [snapshot manifest](data/manifest.txt) preserves acquisition and legacy results. Current estimates are in `results/`.

## Restore and render

Run these commands from the project directory with Quarto and `Rscript` on `PATH`. The tested versions are R 4.5.2, Quarto 1.7.32 and LuaHBTeX 1.17.0 (TeX Live 2023) on Windows 11. The lockfile provides `sf`, `stars`, `ggplot2`, `xml2`, `jsonlite`, `knitr` and `rmarkdown` and their dependencies. PDF rendering also uses Cairo graphics and LuaLaTeX with Pandoc’s standard packages and a writable font cache. The tested `sf` binary uses GDAL 3.12.1, PROJ 9.7.1 and GEOS 3.14.1. Source installations require the native development libraries for `sf`, `units`, `s2` and `xml2`.

```sh
Rscript -e 'renv::restore(prompt = FALSE)'
quarto render exploratory-analysis.qmd --to pdf -P mode:snapshot
quarto render exploratory-analysis.qmd --to html -P mode:snapshot
```

On first use, the included `.Rprofile` bootstraps `renv` and `restore()` downloads the locked packages. Subsequent snapshot renders use the installed software and `data/submission.rds`. The snapshot contains the seven extracted levels, turbine attributes and district polygons. Rendering derives the new transfer and neighbourhood measures directly from those inputs. In an R console use `renv::restore(prompt = FALSE)` directly.

The QMD tests the power law at 60, 75, 140, 225 and 240 m, direct atlas values and missing or invalid inputs. It also checks unique IDs, cohort coverage, the decomposition identity and zero-distance, 1 km and end-of-year neighbour cases. The Windows binaries can emit an R 4.5.3 build warning under R 4.5.2.

Both formats were rendered in a separate folder with the same snapshot, a restored package library, an unavailable HTTP(S) proxy and a guard against R downloads. The three A4 pages were inspected, including the repository link. An offline browser test opened all four code excerpts and the full source dialog and loaded all five figures.

## Live analysis

```sh
quarto render exploratory-analysis.qmd --to html -P mode:refresh
quarto render exploratory-analysis.qmd --to html -P mode:rebuild
```

The QMD contains all acquisition and plotting functions. By itself it requires internet access on first use. Allow for about 263 MB of static downloads plus the GML responses, temporary files and the extracted data. Do not commit the raw cache.

| Mode | Behaviour |
|---|---|
| `auto` | Use the frozen submission if present. Otherwise use the live cache. After 30 days, compare each layer’s count and first sorted ID and edition. This probe can miss edits elsewhere in a layer. |
| `refresh` | Download both WFS layers and extract from locally cached static files, fetching any missing files. |
| `rebuild` | Refetch all inputs, including the seven GeoTIFFs and boundary archive. |
| `snapshot` | Read only the submitted data, with no network calls. Fail if the snapshot is absent. |

A refresh or rebuild writes `.cache/latest.rds` only after acquisition and extraction succeed. Live-mode CSVs go to `.cache/analysis-results/`. Snapshot-mode CSVs go to `results/`. If the live cache predates the current input schema, run `refresh` to replace it. The [freeze script](scripts/freeze.R) audits the live bundle and refuses to replace an existing submission.

```sh
Rscript scripts/freeze.R
quarto render exploratory-analysis.qmd --to pdf -P mode:snapshot
```

## Validation and interpretation

- **Register.** WFS 2.0 `DescribeFeatureType` and full GML confirmed the fields and projected point geometry. Independent hits matched 4,055 operating and 949 retired features, with unique unit IDs across both layers. Adjacent small requests verified sorting and paging. The responses contained 490 records dated `20261101` and 4,514 dated `20261201`. The audit retains four shared coordinate pairs and the separate commissioning events at them. [Register metadata](https://data.gov.de/suche/daten/standorte-der-erneuerbaren-energien-und-stromerzeugenden-anlagen-nrwc5fb7)
- **Historical coverage.** The register gives 294, 381 and 157 commissioning events in 2001, 2002 and 2024. Independent gross-addition figures give 283, about 360 and 156, respectively. Differences in vintage, source coverage and counting rules prevent a completeness estimate. The register’s publication threshold is 30 kW and early retirements may be underrepresented. [IWR 2001](https://www.iwr.de/buch/Planungsleifaden2002_hoch.pdf#page=19), [IWR 2002](https://www.iwr.de/buch/NRW_Lagebericht_Regenerative_Energiewirtschaft_2002.pdf#page=13), [Deutsche WindGuard 2024](https://www.windguard.de/veroeffentlichungen.html?file=files%2Fcto_layout%2Fimg%2Funternehmen%2Fveroeffentlichungen%2F2025%2FStatus+des+Windenergieausbaus+an+Land_Jahr+2024.pdf#page=5)
- **Wind atlas.** The seven Float32 GeoTIFFs have EPSG:25832, 30 m cells, declared NoData of `-99999`, and no scale or offset tags. LANUK metadata supplies the units (m/s). The 200 m grid starts 10 m farther west and south than the other grids and has one fewer row. Each layer was sampled at the original coordinates without resampling. All 35,028 extracted values matched GDAL 3.10.3 `gdallocationinfo` lookups in record order. A separate NoData lookup at 150 m returned a missing value in both tools. [Wind atlas metadata](https://data.gov.de/suche/daten/windatlas-nrw-20252b021), [atlas files](https://www.opengeodata.nrw.de/produkte/umwelt_klima/energie/windatlas/)
- **Districts.** All points intersected one DVG2 `rbz` polygon. Municipality names joined to the DVG2 `gem` codes and confirmed all district assignments, including 21 records within 50 m of a district boundary. The freeze audit lists those records. [Geobasis NRW DVG2](https://www.opengeodata.nrw.de/produkte/geobasis/vkg/dvg/dvg2/)
- **RQ1.** The 150 m comparison includes every located turbine with a positive, finite estimate. The same 2009–2023 modelled reference climate applies to each cohort. District shares use turbines with a district assignment, and the audit reports unassigned records.
- **RQ2.** Every documented positive, finite hub height can enter the analysis when the necessary atlas values are valid. Exact heights use the direct cell value. Other heights use a local power law from the two immediately adjacent levels or, outside the atlas range, from 75/100 m or 200/225 m. The mean hub height, the two wind means and their contrasts use the same turbines within each cohort. Estimates for the shortest early towers rely most on downward extrapolation, where surface roughness, vegetation and terrain can change the profile. Tukey fences flag unusual exponents within each interval and retain those estimates for review. The holdout tests assess consistency against the atlas. [Kelly (2025)](https://doi.org/10.3390/en18071589)
- **RQ3.** A neighbour is another unit ID within ±1 commissioning year. Distances are in metres in EPSG:25832, and radii include their endpoints. Four located 1989 units and 263 located 2025 units provide edge-year context. The stock calculation also uses the available 1987 record. For earlier stock, current operation or retirement strictly after the focal year qualifies. The same-year scenario includes earlier units retired in the focal year. Unknown retirement remains a separate audit count. The border check removes focal points within 1.5 km of NRW’s boundary and keeps the full candidate set. The coordinate check counts distinct neighbour positions and excludes the focal position. Four co-locations with compatible retirement chronology are possible replacements. Project identity and ownership require evidence beyond spatial proximity and dates. [Pebesma & Bivand, chapter 11](https://r-spatial.org/book/11-PointPattern.html)

The current report evaluates modelled wind resources and grouping among registered commissioning events. Historical weather trends, turbine output and the availability of undeveloped land require other evidence.

## Planned methods

See [Methods](METHODS.md) for the full research design and checks on the source data.

- **RQ1.** Fit `v150 ~ cohort` and `v150 ~ cohort + district` on the same records, referencing 1990–94. Check overlap across the five districts before interpreting contrasts. Use Moran’s I with a symmetrised eight-nearest-neighbour graph, with four and twelve as sensitivity choices. Assess dependence at distance in the residual correlogram, use it to choose a block size and compare plausible alternatives.
- **RQ2.** For later minus earlier cohorts, check that the change in mean hub-height wind equals the change in mean 150 m wind plus the change in the mean within-unit difference. Resample both wind estimates per turbine together in spatial blocks shared across cohorts. Compare plausible alternate vertical transfers, especially for the shortest towers, and distinguish atlas-model uncertainty from between-site variation.
- **RQ3.** Use 999 permutations with `set.seed(20261218)`. Reassign exact commissioning years within districts at fixed locations and with fixed annual district totals. Recompute cohorts and the one-year window in every draw with consistent 1989–2025 timing context. Compare isolated shares and median nearest distances. Check 750, 1,000 and 1,500 m thresholds, the state-boundary exclusion and co-locations. Treat proximity to earlier operating stock separately, including the same-year retirement sensitivity. The stock and boundary definitions are documented above.
- **Repowering.** Check the influence of verified replacements. For unresolved candidates, compare plausible distance and year windows and report how the results change. Use the co-location audit as a lead for checking records.

## Derived CSVs

| File in `results/` | Contents |
|---|---|
| `cohorts.csv`, `districts.csv` | Coverage, RQ1 moments and quartiles, RQ2 height means and selection diagnostics, district counts and shares |
| `rq2-contrasts.csv` | Consecutive and first-to-last cohort contrasts, offset classification and numerical identity residual |
| `transfer-diagnostics.csv`, `shear-exponents.csv` | Five interpolation and two downward holdout checks, and interval-specific exponent distributions |
| `height-audit.csv`, `hub-transfer.csv`, `hub-exclusions.csv` | Counts and recorded height ranges by method, one transfer record per focal turbine, and cohort counts by exclusion reason |
| `neighbourhoods.csv`, `co-locations.csv` | Cohort grouping and distance summaries, radius, border and stock sensitivity, and co-located records |
| `data-audit.csv`, `provenance.csv` | Filter and context counts, bundle checksum, editions, date and CRS |

Empty CSV cells denote undefined values. The comparisons use seven complete cohorts. Records from 1989 and 2025 provide neighbourhood context. The prior height-range analysis tables are preserved in [the archive](results/archive/height-range-analysis).

The atlas and DVG2 downloads carry Datenlizenz Deutschland – Zero 2.0. The WFS capabilities carry separate use conditions and an attribution notice. [WFS capabilities](https://www.wfs.nrw.de/umwelt/erneuerbare_energien_wfs?SERVICE=WFS&REQUEST=GetCapabilities)

# NRW wind turbine siting methods

Robin Gummels - University of Münster - Analysis of Spatiotemporal Data

## Scope

The [exploratory analysis](exploratory-analysis.qmd) generates the PDF, standalone HTML and audit CSVs from the frozen data bundle. It presents descriptive results and checks the wind transfer against held-out atlas levels. The final project will implement the planned statistical analysis.

## Research design

Modelled long-term horizontal wind speed in m/s is the outcome. Each row represents a turbine commissioning event in North Rhine-Westphalia, including units subsequently retired and possible replacements. Every unit has equal weight. The 2025 atlas applies one modelled reference climate (2009–2023) to all locations.

| Question and working hypothesis | Evidence now | Method for the final project |
|---|---|---|
| RQ1. Have new turbines moved to less windy sites? | Cohort distributions of wind at 150 m for all usable locations. | Compare cohort contrasts with and without district fixed effects. Check residual spatial dependence. |
| RQ2. Have taller towers offset any decline in site wind resources? | Mean wind at both heights and mean recorded hub height for the same turbines. Transfer diagnostics are in the CSVs. | Quantify uncertainty in the decomposition using joint spatial resampling. Compare alternate vertical transfers. |
| RQ3. Are new turbines increasingly built in groups? | Share isolated within ±1 commissioning year and 1 km. Nearest distances and earlier-stock measures are in the CSVs. | Permute exact commissioning years within districts and recalculate contemporary neighbourhoods and cohorts. |

The seven focal cohorts span 1990–94 through 2020–24. The neighbourhood analysis uses 1989 and 2025 as context and includes older available units in the earlier-stock measure.

## Inputs and verifications

### Turbine records

[Official metadata](https://data.gov.de/suche/daten/standorte-der-erneuerbaren-energien-und-stromerzeugenden-anlagen-nrwc5fb7) · [WFS capabilities](https://www.wfs.nrw.de/umwelt/erneuerbare_energien_wfs?SERVICE=WFS&REQUEST=GetCapabilities)

On 20 December 2026 the following WFS 2.0 queries returned raw counts of 4,055 [operating](https://www.wfs.nrw.de/umwelt/erneuerbare_energien_wfs?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetFeature&TYPENAMES=erneuerbare_energien_wfs:Windenergieinbetrieb&RESULTTYPE=hits) and 949 [retired](https://www.wfs.nrw.de/umwelt/erneuerbare_energien_wfs?SERVICE=WFS&VERSION=2.0.0&REQUEST=GetFeature&TYPENAMES=erneuerbare_energien_wfs:Windenergiestillgelegt&RESULTTYPE=hits) records before cleaning. These counts are a dated diagnostic only. Both first-record samples had `stand=20261101`. The two live samples included a 1996 turbine with a 24 m hub and a 2003 turbine with a 74 m hub. Do not assume one publication date or those counts in future runs.

- Load complete `erneuerbare_energien_wfs:Windenergieinbetrieb` and `erneuerbare_energien_wfs:Windenergiestillgelegt` layers. Exclude applications and approvals. Do not fetch unrelated generation technologies.
- The service advertised GML, EPSG:25832, paging and a default count of 10,000. The sampled feature response had `numberMatched="unknown"`. Get independent `RESULTTYPE=hits` counts. Compare these with the total number of features read, the reported number returned and distinct IDs. If paging is needed, check stable sorting, gaps and overlaps.
- Fields observed in the samples include `einheitennummer`, `inbetriebnahmejahr`, `stilllegungsjahr`, `nabenhoehe_m`, `gemeinde`, `stand` and `msGeometry/gml:Point/gml:pos`. No direct, reliable repowering flag was evident. Check for empty values, sentinel years, comma decimals, conflicting IDs, unusual hub heights, reversed coordinates, duplicate coordinates and retirement before commissioning. Resolve issues explicitly. A shared coordinate alone is insufficient evidence of a duplicate.
- Check historical coverage against independent NRW gross commissioning counts where comparable. Avoid comparing gross additions with net stock changes. The register has a publication threshold of 30 kW. Retirement and early small-turbine coverage matter for the 1990s. [NRW wind catalogue](https://www.energieatlas.nrw.de/site/Media/Default/Dokumente/2023_06_Planungskarte_Windenergie_Datenkatalog.pdf).
- If the service fails, inspect the [official GeoPackage](https://www.opengeodata.nrw.de/produkte/umwelt_klima/energie/ee/Standorte-Strom-EE-NRW_EPSG25832_GeoPackage.zip) using `sf::st_layers()`. Confirm edition, statuses, units and schema. Use one complete source per run and update the provenance and attribution. Do not silently mix releases.

### Wind and boundaries

[Atlas directory](https://www.opengeodata.nrw.de/produkte/umwelt_klima/energie/windatlas/) · [Atlas metadata](https://data.gov.de/suche/daten/windatlas-nrw-20252b021) · [LANUK report 166](https://www.lanuk.nrw.de/fileadmin/lanuvpubl/3_fachberichte/LANUK-Fachbericht_166.pdf) · [DVG2 boundaries](https://www.opengeodata.nrw.de/produkte/geobasis/vkg/dvg/dvg2/)

- First verify the 150 m GeoTIFF (25.1 MB). Confirm 30 m cells, EPSG:25832, geotransform, scale, offset, NoData and physical units, then compare several sampled values against independent cell lookups with GDAL or QGIS. Never infer a scale correction just because it produces plausible numbers.
- Download only the seven mean wind speed GeoTIFFs, about 260.5 MB in total. Heights are 75, 100, 125, 150, 175, 200 and 225 m. Use one file-backed `stars` object at a time. Extract the containing cell for all points in one operation per layer. Record missing cells. Confirm that matrix extraction retains every unit in the same order. No WMS images or one HTTP call per point.
- Use the `rbz` layer of DVG2 (2.5 MB ZIP) for mapping. For district comparisons, assign a district once to each point, audit boundaries and resolve ambiguous matches using more precise boundaries or administrative codes. The simplified boundaries have about 50 m positional accuracy.
- Include visible credits for Energieatlas NRW, the WFS provider, data edition, retrieval date, Windatlas NRW 2025 and Geobasis NRW. Before any later public release, inspect the current WFS access constraints and the licence for each actual input. OpenGeodata lists DL-DE Zero 2.0 for its downloadable files. The WFS capabilities include a separate attribution notice.

### Deferred scope

The [2023 potential areas](https://data.gov.de/suche/daten/potenzialflachen-der-flachenanalyse-windenergie-nrw-lanuk-2023a7433) are optional contemporary context. Never use them or current protected areas as a retrospective exclusion mask for constructed turbines.

## Statistical decisions

- **RQ1.** Use every eligible 150 m location. Compare `lm(v150 ~ cohort)` and `lm(v150 ~ cohort + district)` on identical complete records with a common reference cohort. Check district overlap and residual Moran's I with a symmetrised 8-nearest-neighbour graph (sensitivity 4 and 12). Use joint spatial blocks across cohorts, choose sizes from residual spatial structure and check verified replacements.
- **RQ2.** Use one selection of documented positive heights with valid atlas inputs. Use direct values at exact heights, a local power law between adjacent bands and the nearest two bands outside 75–225 m. Compute both winds and hub height on the same turbines within each cohort. Keep the five inner-band holdouts and the two 75 m checks in the CSV audit. For the final project, resample both wind estimates per turbine together in spatial blocks and check sensitivity to alternate transfers.
- **RQ3.** Compute distances before cohort aggregation, using the ±1-year window and other unit IDs. Compare environments at 750, 1,000 and 1,500 m, with edge and co-location checks. The stock measure requires an earlier commissioning and current operation or a retirement after the focal year. Test inclusion of retirements in the focal year separately. For inference, permute exact years within districts 999 times with seed 20261218, retaining locations and district-year totals and rebuilding neighbourhoods and cohorts each time. Keep the same 1989–2025 context and separate stock analysis.
- **Interpretation.** Define S as the later minus earlier 150 m mean among turbines with both wind estimates, and H as the change in their mean hub-minus-150 m difference. The change at hub height is S + H. For S < 0, distinguish H ≤ 0 (no offset), H > 0 with S + H < 0 (partial), S + H = 0 (full), and S + H > 0 (more than full). For S ≥ 0, report changes separately. H combines the height distribution and local shear.
- **Repowering.** Distinguish confirmed replacements, plausible replacements and units with insufficient evidence. Use verified links where available. If only proximity and timing support a match, vary plausible distance and year windows and report a sensitivity analysis. Avoid calling every record a new site.

The [README](README.md) lists the software requirements, render commands and data cache modes.

**Literature.** [LANUK NRW (2025), Windatlas NRW](https://www.lanuk.nrw.de/fileadmin/lanuvpubl/3_fachberichte/LANUK-Fachbericht_166.pdf), [Kelly (2025), empirical vertical extrapolation](https://doi.org/10.3390/en18071589) and [Pebesma & Bivand (2023), spatial point patterns](https://r-spatial.org/book/11-PointPattern.html).

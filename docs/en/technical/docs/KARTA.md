# Dashboard map — data and procedure

The map has three data layers, each independent of the others. All files reside in the **city data folder**, not in the repository.

| Layer | Files | How it is generated | Without it |
|---|---|---|---|
| 1. Base map (network, zones, routes, measure locations) | `mapdata_lokalno.json` | `skripte/karta_osnovna.py` from the city's GIS layers | the map is blank, but the rest of the dashboard works |
| 2. Spatial-plan layers and constraint overlay | `karta/pp_index.json`, `pp_<list>.json`, `pp_ogranicenja.json`, `podloge.json`, background images | `skripte/karta_pp/izgradi_kartu.py` from PDF plans | the “Slojevi” (Layers) and “Preklop ograničenja” (Constraint overlay) buttons and overlay table are absent |
| 3. Refresh from the GIS server | `karta_postavke.json` (+ credentials in Windows Credential Manager) | the user, via a button in the interface | the map works with local layers |

The map coordinate space is in pixels: `x = (E − X0) / RES`, `y = (Y1 − N) / RES`, where `E`, `N` are coordinates in HTRS96/TM (EPSG:3765), `X0` is the western edge and `Y1` the northern edge of the extent, and `RES` is in metres per pixel. The map width is 1000 px. The extent is specified by `PROSTOR` in the city map module (`karta_grada.py`; a template is in `predlozak/`) and is common to all layers.

The map requires additional packages: `.venv\Scripts\python -m pip install --only-binary=:all: -r requirements-karta.txt`.

## 1. Base map — expansion of the district heating system

### 1.1 What the map shows and how it responds to the sliders

The map is not an image but a visualisation of the scenario status in the selected year. The rules are in `renderMap` (`app/static/app.js`) and are the same in the application and the replica:

| Element | Rule |
|---|---|
| **Expansion zones** | Additional heat delivery = district heating system delivery in the selected year − base delivery. Zones are connected **in the order in which they are listed**: each receives heat up to its indicative heat amount `g` (GWh), with the remainder going to the next zone. The level to which a zone is filled is indicated by colour intensity, while the tooltip states the percentage and GWh. |
| **Conditional zone** | A zone with the field `uvjet` (measure identifier) is considered only when that measure is deployed in that year or investment in it takes place; until then it is skipped, and the tooltip states the condition. |
| **Routes** | A route whose `id` is a measure identifier is drawn as a solid line in the measure's colour when the measure is deployed, otherwise as a dashed line. The sum of the lengths of active routes is the “Nove trase” (New routes) indicator. |
| **Measure locations** | Circle size and colour reflect the energy associated with the deployed measure in the selected year; a measure at multiple locations is divided using the `udio` field. |
| **Indicators below the map** | connected zones (ha and GWh), new routes (km), network investment up to the selected year, decentralised supply. |

Network investment is **calculated not by the map, but by the engine** (key `cx_net`, aggregate `k_net`): investment in network expansion up to the reference heat delivery from the city's Master workbook (`mreza_capex`, allocated per GWh increase in delivery between `d_ref0` and `d_ref1`) and the unit cost above the reference delivery (`jed_mreze_iznad`, often an assumption `[P]`) — `docs/DEFINICIJA_GRADA.md`, scalar values. The map shows where that delivery occurs spatially; route lengths and zone areas are not used in the investment calculation.

Zones, their sequence, heat amounts and conditions are specified in the city definition:

```python
SUCELJE = {…, 'zone': [{'id': 'Naziv zone kao u sloju', 'g': 12.0, 'uvjet': None},
                       {'id': 'Koridor uz novi izvor', 'g': 8.0, 'uvjet': 'C3'}]}
```

If `SUCELJE['zone']` is not specified, the map zones containing a heat amount (layer attribute `toplina_gwh`, optionally `uvjet_mjera`) are taken in the order in which they occur in the layer. Zones with no heat amount are drawn but are not connected.

> The zone heat amount is a planning quantity with an identified source (spatial analysis of the Plan: heat demand of buildings in the zone that can realistically be connected). If it is absent, it is an open issue `[O]` — it must not be estimated by guesswork. Mark values not calculated from spatially referenced demand as indicative `[P]`.

### 1.2 Input layers

GeoPackage, GML, GeoJSON or shapefile; the coordinate reference system must be recorded in the file (other systems are converted to EPSG:3765). As a rule, these are outputs of the Plan's spatial analysis — the dashboard displays them, rather than generating them.

| Layer | Geometry | Attributes | Required |
|---|---|---|---|
| heat network | lines | optionally, an attribute to exclude the return pipe from route length | yes (for the network display) |
| measure locations | points | `mjera` (one or more identifiers: `C1`, `C2 + S1`), `naziv` | yes |
| measure routes | lines | `mjera`, `naziv` (length is calculated from geometry) | if the Plan has new pipes |
| expansion zones | polygons | `zona` (name), optionally `tip`, `povrsina_ha`, `toplina_gwh`, `uvjet_mjera` | for the expansion display |
| conditional zones | polygons | `zona` | no |
| constraints (simplified) | polygons | `tip` | no |
| roads, rivers | lines | rivers: name attribute | no (orientation; e.g. OpenStreetMap, © OpenStreetMap, ODbL) |

The identifiers in attribute `mjera` must be **measure identifiers from the city definition**, and zone names must match those in `SUCELJE['zone']`.

### 1.3 Generation

1. In `karta_grada.py`, complete `PROSTOR` (`X0`, `Y1`, `RES`, `W`, `H`), `MJERE_SLOJEVI` (locations, routes, zones) and `OSNOVNA_KARTA` (network, optionally constraints, roads, rivers and location display).
2. Run:

   ```powershell
   .venv\Scripts\python skripte\karta_osnovna.py "<mapa podataka>" --grad "<mapa podataka>\karta_grada.py" --definicija "<mapa podataka>\definicija_grada.py"
   ```

3. The output lists network length, number of locations, routes with lengths, zones with areas and the results of checks against the definition. Resolve warnings (identifier that does not correspond to a measure, zone missing from the map) before proceeding.

The existing map is saved as `mapdata_lokalno.prije.json`. The `--zadrzi-podlogu` option transfers roads and rivers from the existing map when no layer is available for them.

`OSNOVNA_KARTA['prikaz_lokacija']` adjusts the display without changing the GIS layer — the key is (identifier from the mjera attribute, ordinal number of the location with that identifier):

| Field | Effect |
|---|---|
| `oznaka` | map label (otherwise the measure identifier) |
| `mjere` | list of measure identifiers at the location, if different from the attribute |
| `dx`, `dy` | offset of the label and circle when locations overlap |
| `vrsta: 'pomocna'` | alternative or indicative location (small dashed circle) |
| `udio` | share of the measure at that location when the measure has multiple locations (e.g. `0.5`) |
| `napomena` | additional line in the tooltip |
| `spoj_na_mrezu` | identifier of the measure for which the indicative shortest connection between the location and the network is drawn (route marked as indicative) |

### 1.4 Format of the `mapdata_lokalno.json` file

Example with fictional data: `demo/podaci/mapdata_lokalno.json`. Paths (`d`) are SVG paths in map pixels.

| Field | Content |
|---|---|
| `W`, `H`, `scale_m_per_px` | width and height in pixels, metres per pixel |
| `obuhvat` | `[X0, Y0, X1, Y1]` in EPSG:3765 (required for refreshing from the GIS server) |
| `net`, `net_km` | existing heat network (one path) and route length |
| `roads`, `rivers` | reference background for orientation: roads (one path), rivers `[{name, d, w}]` |
| `zones`, `zones_s4` | expansion zones and conditional zones `[{id, tip, ha, d, g?, uvjet?}]` |
| `routes` | measure routes `[{id, km, d, indikativno}]`; `id` is the measure identifier |
| `pts` | measure locations `[{id, naziv, x, y, oznaka?, mjere?, dx?, dy?, vrsta?, udio?, napomena?, spoj_na_mrezu?}]` |
| `constr` | simplified constraints layer `[{id, vrsta, opis, d}]`; `vrsta`: `priroda` / `bastina` / `vojno` |
| `podrijetlo` | generation date and names of input layers |

## 2. Spatial-plan layers — the `skripte/karta_pp/` pipeline

Spatial-plan maps are often PDFs in which the original CAD is preserved: each thematic layer is a named group of vectors. The pipeline extracts them, georeferences them and converts them into map layers with **constraint levels**, and calculates intersections with locations, routes and zones of measures.

> **Verification status.** After separation into this repository, the pipeline was rerun on a real city from PDF to map with a single command (`izgradi_kartu.py`) (two plans, 10 sheets, 163 layers): the geometry of all layers, areas by constraint level, intersections with measures and raster backgrounds matched the original implementation. Georeferencing (a separate step, 2.2) was recalculated with the same tools and produced the same transformation. Other cities have different CAD layer names and ways of drawing areas — therefore check each output against the legend and plan text.

Everything specific to the city is specified by `karta_grada.py` in the city data folder; it is passed to the scripts with the `--grad` option. The working folder for intermediate results is outside OneDrive (e.g. `C:\pgh-rad\<grad>\karta`).

### 2.1 Procedure

| Step | What you do | What to check |
|---|---|---|
| 0. Does the PDF contain layers? | open the sheet in a PDF viewer, “Slojevi” (Layers) panel | a scanned sheet has no layers — the pipeline does not help in that case; list it in `NEDOSTAJE` |
| 1. Sheets in the city module | in `karta_grada.py`, enter `PLANOVI`, `LISTOVI` (identifier, name, PDF file, map frame on the page), `PDF_MAPA`, `PDF_PODLOGA` | frame excluding legends and stamps |
| 2. First run | `python skripte\karta_pp\izgradi_kartu.py <radna> <mapa podataka> --grad <karta_grada.py>` — extracts layers from all sheets and stops at georeferencing | number of drawings and images per sheet in `<radna>\zapisnik\slojevi_<LIST>.txt` |
| 3. Georeferencing | `georef_mreze.py` (or `georef_zgrade.py`) for each plan — see 2.2 | median deviation; two independent networks produce the same transformation |
| 4. Second run | same command as in step 2 — components, areas, map, backgrounds | list of “slojevi PDF-a kojih nema u katalogu” (PDF layers absent from the catalogue) |
| 5. Catalogue | in `karta_grada.py`, complete `NAZIVI` (legend name, group), `RAZINE` (level and rationale), `PRESKOCI`; repeat the command (takes as long as map generation) | zone areas against plan text; intersections with measures in `<radna>\zapisnik\karta.txt` |
| 6. Review in the dashboard | “Slojevi” (Layers) and “Preklop ograničenja” (Constraint overlay) buttons | the background matches the network; layers are positioned as on the plan sheet |

`izgradi_kartu.py` skips intermediate results that already exist and are newer than their inputs. Options: `--pdf <mapa>` (if `PDF_MAPA` is not in the module), `--listovi A,B` (selected sheets only), `--od sastavnice` (repeat from that step, e.g. after changing a sheet frame, `PRESKOCI` or `VRSTE_SLOJEVA`), `--procesa N`. In the example of 10 sheets (three processes concurrently): extraction of layers about 4 minutes, components 1–2 minutes, areas 5–6 minutes, map 2–3 minutes, backgrounds half a minute — approximately 14 minutes in total from PDF to map; after changing the catalogue, only map generation is repeated.

Transfer the **entire** working folder: with `<LIST>.pkl` go the images of hatching, surfaces and backgrounds of the same sheet (`<LIST>_Xop*.jpg`, `*.npy`). If they are missing, the scripts stop with a message identifying which sheet must be extracted again (`--od slojevi --listovi <LIST>`) — without them, the layers would lack filled areas.

The individual scripts (`pdf_slojevi.py`, `slojevi_geo.py`, `povrsine.py`, `gradi_kartu.py`, `podloge.py`) can also be run separately; each script's header explains its usage.

### 2.2 Georeferencing

A network drawn on the sheet (heat pipeline, gas pipeline, transmission line, boundary of the extent) is compared with the same network with known coordinates. A similarity transformation is sought, and accuracy is expressed as the median deviation.

```powershell
.venv\Scripts\python skripte\karta_pp\georef_mreze.py <radna>\<LIST>.pkl <nazivnik mjerila> <radna>\georef_<plan>.json `
    --par "<CAD sloj mreže na listu>" <mreža poznatih koordinata.gpkg> --par "<drugi sloj>" <druga mreža.gpkg> --slicnost
```

- Use at least two independent networks; the output states deviations for each network and the difference between the transformations.
- `--slicnost` (scale, rotation, translation) is recommended for the final transformation; an affine transformation may stretch the plan at the sheet edges. Sheet laid sideways: `--rot 90`.
- Sheets of the same plan share the transformation; a small offset of an individual sheet is entered in `LISTOVI[…]['pomak']`.
- A wider-area plan without its own network of known coordinates can rely on an already georeferenced plan: `sloj_u_referencu.py` converts a layer from a georeferenced sheet (e.g. the boundary of the extent) into reference points.
- When the sheet has no networks drawn on it but has a raster background showing buildings: `georef_zgrade.py` (usually less accurate).

Order of magnitude from verification: 1:10 000 plan, median deviation 2–3 m; 1:25 000 plan, 6–8 m. Larger values indicate the wrong network, the wrong scale or a sheet that was not drawn to scale.

### 2.3 Constraint levels

| Level | Meaning |
|---|---|
| `zabrana` | as a rule, the intervention is not permitted without amendment of the plan or a special decision |
| `uvjet` | the intervention is possible subject to special conditions or procedure (assessment, consent, conservation or water-law conditions) |
| `preporuka` | a circumstance to be taken into account in design |
| `prilika` | planning prerequisite: corridor, location or area already envisaged by the plan for the measure |

The levels are **proposals `[P]`** until confirmed by legal analysis and do not replace the special conditions of public-law bodies. A missing layer (sheet unavailable, no layers) is listed in `NEDOSTAJE` — it is not drawn approximately.

For layers of level `prilika` (corridors already envisaged by the plan), the map additionally calculates **consistency**: the proportion of the measure route lying within 30 m of the planned corridor. A layer with its own check is listed in `DOSLJEDNOST_BEZ`, and special cases (one CAD layer contains two categories) are handled by the `dodatni_slojevi` and `dodatna_dosljednost` functions in the city module.

The GIS output (`PP_slojevi.gpkg`, `PP_ogranicenja.gpkg`, `PP_preklop_mjere.csv`) supports the Plan's spatial analysis.

## 3. Connection to the GIS server — `karta_postavke.json`

Optional. The client (`app/pipgis.py`) is written for the pipGIS platform: form-based login, layer list from the map configuration, retrieval via WFS in EPSG:3765. For another platform, `_login` and `_discover` need adapting.

1. Copy `predlozak/karta_postavke.json` into the city data folder (this is also done by `skripte/novi_grad.py`) and fill in the server address, credential name, extent and layer keys or name patterns.
2. **The user** runs `skripte\Pohrani_GIS_prijavu.cmd` once — the Windows dialogue stores the login in Windows Credential Manager. The password is not entered in any file, command or conversation.
3. The “Spoji GIS” (Connect GIS) button appears in the interface. Only the user initiates login by clicking; the result is saved in the cache (`~/.pgh_dashboard/predmemorija/<grad>`), so the map also works offline.

Refreshing replaces the network, location positions, routes and zones with data from the server; location labels and display remain as specified in `mapdata_lokalno.json`. Assembling the map from the layers (`slozi_kartu`) uses the same code as `karta_osnovna.py` and has been verified on real layers; **login to the server has not been retested after the client was refactored**.

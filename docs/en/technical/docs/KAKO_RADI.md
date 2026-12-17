# How the dashboard works — technical description

The description applies to every city. The repository contains no data for any city: the list of measures, references to
the Master workbook, default inputs and interface texts come from the **city definition** (`definicija_grada.py` in the
city data folder; the fields are described in `docs/DEFINICIJA_GRADA.md`).

## 1. Principles

1. **All calculations are in the city's Master workbook.** The engine consists of four new sheets (`DB_Ulazi`, `DB_Motor`,
   `DB_Izlazi`, `DB_Scenariji`) and the named ranges `DB_*`. The engine sheets only read the existing sheets; no existing
   cell is changed.
2. **The dashboard displays every measure identified by the Plan, and only those measures.**
3. **One canonical Master workbook.** The engine is built on a copy outside OneDrive, checked and installed in the
   canonical Master workbook with explicit approval and a record in the change log.
4. **Deviations from the Plan are not hidden.** The comparison of the engine with the Plan's target scenario is always visible.

## 2. Layers

| Layer | Solution | Why |
|---|---|---|
| City definition | Python module in the city data folder; `skripte/pgh_definicija.py` reads and validates it | one place for everything city-specific; code remains the same for all cities |
| Engine | formulas in Excel; `skripte/build_engine.py` builds them from the definition via COM | the Master workbook calculates the numbers, not a copy of the logic |
| Structure description (meta) | JSON written into the Master workbook by the build process (named range `DB_meta`) | the application and scripts do not carry the list of measures or the worksheet layout |
| Application | `app/app.py`: server from Python's standard library, only `127.0.0.1`; `app/excel_motor.py`: one hidden Excel instance on a local snapshot of the Master workbook, one worker thread; `app/db_listovi.py`: reads and writes sheets `DB_*` | works on a laptop with a projector, even without the internet |
| Interface | `app/static/index.html`, `app.js`, `karta_pp.js`; Chart.js charts from `static/vendor/` | sliders → calculation → charts, investments and map; all names are populated from meta |
| Fallback | JS replica of the engine (`run` in `app.js`), automatically when Excel is unavailable, clearly labelled | a meeting must not stop |
| Replica | standalone page (`prototip/build_artifact.py`) with embedded parameters, without Excel | quick sharing via a link |
| City data | city data folder (`--podaci` / `PGH_PODACI`), section 7 | data is outside the code |

## 3. Engine

**Inputs (`DB_Ulazi`, yellow fields):** scenario name (C5), average energy renovation rate (C6) and its evolution (constant
or according to a profile scaled to the average), heat delivery by the district heating system in 2050 (C7), level of the
shared resource (C8), year until which fossil gas used to cover peak demand is permitted (C9), accounting for direct
electric heating (C10), conditional switch (C11); for each measure, its mode (`auto` / `fiks` / `isklj`) and share of
potential (from row 13); support intensities by investment owner. From column N onwards is the quick scenarios table
(`DB_preseti`) — values may be formulas referencing the Master workbook.

**Rules (`DB_Motor`), in calculation order:**

- Annual balance 2026–2050. The renovated share of the stock is the sum of annual rates (at most 100%); heat demand =
  baseline demand − savings at 100% × share.
- Heat delivery by the district heating system grows **following the shape of the reference trajectory** from the
  Master workbook towards the slider value:
  progress = (reference trajectory − its value in the first reference year) / (last − first), limited to 0–1;
  delivery = baseline + progress × (target − baseline). Production = delivery / (1 − losses).
- The electric boiler (if present) operates first, with planned heat specified by the slider; its heat **is not RES**.
  Heat storage must be enabled.
- District heating sources are selected **in LCOH order** (cheapest first), each up to the permitted quantity
  (share × potential, taking into account the commissioning year and phases). Fixed measures have priority; where they
  exceed demand, they are reduced proportionally. The remaining demand is covered by gas until the permitted year;
  after that, it is shown as uncovered demand.
- Decentralised sources are phased in linearly until 2050 and selected by the same rule for the remaining demand
  (demand − heat delivery − accounted electric heating). A shared resource is used by one centralised and one
  decentralised source: the decentralised source receives the remaining limit after subtracting the production of the
  centralised source.
- Cooling and industry are calculated outside the heating balance.
- The share of RES and waste heat in the district heating system is compared against thresholds by year (simplified
  according to Article 26 of Directive (EU) 2023/1791; thresholds are specified by the definition).
- Investment in a district heating source is booked in the first year of production (fixed component + component
  proportional to built capacity); the second phase is booked in the year in which production first exceeds the
  first-phase ceiling. Decentralised investments follow the increment in installed capacity. Network: unit cost up to the
  reference heat delivery and (assumption) above it.
- Firm capacity = capacity in operation × winter factor; it is compared with peak load. Heat storage is not firm capacity.
- System LCOH of district heating: investment annuity + fixed operating costs + heat storage + retained reserve −
  flexibility revenue + marginal cost × production + gas, divided by production. The LCOH of an individual measure is
  used only to determine its order.
- Investments by year and cumulatively, by investment owner class, with a support layer. Exploration risk (if defined)
  is shown separately, outside the total.
- Electricity balance (for information): energy for heat pumps and auxiliary systems, photovoltaics, cooling.
- Each parameter is a formula referencing a Master workbook sheet. Dashboard assumptions not found in the Master
  workbook are marked `[P]` and an orange cell; they are introduced only by a decision of the plan manager.

The **annual block** has one row per variable; column AD carries the row's **key**. The keys are the same in Excel, the Python
reference and the JS replica (`k` = measure identifier without periods and spaces, e.g. `M2.1` → `M21`):

| Keys | Meaning |
|---|---|
| `prof`, `rate`, `share`, `sav`, `Q`, `cool` | renovation profile and rate, share of the stock, savings, heating and cooling demand |
| `frac`, `D`, `prevD`, `P`, `Pn` | expansion progress, heat delivery, production (also excluding the electric boiler) |
| `cap_<k>`, `a_<k>`, `fixC`, `kfixC`, `remC` | permitted amount and production per source; fixed measures (centralised) |
| `a_ek`, `n_ek`, `el_ek`, `cx_ek`, `k_ek`, `mw_ek` | electric boiler |
| `gas`, `unC`, `resC`, `shareC`, `thr`, `stat` | gas, uncovered demand, RES, share, threshold and efficient system status |
| `decD`, `ramp`, `elT`, `elC`, `decR`, `capraw_<k>`, `resCut`, `fixD`, `kfixD`, `remD`, `unD`, `resD` | decentralised |
| `cov`, `covP`, `gap` | covered by RES, coverage, gap |
| `hl`, `mw_hl`, `hl_p`, `el_hl`, `cx_hl` · `h_ind`, `el_ind`, `mw_ind`, `cx_ind` | cooling · industry |
| `cx_<k>`, `k_<k>`, `mw_<k>`, `mwr_<k>` | investment, cumulative investment, capacity in operation (centralised), installed capacity (dec.) |
| `cx_sp`, `k_sp`, `mw_sp` · `cx_pve`, `cx_pvz` · `cx_net`, `k_net` | heat storage · photovoltaics · network |
| `peak`, `firm`, `defMW`, `resMW` · `fixM`, `varM`, `lcoh` | capacity · system LCOH |
| `cx_ren`, `cx_renP`, `cx_renV`, `c_ren` | renovation (total, public, private, cumulative) |
| `cx_op`, `cx_dn`, `cx_kom`, `cx_dec` | investments by operator, other investment owner, municipal utility company, decentralised |
| `o_<n>`, `c_<n>`, `o_tot`, `c_tot`, `s_tot` | investments by investment owner, annual and cumulative (`n`: `grad`, `op`, `dn`, `kom`, `pz`, `po`, `ind`), subsidies |
| `elHP`, `pvMW`, `pvG`, `pvS` | electricity balance |

Rows for roles that the city does not have do not exist (e.g. without an electric boiler there is no `a_ek`).

**Outputs (`DB_Izlazi`):** annual series, table of measures (built amount, first year, capacity, investment, LCOH, investment
owner), indicators and flags, and **control against the Plan's target scenario** (engine / Master workbook / difference /
tolerance / status / source in the Master workbook) — applies to the default inputs.

**Scenarios (`DB_Scenariji`):** one row per saved scenario — inputs and key results in 2050.

**Named ranges:** `DB_ulaz_skalari`, `DB_ulaz_dinamika`, `DB_ulaz_mjere`, `DB_ulaz_potpore`, `DB_preseti`,
`DB_motor_parametri` (name, value, unit, source, quality, key), `DB_motor_mjere`, `DB_motor_kontrolne`,
`DB_motor_blok`, `DB_motor_kljucevi`, `DB_izlaz_godisnje`, `DB_izlaz_mjere`, `DB_izlaz_pokazatelji`,
`DB_izlaz_kontrola`, `DB_scenariji`, `DB_meta`.

## 4. Three implementations of the same rules

| Where | Role |
|---|---|
| `skripte/build_engine.py` (`Plan._godisnji_blok`) | formulas in Excel — **source of truth** |
| `skripte/test_engine.py` (`reference`) | independent Python calculation; must match Excel |
| `app/static/app.js` (`run`) | JS replica for operation without Excel and for the published replica; must match Excel |

Every rule change is made in all three. All three read the structure from meta, so changing the list of measures in the
definition does not require code changes.

## 5. Application

- **Flow:** moving a slider sends inputs to the server; inputs are written into `DB_Ulazi` of the snapshot (in memory
  only), Excel recalculates, the whole annual block is read via named ranges, and the interface plots it. At most one
  request is in flight, so when dragging, the latest state wins. The response time is several tens of milliseconds.
- **Master workbook snapshot:** on startup the Master workbook is copied to `~/.pgh_dashboard/snimka` (outside OneDrive;
  can be changed with variable `PGH_SNIMKA`) and Excel opens the copy read-only. When the Master workbook changes on disk,
  the snapshot is refreshed. The canonical Master workbook remains free. The default state (target scenario) is read from
  the snapshot before the first write.
- **Write:** “Upiši u Master” (Write to Master) adds a row into `DB_Scenariji` of the canonical Master workbook using a
  separate short-lived Excel instance; it refuses if the Master workbook is open.
- **Protection:** the server listens only on `127.0.0.1`; requests that trigger an action require the header
  `X-PGH-Dashboard` and host and origin validation; the GIS credential is read from Windows Credential Manager into memory
  only, and the user initiates login by pressing a button.
- **Without Excel**, the application runs on the JS replica if parameters were exported into the data folder; **without
  the data folder**, it runs with Excel and the engine in the Master workbook, while the map is empty.
- **Shutdown:** Ctrl+C in the window, closing the window, or `POST /api/zatvori` (with header `X-PGH-Dashboard: 1`).

## 6. Checks

| Check | Tool | Criterion |
|---|---|---|
| Definition is complete and consistent | `pgh_definicija.py` (for every script) | list of all errors at once; a template with `POPUNI` is rejected |
| Excel = independent Python calculation | `skripte/test_engine.py <kopija>` | difference < 10⁻⁶ throughout the annual block (typically 10⁻¹²), all keys covered |
| Rest of the Master workbook remains intact | `skripte/usporedi_listove.py <prije> <poslije> --dopusti <list evidencije>` | no differences outside sheets `DB_*` |
| JS replica = Excel | `dump_engine.py` + application address `…/?paritet=1` | same, over all rows of the block |
| Engine against Plan | control table in `DB_Izlazi` and in the interface | every deviation has an explanation in the city's logbook |

## 7. City data folder

It is outside the repository (recommendation: in the city folder on SharePoint, e.g. `…\8_Radno\Dashboard_podaci`).
It is specified to the application and scripts with `--podaci` or variable `PGH_PODACI`.

| File | Created by | Contents |
|---|---|---|
| `definicija_grada.py` | `skripte/novi_grad.py` (from `predlozak/`), filled in with decisions of the plan manager | all city-specific information for the engine and interface |
| `DNEVNIK_GRADA.md` | `skripte/novi_grad.py` (from `predlozak/`) | decisions, status, open issues, explanations of deviations |
| `ULAZI_MOTORA.md` | `skripte/izgradi.py` (`popis_ulaza.py`) | list of all engine references to the Master workbook (“input contract”) |
| `params_lokalno.json` | `skripte/izgradi.py` (`dump_engine.py`) | meta, scalars `P` and table of measures `T` (for both switch states), `ctrl`, default state, quick scenarios, control |
| `engine_dump.json` | `skripte/izgradi.py` (`dump_engine.py`) | Excel results for checking the JS replica (`?paritet=1`) |
| `karta_grada.py` | `skripte/novi_grad.py` (from `predlozak/`) | map extent, measure and network layers, sheets and catalogue of spatial plans — for the map |
| `mapdata_lokalno.json` | `skripte/karta_osnovna.py` from city GIS layers | base map in pixels: network, zones, routes, locations |
| `karta/…` | `skripte/karta_pp/izgradi_kartu.py` | spatial plan layers, restriction levels, intersections with measures, base maps |
| `karta_postavke.json` | `skripte/novi_grad.py` (from `predlozak/`) | connection to GIS server (without password) — optional |
| `preslika/…` | `prototip/build_artifact.py` | page for publication and list of accompanying files |

## 8. Technical pitfalls

- **Excel and synchronised folders.** Excel opens a file in a OneDrive/SharePoint folder as a cloud document (AutoSave,
  co-authoring, version reconciliation); a dialog in a hidden instance blocks automation. Automation therefore works only
  on a copy or snapshot outside the synchronised folder.
- **Busy Excel.** `RPC_E_CALL_REJECTED` and `RPC_E_SERVERCALL_RETRYLATER` mean “try again” — calls after opening the
  workbook are wrapped in a retry mechanism (`_retry`).
- **Shutdown.** The application-owned instance is shut down using `Quit`; if it does not respond, only that process is
  terminated via the handle opened on startup. Third-party Office processes are never terminated. After `Quit`, Excel
  can take as long as a minute to close (measured 3–60 s); this is not a leftover instance.
- **Row shifts in the Master workbook.** Inserting a row in a source sheet shifts what the engine's formulas read. After
  each revision of the Master workbook, check references (`ULAZI_MOTORA.md`) and rebuild the engine.
- **Reference years.** The trajectory base year must be ≤ 2026; the reference heat delivery trajectory in the first
  reference year should equal baseline heat delivery, otherwise the engine will not reproduce the trajectory in the
  Master workbook (visible in the control).
- **LCOH order in formulas** uses `COUNTIF` with a criterion constructed from a number. This has been tested with
  regional settings using a decimal comma; if the ranking is different under another setting, `test_engine.py` reports
  this as a difference.
- **Text that begins with the character “=”** entered into a cell outside Excel becomes an invalid formula and the
  workbook cannot be opened without repair. Enter such text as text.
- **`openpyxl` for reading only.** Saving a workbook with charts and pivot tables through `openpyxl` destroys them.
- **Virtualised folders.** Processes launched from applications installed as a Windows package see `%LOCALAPPDATA%` as a
  private copy that Excel cannot see; keep working files in the user's folder or in `C:\pgh-rad`.
- **Code page.** On Windows, set `PYTHONIOENCODING=utf-8` before printing text with diacritics.
- **Replica.** The page for publication has a size limit, so base map rasters are reduced; scripts only from permitted
  CDNs; check light and dark themes and mobile device width.

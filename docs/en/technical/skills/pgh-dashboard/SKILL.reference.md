---
name: pgh-dashboard
description: Creation of the Heating and Cooling Plan (PGH) scenario dashboard for a city using this template — engine in the city's Master workbook, local application, map showing district heating system expansion (network, zones, routes, measure locations, spatial-plan layers) and a publishable replica (artifact). Use when the user says “/pgh-dashboard”, “dashboard za grad X” (dashboard for city X), “postavi dashboard” (set up the dashboard), “napravi kartu za dashboard” (create a dashboard map), “širenje mreže na karti” (network expansion on the map), “izgradi motor u Masteru” (build the engine in the Master workbook), “objavi presliku dashboarda” (publish the dashboard replica) or resumes work on a city's dashboard.
---

# PGH dashboard — guidance from blank to published

You guide the user; the user makes the decisions. The rules in `CLAUDE.md` apply without exception (the canonical Master workbook only with approval, city data outside the repository, nothing is invented or copied from the demo or another city, passwords only in Windows Credential Manager, Office processes belonging to others are not stopped). Run commands from the repository root; set `PYTHONIOENCODING=utf-8` before Python commands. Python is `.venv\Scripts\python` if it exists, otherwise `python`.

## 0. Establish the status (always first)

1. Which city? Where are the Master workbook, the city data folder and (for the map) the GIS layers? Who is the plan manager?
2. Does `.venv` exist? If not: the user runs `Postavi.cmd` (venv, packages, test on the demo city). Do not continue until the demo ends with `U REDU` — this proves that Excel, Python and the application work on that computer.
3. Does the data folder with `DNEVNIK_GRADA.md` exist? If so, read it and resume from where work stopped. If not:

   ```
   python skripte\novi_grad.py "<Naziv grada>" --podaci "<mapa grada>\8_Radno\Dashboard_podaci" --master "<Master grada>"
   ```

## 1. Decisions (gate K1) — before any build

Read the Plan and the Master workbook **read-only** (`openpyxl`, once with `data_only=False`, once with `True`). Ask questions in rounds, each with a recommendation and rationale; immediately record the answers in `DNEVNIK_GRADA.md`:

1. Plan measures and their roles (`docs/DEFINICIJA_GRADA.md`, part 4). All measures in the Plan, and only those. A measure that does not fit any role is an open issue `[O]` — do not force it into another form.
2. Target scenario (default inputs) and where it is in the Master workbook.
3. Conditional switch and shared resource — whether they exist.
4. Dashboard assumptions `[P]` — only those not available in the Master workbook, with a value and source.
5. Quick scenarios and indicators for the check against the Master workbook.

Then complete `definicija_grada.py` (every `POPUNI`). Each figure is a formula referencing a cell of the Master workbook. Show the user `ULAZI_MOTORA.md` (generated in the next step) and ask for confirmation of the input list.

## 2. Engine: construction and checks with a single command

```
python skripte\izgradi.py --podaci "<mapa podataka>" --master "<Master grada>"
```

Work exclusively on copies in `C:\pgh-rad\<grad>`. The process must finish with all six ticks. Then:

- Explain each `odstupa` in the check against the Plan with the user and enter it in the diary (most often: annual balance versus the hourly or daily model in the Plan). If the reason is an error in the definition, correct it and repeat. Do not widen the tolerance.
- Run the application on the copy and check `…/?paritet=1` → `U REDU`.
- Errors: the script message states what is wrong; common causes are listed in `UPUTA.md`, part G.

## 3. Writing to the canonical Master workbook (gate K2) — only with explicit approval

Show the user a numbered list of changes (four new `DB_*` worksheets, named ranges, log entries) and the results of checks. After approval: backup of the canonical Master workbook → build on a fresh copy with `--zamijeni --log "odobrio Ime Prezime, datum"` → `usporedi_listove.py … --dopusti <list evidencije>` → copy into place while nobody has the Master workbook open (copying, not moving) → the user opens it and confirms it opens correctly. Then run `dump_engine.py` on that copy and the launcher `Pokreni_lokalno_<grad>.cmd`.

## 4. Map: expansion of the district heating system on a GIS background

The dashboard also works without the map; the map is added in three independent steps (`docs/KARTA.md`). The map additionally requires `pip install --only-binary=:all: -r requirements-karta.txt`.

**4a. Base map** — network, expansion zones, routes and measure locations from the city's GIS layers (EPSG:3765):

1. In `karta_grada.py`, complete `PROSTOR` (extent: `X0`, `Y1`, `RES`, `W`, `H`), `MJERE_SLOJEVI` and `OSNOVNA_KARTA`. The layers need the attributes: locations `mjera`, `naziv`; routes `mjera`, `naziv`; zones `zona` (and, where possible, `tip`, `povrsina_ha`). The identifiers in attribute `mjera` must be measure identifiers from the definition (`'C1'`, `'C2 + S1'`).
2. `python skripte\karta_osnovna.py "<mapa podataka>" --grad "<mapa podataka>\karta_grada.py"` — the script checks identifiers and zones against the definition; resolve the warnings before continuing.
3. Expansion logic: in `SUCELJE['zone']` of the definition, list the zones in the order of connection, with the indicative zone heat amount (`g`, GWh) and the condition measure (`uvjet`), or provide these as zone layer attributes (`toplina_gwh`, `uvjet_mjera`). The zone heat amount is a planning quantity with an identified source — if it is missing, ask the user; do not estimate it yourself.

If the measure layers do not exist, producing them is the task of the Plan's spatial analysis (the `pgh-prostorni` agent from the PGH toolkit), not the dashboard — tell the user rather than drawing approximate zones.

**4b. Spatial-plan layers and constraint overlay** — the `skripte\karta_pp\` pipeline (PDF with layers → georeferencing → areas → map), `docs/KARTA.md`, part 2:

1. Check with the user whether the sheet PDFs have layers (a scanned sheet is entered in `NEDOSTAJE`, not drawn approximately).
2. In `karta_grada.py`, enter `PLANOVI`, `LISTOVI`, `PDF_MAPA`, `PDF_PODLOGA`, then run
   `python skripte\karta_pp\izgradi_kartu.py C:\pgh-rad\<grad>\karta "<mapa podataka>" --grad "<mapa podataka>\karta_grada.py"`.
   The first run extracts layers and stops at georeferencing.
3. Perform georeferencing (`georef_mreze.py … --slicnost`) with the user: which network from the sheet, with which network of known coordinates. Show the median deviation and the difference between the transformations from the two networks; do not continue without user confirmation.
4. Repeat the command from step 2. Use the list of “slojevi PDF-a kojih nema u katalogu” (PDF layers absent from the catalogue) and the legend on the sheet to compile `NAZIVI`; propose levels (`RAZINE`) with a rationale (regulation or provision of the plan) and give them to the user for confirmation — these remain proposals `[P]` until confirmed by legal analysis. Repeat the command until the catalogue is complete.
5. Compare zone areas to the plan text and review the map in the dashboard (“Slojevi” — Layers, “Preklop ograničenja” — Constraint overlay).

**4c. Connection to the GIS server** — `karta_postavke.json` and `Pohrani_GIS_prijavu.cmd`. Only the user initiates login; the password is not entered anywhere except the Windows dialogue.

## 5. Publishing a replica (gate K3)

Preconditions: fresh parameters (`dump_engine.py`) and calculation parity `U REDU`. Then:

```
python prototip\build_artifact.py --podaci "<mapa podataka>"
```

The output is a complete page ready for publication (`<!DOCTYPE html>`, title, `claude:search` search description compiled by the script itself; different text: `--opis "…"`, two to four sentences, fewer than 600 characters, only what the page displays). If your publishing tool adds the page skeleton itself, build with `--bez-kostura`.

Read the generated page, check with the user that it contains nothing confidential, then publish it as an artifact: the page `preslika\<grad>_dashboard.html` as `index.html`, accompanying files from `<grad>_dashboard_files.json` (published path → local file). With each new version update the **same** artifact so that the link stays the same and send only the map files that have changed; enter the address in the diary. Link sharing is enabled by the owner.

## 6. At the end of every session

Update `DNEVNIK_GRADA.md`: status, decisions, open issues, explanations of deviations, replica address. Nothing from the city data folder goes into the repository; check `git status` before `git add`.

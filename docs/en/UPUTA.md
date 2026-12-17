# Guide — heating and cooling plan scenario dashboard for your city

[Original Croatian](../../UPUTA.md) | [Română](../ro/UPUTA.md)

For colleagues preparing heating and cooling plans and wishing to build a scenario dashboard for their own city using the same engine and logic. Work is performed in **Claude Code** (desktop application or terminal). This guide sets out the sequence to follow. The technical description is in `docs/KAKO_RADI.md`.

**Shortest route:** `Postavi.cmd` (part A) → `/pgh-dashboard <grad>` in Claude Code. Claude then guides you through C, D and E and runs commands; you make decisions and approve the gates. The instructions remain the authoritative workflow description, both for manual steps and for checking Claude's work.

**Three rules throughout:**

1. **Code is shared, data are yours.** The repository is public. Do not put anything from your city into it: Master, definition, map or generated replica.
2. **The city's Master calculates figures.** The engine consists of new `DB_*` sheets; existing cells remain untouched. Modify the authoritative Master only after checks and explicit approval of the plan manager.
3. **The plan manager decides.** Claude Code asks questions in rounds with recommendations; record decisions in the city log before building.

**What you need for your city:**

| For | What | Source |
|---|---|---|
| Engine and interface | City Master workbook with measures, potentials, costs and target scenario | City's heating and cooling plan |
| Network expansion map | GIS layers in EPSG:3765: heat network, measure locations and routes, expansion zones | Spatial analysis of the plan |
| Overlay with spatial plans | PDF maps with preserved layers and at least one grid of known coordinates for georeferencing | City, network operator |

The dashboard works with just the Master; add map and overlays when layers are available. EPSG:3765 is the Croatian source workflow CRS, not an automatically validated CRS for Romania.

Contents: [A. Setup](#a-setup) · [B. Demo city test](#b-demo-city-test) · [C. Your city: engine](#c-your-city-engine) · [D. Map](#d-map) · [E. Publish replica](#e-publish-replica-claude-artifact) · [F. Maintenance](#f-maintenance) · [G. Common errors](#g-common-errors).

---

## A. Setup

Once per computer.

1. **Requirements:** Windows 10/11, Microsoft Excel (desktop, Microsoft 365), [Python](https://www.python.org/downloads/) 3.12 or later (tested on 3.14; enable “Add python.exe to PATH” during setup), [Git](https://git-scm.com/download/win), Claude Code.
2. **Clone the repository outside OneDrive** (synchronised folders interfere with Git and Excel):

   ```powershell
   git clone https://github.com/ivanprzulj-max/Plan_G-H_Dashboard.git C:\repos\Plan_G-H_Dashboard
   ```

3. **Double-click `Postavi.cmd`** in the repository folder. This creates the `.venv` virtual environment, installs packages from `requirements.txt` and runs the full procedure on a fictional city (part B). Working copies go to `C:\pgh-rad`; specify another folder outside OneDrive with the `PGH_RAD` environment variable.

   Manual alternative: `python -m venv .venv` then `.venv\Scripts\python -m pip install -r requirements.txt`. For the map (part D) also run `.venv\Scripts\python -m pip install --only-binary=:all: -r requirements-karta.txt`.

4. **Claude Code:** open `C:\repos\Plan_G-H_Dashboard` as a project; the rules (`CLAUDE.md`) and `/pgh-dashboard` command load. Add your city folder as an additional session folder and enter:

   ```
   /pgh-dashboard <naziv grada>
   ```

In PowerShell before manually running scripts set `$env:PYTHONIOENCODING = "utf-8"` (outputs contain diacritics).

---

## B. Demo city test

`Postavi.cmd` performs on the fictional "Demograd" exactly what you will do for your city: creates the Master, builds the engine on a copy, checks it and exports parameters. It must end as follows (original output):

```
  [✓] Definicija i popis ulaza
  [✓] Kopije Mastera izvan OneDrivea
  [✓] Gradnja motora (0 grešaka u ćelijama)
  [✓] Motor = neovisna referenca
  [✓] Ostatak Mastera netaknut
  [✓] Parametri za sučelje i presliku
  Kontrola naspram ciljnog scenarija Plana: 4 od 4 ✓
```

This confirms that Excel, Python and scripts work on your computer. Answer “D” at the final prompt to open the demo dashboard (`http://127.0.0.1:8765/`); `http://127.0.0.1:8765/?paritet=1` must report `U REDU` (OK). Stop the application with Ctrl+C in its window.

Open `demo\definicija_grada.py` and `C:\pgh-rad\demo\poslije\MasterSheet_Demo.xlsx` (`DB_*` sheets): this is a model of what you will build for your city. The same steps as individual commands are in `demo\README.md`.

---

## C. Your city: engine

### C-1. Prepare the data folder

```powershell
.venv\Scripts\python skripte\novi_grad.py "<Naziv grada>" --podaci "<mapa grada>\8_Radno\Dashboard_podaci" --master "<Master na SharePointu>"
```

The following are created (existing files are not overwritten):

| What | Where | Purpose |
|---|---|---|
| `definicija_grada.py` | City data folder | All city-specific engine and interface information (complete in C-3) |
| `DNEVNIK_GRADA.md` | City data folder | Decisions, status, open issues; maintain from day one |
| `karta_grada.py`, `karta_postavke.json` | City data folder | Map settings (part D) |
| `prije\`, `poslije\` | `C:\pgh-rad\<oznaka grada>\` | Working Master copies outside OneDrive |
| `Pokreni_lokalno_<oznaka>.cmd` | Repository root (not tracked by Git) | Double-click to launch the city's dashboard |

The data folder is within your city folder on SharePoint, never in the repository (the script rejects this).

### C-2. Decisions (rounds of questions)

Claude Code reads the Plan and Master (read-only) and asks questions of the plan manager. No build without these decisions:

| # | Question | Decision |
|---|---|---|
| 1 | Which measures and roles? | Every measure identified in the Plan and Master, and no others. Roles: district heating source, decentralised source, storage, electric boiler, cooling, rooftop photovoltaics, PV plant, direct electric heating, industry (`docs/DEFINICIJA_GRADA.md`, section 4). |
| 2 | Target scenario? | Default dashboard inputs: renovation rate, deliveries in 2050, year until which gas is allowed, modes and shares of measures, and location in the Master. |
| 3 | Is there a conditional switch and a shared resource? | E.g. a decision unlocking a measure; biomass limit shared by two sources. |
| 4 | Dashboard assumptions `[P]`? | Only what is missing from the Master, with value and source. Everything else is a formula referencing the Master. |
| 5 | Quick scenarios and checks? | Interface buttons; indicators continuously comparing the engine with the Master target scenario. |

If a measure fits no role or the Master lacks a required input, record an **open issue `[O]`** in the log, not an assumption. Do not copy anything from the demo or another city.

### C-3. City definition

Complete `definicija_grada.py` according to the decisions (Claude Code assists). Every field is described in `docs/DEFINICIJA_GRADA.md`. Every figure is a formula referencing a Master cell.

### C-4. Build and verify on a copy — one command

The Master must not be open in Excel while the script copies it.

```powershell
.venv\Scripts\python skripte\izgradi.py --podaci "<mapa podataka>" --master "<Master na SharePointu>"
```

The authoritative Master **does not change**: the script copies it to `C:\pgh-rad\<oznaka>\prije` and `\poslije` and works there.

| Step | Action | Required result |
|---|---|---|
| 1. Input list | Validate definition and write `ULAZI_MOTORA.md` — every Master cell read by engine | No errors; **review the list with the plan manager** (input contract) |
| 2. Copies | Master → `prije\` and `poslije\` | — |
| 3. Build | `DB_*` sheets in `poslije` copy | `greške u ćelijama: 0` (cell errors: 0) |
| 4. Independent check | Excel versus Python calculations in scenarios | `U REDU` (OK) |
| 5. Compare sheets | `prije` versus `poslije` | `NEMA RAZLIKA izvan listova DB_*` (no differences outside DB_* sheets) — rest of Master intact |
| 6. Parameters | `params_lokalno.json` and `engine_dump.json` in data folder | — |

The final output includes six check marks, comparison against the plan target scenario and next step. Options: `--bez-kopiranja` (work on existing copies), `--bez-usporedbe` (skip step 5 for large Master; required before writing to authoritative Master). Individual scripts (`popis_ulaza.py`, `build_engine.py`, `test_engine.py`, `usporedi_listove.py`, `dump_engine.py`) can also run separately; order in `CLAUDE.md`.

### C-5. Check against plan

The build reports engine / Master / difference / status. Each `odstupa` (deviation) requires explanation, most commonly a method difference (annual balance versus hourly or daily plan model). Record explanations and who accepted them in the city log. Do not increase tolerance merely to pass a check; fix definition errors.

### C-6. Approval and writing to authoritative Master

1. Claude Code prepares a **numbered list of changes** (four new sheets, named ranges, log entries) and verification results. The plan manager explicitly approves.
2. Back up the authoritative Master in the city folder (e.g. `…\Radno\_rev_<datum>\`).
3. Build on a fresh copy with a log entry, then repeat checks:

   ```powershell
   .venv\Scripts\python skripte\build_engine.py C:\pgh-rad\<grad>\poslije\<Master>.xlsx --definicija "…\definicija_grada.py" --zamijeni --log "odobrio Ime Prezime, 4. 11. 2026."
   .venv\Scripts\python skripte\test_engine.py C:\pgh-rad\<grad>\poslije\<Master>.xlsx
   .venv\Scripts\python skripte\usporedi_listove.py C:\pgh-rad\<grad>\prije\<Master>.xlsx C:\pgh-rad\<grad>\poslije\<Master>.xlsx --dopusti <list evidencije>
   ```

4. While nobody has the Master open, copy (do not move) the file from `poslije\` to the authoritative location. Open in Excel to check no warnings and all `DB_*` sheets present.
5. Export parameters from that final copy:

   ```powershell
   .venv\Scripts\python skripte\dump_engine.py C:\pgh-rad\<grad>\poslije\<Master>.xlsx --podaci "<mapa podataka>"
   ```

Do not write anything to the SharePoint project folder without approval.

### C-7. Launch

Double-click `Pokreni_lokalno_<oznaka>.cmd` (created in C-1; the Master and data folder paths can be corrected in it). Or:

```powershell
.venv\Scripts\python app\app.py --master "<Master na SharePointu>" --podaci "<mapa podataka>"
```

The application uses its own snapshot of the Master, so the Master may be open in Excel. Check `http://127.0.0.1:8765/?paritet=1` → `U REDU`. Comparison against Master is visible at page bottom. Before writing to the authoritative Master, launch on the copy in `poslije\` (command printed by `izgradi.py`).

---

## D. Map

Dashboard works without map; mapping has three independent steps. Details, layer attributes and display rules: `docs/KARTA.md`. Additional packages are required (A, step 3).

### D-1. Basic map — expanding district heating

The map shows the existing network, expansion zones connected as delivery grows, and measure routes and sites activated with measures. It is built from city GIS layers (EPSG:3765):

1. In `karta_grada.py`, complete `PROSTOR` (map extent), `MJERE_SLOJEVI` (locations, routes, zones) and `OSNOVNA_KARTA` (heat network; optional constraints, roads, rivers, location display). The `mjera` attribute must contain measure labels from the city definition.
2. Specify zones in connection order with indicative heat and conditional measure (`SUCELJE['zone']`) in the city definition, or provide zone layer attributes (`toplina_gwh`, `uvjet_mjera`).
3. Run:

   ```powershell
   .venv\Scripts\python skripte\karta_osnovna.py "<mapa podataka>" --grad "<mapa podataka>\karta_grada.py" --definicija "<mapa podataka>\definicija_grada.py"
   ```

Produces `mapdata_lokalno.json`; output lists network length, locations, routes, zones and checks against definition. Measure layers are outputs of the plan spatial analysis; if unavailable, the dashboard does not replace them with a rough drawing.

### D-2. Spatial plan layers and constraint overlays

If the plan maps are layered PDFs, the `skripte\karta_pp\` pipeline extracts layers, georeferences, and calculates intersections with measures. All city-specific information (sheets, layer catalogue, constraint levels) belongs in `karta_grada.py`. Then run one command, repeating until the catalogue is complete:

```powershell
.venv\Scripts\python skripte\karta_pp\izgradi_kartu.py C:\pgh-rad\<grad>\karta "<mapa podataka>" --grad "<mapa podataka>\karta_grada.py"
```

The script stops at georeferencing (the only stage requiring judgement) and reports what to do; see `docs/KARTA.md`, part 2, for process and checks. Constraint levels are proposed `[P]` until confirmed by legal analysis.

### D-3. GIS server connection (optional)

`karta_postavke.json` (data folder) and `skripte\Pohrani_GIS_prijavu.cmd`, run by the **user**. Never enter a password in files, commands or Claude conversations. Only the user initiates login in the interface.

---

## E. Publish replica (Claude artifact)

The replica is a standalone page: same interface and map, calculations run in the browser (JS replica of engine) without Excel.

1. Requirements: fresh parameters exported from Master (C-4 or C-6) and `U REDU` parity (C-7).
2. Build:

   ```powershell
   .venv\Scripts\python prototip\build_artifact.py --podaci "<mapa podataka>"
   ```

   Creates `<mapa podataka>\preslika\<grad>_dashboard.html` and `<grad>_dashboard_files.json` (map file list). The complete page is ready for publication; title and short search description (`claude:search`) are generated from the city name and page content. Set a different description with `--opis "…"`: two to four sentences, fewer than 600 characters, only visible information (no personal names or data absent from the page).
3. In Claude Code: *Publish `<…>\preslika\<grad>_dashboard.html` as an artifact; supporting map files are listed in `<grad>_dashboard_files.json`.* Claude reads the page before publication, publishes it (page as `index.html`, map files at listed paths) and returns the link. Initially private; link sharing is enabled by owner.
4. Publish every new version at **the same address** (ask Claude to update the existing artifact) so shared links remain valid. Record address in city log.

Before sharing, confirm there is no confidential information: the replica includes Master parameters and measure names. Anyone with the link sees everything.

The same page works outside Claude, on any static host: copy the `karta\` folder alongside. If the publication tool adds the HTML skeleton itself and requires only content, build with `--bez-kostura`.

---

## F. Maintenance

| When | Action |
|---|---|
| **Master revision** | Check `ULAZI_MOTORA.md` (inserted rows shift references!) → repeat C-4 to C-7 → rebuild replica. |
| **Change in measures or target scenario** | Record decision → modify definition → C-4 to C-7. |
| **New or revised GIS layers** | D-1 (`karta_osnovna.py`); if locations, routes or zones changed, also D-2 (`izgradi_kartu.py` — repeats mapping only) → rebuild replica. |
| **New code version** | `git pull` in repository. If engine version has changed (build output), repeat C-4 to C-7. |
| **Core improvement** | Branch or pull request to repository; change rules in all three implementations and pass checks. |

Do not keep your code changes only locally: propose them to the repository or do not make them; otherwise the next `git pull` may cause conflicts.

---

## G. Common errors

| Symptom | Cause and remedy |
|---|---|
| `Postavi.cmd`: “Python 3.12 ili noviji nije pronađen” | Python not installed/not on PATH (or Microsoft Store shortcut appears). Install from python.org with “Add python.exe to PATH” and open new window. |
| `Postavi.cmd` stops installing packages | Internet unavailable or firewall blocks access; manually run `.venv\Scripts\python -m pip install -r requirements.txt` and read output. |
| Script reports “oznaka POPUNI ostala je u …” | Definition incomplete. |
| “Master je otvoren u Excelu” | Close Master (or run `izgradi.py --bez-kopiranja` on existing copies). |
| Build: `greške u ćelijama` greater than 0 | Formula points to missing sheet or empty cell; output shows sheet, row and column. |
| `#N/A` in delivery or cooling row | Reference path base year is later than 2026 or milestone-year columns incorrectly specified. |
| Check: intermediate-year deliveries deviate | First milestone-year reference path differs from base delivery. |
| Excel “Can't Save Your Changes” or script hangs | Master opened in synchronised folder. Run scripts only on copy in `C:\pgh-rad`. |
| Application: “Master nema ugrađen motor ove verzije” | Master lacks `DB_meta`; engine not built or older version; build it (C-4). |
| Application: “Nema parametara grada” | Neither `--master` nor folder containing `params_lokalno.json` specified. |
| “Upiši u Master” refuses write | Master open in Excel; close and repeat. |
| Parity is not `U REDU` | Parameters from another Master version — repeat export (`dump_engine.py`); if persists, report core error. |
| Empty map | Data folder lacks `mapdata_lokalno.json` (D-1). |
| Zones drawn but not connected | Missing zone heat: `SUCELJE['zone']` in definition or `toplina_gwh` layer attribute; zone names must match. |
| `karta_osnovna.py`: identifier warning | Layer attribute `mjera` does not match definition's measure label; correct layer or definition. |
| `izgradi_kartu.py` stops with “Nedostaje: georef_….json” | Expected first run: georeference (`docs/KARTA.md`, 2.2), repeat. |
| `izgradi_kartu.py`: “u radnoj mapi nedostaje … slika maski” | Only `<LIST>.pkl` copied, without accompanying sheet images. Re-extract using same command with `--od slojevi --listovi <LIST>`. |
| Mapping package installation attempts source build | Always use `--only-binary=:all:`; `fiona` not necessary. |
| Incorrect č, ć, ž or `UnicodeEncodeError` | Set `$env:PYTHONIOENCODING = "utf-8"` before scripts. |
| Hidden Excel remains in Task Manager | After app/script closure hidden Excel instance can remain for about a minute (measured 3–60 s) and disappears on its own. Do not terminate Excel blindly; your own open document may be among the processes. |

*English translation of the original Croatian guide. Original commands, configuration keys, file paths and Croatian console messages are retained. The localisation does not constitute a test of the dashboard, of platform behaviour, or of Romanian GIS compatibility.*

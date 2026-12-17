# PGH scenario dashboard — instructions for Claude Code

This repository is a **neutral template** for the Heating and Cooling Plan (PGH) scenario dashboard: a calculation engine in the form of `DB_*` worksheets in the city's Master workbook (Excel via COM), a local web application and a publishable replica (artifact). Colleagues use it to create a dashboard for **their own** city.

**The repository contains only code, templates, instructions and a fictional demo. No city data may enter the repository** — neither the Master workbook, city definition, parameters, map, generated replica, nor diary. Everything specific to a city resides in the *city data folder* and is read from the *city definition*.

Before doing any work, read:
- `UPUTA.md` — the step-by-step procedure (setup, demo, new city, map, publication, maintenance);
- `docs/DEFINICIJA_GRADA.md` — all fields of the city definition;
- `docs/KAKO_RADI.md` — engine rules, keys, application, checks, pitfalls;
- `docs/KARTA.md` — when working on the map: rules for displaying network expansion, input layers, spatial-plan pipeline;
- the city diary (`DNEVNIK_GRADA.md` in the city data folder), if it exists — it contains decisions and status.

The `pgh-dashboard` skill (`.claude/skills/pgh-dashboard/SKILL.md`; the user invokes it with `/pgh-dashboard <grad>`) provides the same procedure as a sequence of steps for guiding the user from a blank dashboard to a published one.

## How to guide the user

First establish: which city, where the Master workbook is, where the city data folder is, who the plan manager is, and whether `Postavi.cmd` has completed successfully (UPUTA, parts A and B). If there is no data folder, create it with `skripte\novi_grad.py`. Then follow part C in order. Pose the decisions from C-2 **in rounds of questions**, each with a recommendation and brief rationale; record what is agreed in the city diary before building. Do not skip the approval gates:

| Gate | Before what | What the user approves |
|---|---|---|
| K1 — definition | building the engine | list of measures and roles, target scenario, assumptions `[P]`, list of inputs (`ULAZI_MOTORA.md`) |
| K2 — Master workbook | writing into the canonical Master workbook | numbered list of changes, check results, explanations of deviations in the checks |
| K3 — publication | sharing the replica | that the page contains nothing confidential and who receives the link |

## Non-negotiable rules

1. **All figures are calculated by the city's Master workbook.** The engine comprises new worksheets `DB_Ulazi`, `DB_Motor`, `DB_Izlazi`, `DB_Scenariji` and named ranges `DB_*`; they only reference existing worksheets. No existing cell of the Master workbook changes.
2. **The dashboard displays every measure identified by the city's Plan and Master workbook — and no others.** A measure missing from the Master workbook is not added, not even with parameters “borrowed” from a related measure, the demo or another city.
3. **Do not invent figures, regulations or sources.** Each parameter is a formula referencing a cell of the Master workbook. If the datum is unavailable: label it `[O]` and ask the user. A dashboard assumption is permitted only with an explicit user decision, labelled `[P]`, with its source. Demo figures are fictional and are never a source.
4. **The canonical Master workbook changes only with explicit user approval.** Sequence: copy outside OneDrive → build → `test_engine.py` → `usporedi_listove.py` → numbered list of changes → approval → backup → build with `--log` → copy into place → verify that it opens. Without approval, nothing is written to the project folder on SharePoint.
5. **Modify Excel and Word files only via COM** (`DispatchEx`, an independent hidden instance); `openpyxl` only for reading. The Master workbook contains charts and pivot tables that `openpyxl` destroys when saving.
6. **Never terminate Office processes that you did not start yourself.** Close your own instance with `Quit`. Stop the local application via `POST /api/zatvori` (header `X-PGH-Dashboard: 1`), not by killing the process. Do not click buttons in Office dialogues without the user's decision.
7. **The Master workbook is not opened in Excel directly from a synchronised folder.** The application works on a local snapshot (`~/.pgh_dashboard/snimka`), and the scripts on a copy outside OneDrive (`C:\pgh-rad\<grad>`).
8. **Credentials only in Windows Credential Manager.** Passwords, keys and tokens do not enter code, files, logs, commands or conversation. Login to the GIS server is initiated exclusively by the user (button in the interface, `Pohrani_GIS_prijavu.cmd`); never initiate it yourself.
9. **City data belong in the city data folder, not in the repository.** The repository is public. `.gitignore` excludes the usual files, but check `git status` before every `git add`. Nothing marked as confidential goes into the published replica either.
10. **The user makes the decisions.** The choice of measures and roles, the target scenario, assumptions and anything not unambiguously specified in the Master workbook must be put to the user as a question with a recommendation.
11. **Retain the appearance of the interface** (layout, colours, charts, map). Names, texts and the list of measures are changed for each city through the definition, not through the code. The interface code changes only when the user explicitly requests an improvement to the core.
12. **Spatial constraints have three levels** (prohibition / condition / recommendation), plus a planning prerequisite; the levels are proposals `[P]` until confirmed by legal analysis. A missing layer is listed as a gap; it is not drawn approximately.
13. **The check against the Plan must not be prettified.** Deviations are explained and recorded; the tolerance is not widened to make the check pass.

## Where everything is

| What changes | Where |
|---|---|
| Everything specific to the city (measures, references, scenarios, texts) | `definicija_grada.py` in the city data folder — **not in the code** |
| Calculation rule (core) | `skripte/build_engine.py` (formulas; source of truth), `skripte/test_engine.py` (`reference`), `app/static/app.js` (`run`) — always all three |
| Layout of the `DB_*` worksheets | `build_engine.py` (`Plan`); reading is via metadata (`app/db_listovi.py`) |
| Interface | `app/static/index.html`, `app.js`, `karta_pp.js` |
| City map | `karta_grada.py` (extent, layers, catalogue) and `karta_postavke.json` in the city data folder; `mapdata_lokalno.json` and `karta\` are script outputs and are not edited manually |
| Rules for displaying network expansion on the map | `renderMap` in `app/static/app.js` (description: `docs/KARTA.md`, 1.1) |

## Sequence after every change to the definition, core or revision of the Master workbook

With one command, using copies (the canonical Master workbook remains untouched):

```
python skripte\izgradi.py --podaci <mapa podataka> --master <Master grada>       → šest kvačica
aplikacija nad kopijom …/?paritet=1                                              → U REDU
python prototip\build_artifact.py --podaci <mapa podataka>
```

`izgradi.py` runs the following in sequence, which can also be run individually:

```
kopija Mastera u C:\pgh-rad\<grad>\prije i \poslije      (Master ne smije biti otvoren)
python skripte\popis_ulaza.py   --definicija <definicija>                       → ULAZI_MOTORA.md
python skripte\build_engine.py  <poslije>\<Master>.xlsx --definicija <definicija> [--zamijeni]
python skripte\test_engine.py   <poslije>\<Master>.xlsx                         → U REDU
python skripte\usporedi_listove.py <prije>\<Master>.xlsx <poslije>\<Master>.xlsx [--dopusti <list evidencije>]
python skripte\dump_engine.py   <poslije>\<Master>.xlsx --podaci <mapa podataka>
```

Writing to the canonical Master workbook (building with `--log "odobrio …"`) takes place only after approval. A core modification is not complete until `test_engine.py` and calculation parity have passed on the demo (`demo/`) as well, because its measure structure differs from that of any city.

## Map

```
python skripte\karta_osnovna.py <mapa podataka> --grad <karta_grada.py> --definicija <definicija>     → mapdata_lokalno.json
python skripte\karta_pp\izgradi_kartu.py <radna mapa> <mapa podataka> --grad <karta_grada.py>         → karta\pp_*.json, podloge
```

The base map is generated from the city's GIS layers (network, locations, routes, zones); the layers are outputs of the Plan's spatial analysis — if they are missing, tell the user, and do not draw approximate zones or routes. The zone heat amount (`SUCELJE['zone']`) is a planning quantity with an identified source, not an estimate. The spatial-plan pipeline stops at georeferencing: do this with the user, checking deviations (`docs/KARTA.md`, 2.2).

## Publishing a replica

`prototip/build_artifact.py --podaci <mapa>` produces a complete page (`<!DOCTYPE html>`, title, `claude:search` search description) and a list of accompanying map files. Publish it using the artifact tool: the page as `index.html`, accompanying files at the paths specified in `<grad>_dashboard_files.json` (published path → local file). If your publishing tool adds the page skeleton itself and requires only the content, build with `--bez-kostura`. For a new version, update the **existing** artifact so that the link stays the same and send only the map files that have changed. Before publishing, read the page and check K3; the search description may state only what the page itself displays — if you change it (`--opis`), use two to four sentences and fewer than 600 characters.

## Conventions

- Language: Croatian (code, comments, interface, documentation).
- Numbers in text and interface: `1 586 278,85` (space for thousands, decimal comma); put the unit next to the figure; distinguish between delivered and generated heat, and thermal and electric MW.
- Quality labels: `[M]` measured / from the Master workbook, `[P]` assumption or estimate, `[O]` open.
- Python on Windows: `PYTHONIOENCODING=utf-8` before printing text with diacritics; virtual environment and repository outside OneDrive.
- Commit: one logical change, message in Croatian, engine version in the message when the engine changes; code only.

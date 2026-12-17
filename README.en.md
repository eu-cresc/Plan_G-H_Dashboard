# Heating and cooling plan scenario dashboard — neutral template

[Hrvatski](README.md) | [Română](README.ro.md) | English

A tool for building a **heating and cooling plan (PGH) scenario dashboard** for any city. Sliders adjust the energy renovation rate, district heating expansion and deployment of measures. The dashboard immediately shows renewable coverage of demand, renewable share of district heating, system LCOH, capacity, investments by responsible entity and a map.

Three components:

1. **Calculation engine in the city's Master workbook** — `DB_*` sheets with formulas that read existing Master sheets only. Excel performs the calculations, rather than a copy of the logic.
2. **Local web application** — browser interface that operates Excel in the background; works on a laptop even offline.
3. **Publishable replica** — standalone page with a JS replica of the engine (verified to match Excel), for sharing via a link, e.g. as a Claude artifact.

**The repository contains only code, templates, instructions and a fictional demo. No actual city data.** City-specific measures, Master references, target scenario, text and map live in a city data folder outside the repository. The core reads them from the city definition.

## Quick start — three steps

Requirements: Windows, Microsoft Excel (desktop), Python 3.12 or later, Git and Claude Code.

1. Clone the repository outside OneDrive:

   ```powershell
   git clone https://github.com/ivanprzulj-max/Plan_G-H_Dashboard.git C:\repos\Plan_G-H_Dashboard
   ```

2. Double-click `Postavi.cmd`. It creates a Python environment, installs packages and runs the full workflow on the fictional city “Demograd” (Master, engine building, checks, parameters). The result must show six check marks and “Sve radi” (Everything works); it then offers the demo dashboard at `http://127.0.0.1:8765/`.
3. Open the repository folder in Claude Code and enter `/pgh-dashboard <grad>`. Claude guides you through decisions, city definition, engine construction on a copy of the Master, mapping and publication of the replica, following `CLAUDE.md`.

Manual step-by-step procedure: [English user guide](docs/en/UPUTA.md) ([original](UPUTA.md)). Keep the repository and working folders outside OneDrive.

## What the template provides and what you supply

| Template — common to all cities | Your city data — kept outside the repository |
|---|---|
| Calculation engine: selection of sources based on LCOH, annual balance to 2050, capacity, investment by responsible entity, subsidies | **City Master workbook** with measures, potentials, costs and target scenario |
| Interface: sliders, quick scenarios, scenario saving and comparison, charts, continuous comparison with the plan | **Plan manager's decisions:** measures and their roles, target scenario, assumptions |
| District heating expansion map: zones connect as deliveries grow, measure routes and locations activate when measures are deployed, network investment | **City GIS layers:** heat network, measure locations and routes, expansion zones (output of the spatial analysis) |
| Spatial plan layers, constraint levels and overlay with measures | **Spatial plan PDFs** with intact layers and catalogue of layers with levels |
| Checks: Excel = independent Python calculation = JS replica; remainder of Master unchanged | — |
| Publishable replica (artifact) with the same map and numbers | Decision on what may be shared |

## For your city — four commands

Everything else consists of decisions and completion of two city files (`definicija_grada.py`, `karta_grada.py`), guided by Claude Code. The [original guide](UPUTA.md) describes the approval gates.

| Step | Command | Result |
|---|---|---|
| Preparation | `python skripte\novi_grad.py "<Grad>" --podaci <mapa podataka> --master <Master>` | Data folder with templates, working folder, personal dashboard launcher |
| Engine | `python skripte\izgradi.py --podaci <mapa podataka> --master <Master>` | Engine in a **copy** of the Master, three checks, interface parameters |
| Network expansion map | `python skripte\karta_osnovna.py <mapa podataka> --grad <karta_grada.py>` | Basic map using city GIS layers |
| Spatial plans | `python skripte\karta_pp\izgradi_kartu.py <radna mapa> <mapa podataka> --grad <karta_grada.py>` | Plan layers, constraint levels, overlay with measures |

Write the engine to the authoritative Master and publish the replica only after explicit approval from the plan manager.

## Contents

| Path | Purpose |
|---|---|
| `Postavi.cmd` | One-time setup per computer and demo city test |
| `UPUTA.md` | Step-by-step instructions |
| `CLAUDE.md`, `.claude/skills/pgh-dashboard/` | Working rules and `/pgh-dashboard` command for Claude Code |
| `docs/KAKO_RADI.md` | Technical description: engine rules, keys, application, checks, pitfalls |
| `docs/DEFINICIJA_GRADA.md` | Reference for all city definition fields |
| `docs/KARTA.md` | Map: network expansion display rules, input layers, spatial plans pipeline and GIS server connection |
| `predlozak/` | City data folder templates: definition, mapping module, GIS settings, log, personal launcher |
| `demo/` | Fictional city: definition, Master generator, schematic map |
| `skripte/` | City preparation, engine construction and checks, parameter export, basic map and spatial plans mapping pipeline |
| `app/` | Local application (server, Excel bridge, interface) |
| `prototip/build_artifact.py` | Build publishable replica |
| `LICENCE` | EUPL-1.2 licence (official English text) |

## What has and has not been tested

Status stated by the original authors when the template was released (engine v4.0):

| Test | Result |
|---|---|
| Core versus prior single-city engine (same Master and inputs) | 61 scenarios, 202,825 values, maximum difference 5.7 × 10⁻¹⁴ |
| Excel versus independent Python calculation — real city (16 measures) | 110 scenarios, 371,250 values, maximum difference 1.4 × 10⁻¹² |
| Excel versus independent Python calculation — demo (9 measures, different structure) | 87 scenarios, 210,975 values, maximum difference 2.8 × 10⁻¹³ |
| JS replica versus Excel — real city / demo | 73,700 / 50,400 values, maximum difference 1.1 × 10⁻¹³ / 2.8 × 10⁻¹⁴ |
| Browser application (Excel mode, no Excel, publishable replica) | Tested on both examples |
| Setup and one-command build (`Postavi.cmd`, `skripte/izgradi.py`, `skripte/novi_grad.py`) | Clean repository export and empty Python environment: the script creates the environment, downloads packages (pywin32 312, openpyxl 3.1.5; around 7 MB) and passes all six demo checks in about 1.5 minutes (rerun: 15 seconds). The application calculates through Excel and confirms parity. **Spatial plan mapping packages (`requirements-karta.txt`) were not downloaded in a clean environment**; the mapping pipeline was tested with preinstalled packages of the versions in that file. |
| Basic map from GIS layers (`skripte/karta_osnovna.py`) | Real city: locations match the existing map, routes within 5 m, 99% of network within 10 m, zones match except one layer revised in the meantime |
| Browser expansion map (Excel-backed app and replica) | Both examples: zones connect in order as deliveries grow, conditional zones connect only when the measure is deployed; routes and locations follow measures; network investment matches engine output. Applies also when zones come from layer attributes rather than the definition. |
| Spatial plan map pipeline with one command (`skripte/karta_pp/izgradi_kartu.py`) | PDF to map for real city (10 sheets, 163 layers, around 14 minutes), georeferencing recalculated with template tools (`georef_mreze.py`, `sloj_u_referencu.py`); geometry, areas by level, intersections with measures and base layers match original implementation. |
| GIS server connection | Map composition from real layers tested; **server login was not retested after refactoring**. |

The engine calculates an annual balance with source selection based on LCOH. It is for scenario comparison and stakeholder discussions, not a substitute for an hourly system model or calculations in the plan. Therefore, comparison with the plan target scenario is continuously visible.

## Rules applying to everyone

- City data do not belong in the repository. Check `git status` before each `git add`.
- Modify the authoritative Master only with explicit approval of the plan manager, as described in the guide.
- Do not invent figures, regulations or sources; each parameter is a Master formula or a marked assumption `[P]`.
- Passwords and keys must not be put in code, files or conversations; use only Windows Credential Manager.

## Contributions

Submit improvements to the core (new measure roles, corrected rules, interface) as pull requests or agree them with the repository owner. Any calculation rule change must be made in all three implementations (`build_engine.py`, `test_engine.py`, `app.js`) and pass checks described in `docs/KAKO_RADI.md`, section 6.

## Licence

```
Copyright © 2026 REGEA — Regionalna energetsko-klimatska agencija Sjeverozapadne Hrvatske
Licensed under the EUPL
```

Code, templates and documentation are available under the **European Union Public Licence, version 1.2 (EUPL-1.2)**. See [LICENCE](LICENCE) for the full English text; equally authentic texts in Croatian and other EU official languages appear in the annex to Commission Implementing Decision (EU) 2017/863: <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32017D0863>.

In brief: you may use, modify and share the tool. Distributors of original or modified versions must use the same licence (or a licence designated compatible by the EUPL), provide source code and retain copyright and licence notices. The tool is provided as is, without warranties. The licence text governs, not this summary.

The licence covers the repository contents. City-specific data (Master workbooks, parameters, maps, replicas) are not included.

Chart.js 4.4.1 in `app/static/vendor/` is third-party work under the MIT licence (see `IZVOR.txt`).

*English translation of the original Croatian README. The reported tests are those of the authors; they have not been independently repeated for this translation.*


[Localisation status and limitations](LOCALIZATION.md) · [RO–EN–HR glossary](docs/GLOSSARY.md).

**Technical documentation v0.2:** [English index](docs/en/technical/INDEX.md) · [Localizare / Localisation](LOCALIZATION.md)

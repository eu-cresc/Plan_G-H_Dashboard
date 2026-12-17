# Demo — fictional city “Demograd”

Example for testing the tool from start to finish. **All figures and names are fictional**, not describing any real city; do not use as a source or defaults for your city.

| File | Purpose |
|---|---|
| `izradi_demo_master.py` | Creates `MasterSheet_Demo.xlsx` (three data sheets and empty change log) |
| `definicija_grada.py` | Fictional city definition — working example of all fields |
| `podaci/mapdata_lokalno.json` | Schematic map — sample basic map file format |

The demo intentionally differs from real plans: three district heating sources (one switch-dependent), storage without electric boiler, two decentralised sources sharing a resource, cooling, building PV and direct electric heating; no industry, PV plant or spatial plan layers. It also checks the core: changes to calculation rules must pass on the demo too.

## Launch

Simplest: double-click `Postavi.cmd` at repository root; performs all steps and offers the dashboard.

Manually, from repository root (PowerShell):

```powershell
$env:PYTHONIOENCODING = "utf-8"
.venv\Scripts\python demo\izradi_demo_master.py C:\pgh-rad\demo
.venv\Scripts\python skripte\izgradi.py --podaci C:\pgh-rad\demo\podaci --master C:\pgh-rad\demo\MasterSheet_Demo.xlsx --definicija demo\definicija_grada.py --rad C:\pgh-rad\demo
.venv\Scripts\python app\app.py --master C:\pgh-rad\demo\poslije\MasterSheet_Demo.xlsx --podaci C:\pgh-rad\demo\podaci
```

The first command creates the demo Master (folder must not contain it beforehand); second copies it into `prije\` and `poslije\`, builds the engine on a copy, checks and exports parameters.

Expected: six check marks in summary, zero cell errors, four control rows marked ✓; dashboard opens in browser; `http://127.0.0.1:8765/?paritet=1` reports `U REDU`.

Try in the interface: “S otpadnom toplinom” (With waste heat; activates switch and measure C3); change biomass resource level under “Pretpostavke i sloj potpora” (Assumptions and support layer; reduces decentralised boilers); fix sources above demand (scaling message); save and compare scenarios.

Build demo replica with `python prototip\build_artifact.py --podaci C:\pgh-rad\demo\podaci` (complete page, ready for publication or a static server).

*Translation of demo/README.md.*

# Demo — orașul fictiv „Demograd”

Exemplu pentru testarea completă a instrumentului. **Toate valorile și denumirile sunt fictive**, nu descriu niciun oraș real; nu le utilizați ca sursă sau valori implicite pentru orașul dumneavoastră.

| Fișier | Rol |
|---|---|
| `izradi_demo_master.py` | Creează `MasterSheet_Demo.xlsx` (trei foi de date și o foaie goală de evidență a modificărilor) |
| `definicija_grada.py` | Definiția orașului fictiv — exemplu funcțional al tuturor câmpurilor |
| `podaci/mapdata_lokalno.json` | Hartă schematică — exemplu al formatului fișierului hărții de bază |

Versiunea demo are intenționat o structură diferită de cea a planurilor reale: trei surse SACET (una condiționată prin comutator), stocare fără cazan electric, două surse descentralizate cu o resursă comună, răcire, fotovoltaice pe clădiri și încălzire electrică directă; fără industrie, centrală fotovoltaică sau straturi ale planurilor urbanistice. Servește și verificării nucleului: o modificare a regulilor de calcul trebuie să treacă și testul demo.

## Lansare

Cel mai simplu: dublu clic pe `Postavi.cmd` în rădăcina repository-ului — efectuează toți pașii și oferă acces la tablou.

Manual, din rădăcina repository-ului (PowerShell):

```powershell
$env:PYTHONIOENCODING = "utf-8"
.venv\Scripts\python demo\izradi_demo_master.py C:\pgh-rad\demo
.venv\Scripts\python skripte\izgradi.py --podaci C:\pgh-rad\demo\podaci --master C:\pgh-rad\demo\MasterSheet_Demo.xlsx --definicija demo\definicija_grada.py --rad C:\pgh-rad\demo
.venv\Scripts\python app\app.py --master C:\pgh-rad\demo\poslije\MasterSheet_Demo.xlsx --podaci C:\pgh-rad\demo\podaci
```

Prima comandă creează Master-ul demo (directorul nu trebuie să îl conțină anterior); a doua îl copiază în `prije\` și `poslije\`, construiește motorul în copie, îl verifică și exportă parametrii.

Rezultat așteptat: șase bife în sinteză, construire fără erori în celule, patru rânduri de control cu ✓; tabloul se deschide în browser, iar `http://127.0.0.1:8765/?paritet=1` afișează `U REDU`.

Încercați în interfață: „S otpadnom toplinom” (Cu căldură reziduală; activează comutatorul și măsura C3), modificarea nivelului resursei de biomasă în „Pretpostavke i sloj potpora” (Ipoteze și sprijin; limitează cazanele descentralizate), fixarea surselor peste necesar (mesaj de scalare), salvarea și compararea scenariilor.

Replica demo este generată cu `python prototip\build_artifact.py --podaci C:\pgh-rad\demo\podaci` (pagină completă, gata de publicare sau servire pe orice server static).

*Traducere a demo/README.md.*

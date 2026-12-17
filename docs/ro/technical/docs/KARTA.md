# Harta tabloului de bord — date și procedură

Harta are trei straturi de date, fiecare independent de celelalte. Toate fișierele se află în **directorul de date al orașului**, nu în repository.

| Strat | Fișiere | Cum se generează | În lipsa acestuia |
|---|---|---|---|
| 1. Harta de bază (rețea, zone, trasee, amplasamentele măsurilor) | `mapdata_lokalno.json` | `skripte/karta_osnovna.py` din straturile GIS ale orașului | harta este goală, restul tabloului de bord funcționează |
| 2. Straturile planurilor de amenajare a teritoriului și suprapunerea restricțiilor | `karta/pp_index.json`, `pp_<list>.json`, `pp_ogranicenja.json`, `podloge.json`, imagini de fundal | `skripte/karta_pp/izgradi_kartu.py` din planurile PDF | nu apar butoanele „Slojevi” (Straturi) și „Preklop ograničenja” (Suprapunerea restricțiilor), nici tabelul suprapunerilor |
| 3. Actualizarea de la serverul GIS | `karta_postavke.json` (+ date de autentificare în Windows Credential Manager) | utilizatorul, prin butonul din interfață | harta funcționează cu straturile locale |

Spațiul de coordonate al hărții este exprimat în pixeli: `x = (E − X0) / RES`, `y = (Y1 − N) / RES`, unde `E`, `N` sunt coordonatele în HTRS96/TM (EPSG:3765), `X0` este limita vestică și `Y1` limita nordică a extinderii hărții, iar `RES` este în metri per pixel. Harta are lățimea de 1000 px. Extinderea este definită de `PROSTOR` în modulul hărții orașului (`karta_grada.py`; șablonul se află în `predlozak/`) și este comună tuturor straturilor.

Pentru hartă sunt necesare pachete suplimentare: `.venv\Scripts\python -m pip install --only-binary=:all: -r requirements-karta.txt`.

## 1. Harta de bază — extinderea sistemului centralizat de alimentare cu energie termică

### 1.1 Ce arată harta și cum reacționează la cursoare

Harta nu este o imagine, ci o reprezentare a stării scenariului în anul selectat. Regulile se află în `renderMap` (`app/static/app.js`) și sunt aceleași în aplicație și în replică:

| Element | Regulă |
|---|---|
| **Zone de extindere** | Livrare suplimentară de energie termică = livrarea sistemului centralizat în anul selectat − livrarea de bază. Zonele se racordează **în ordinea în care sunt menționate**: fiecare primește energie termică până la cantitatea sa indicativă `g` (GWh), restul fiind alocat zonei următoare. Gradul de acoperire al zonei este reprezentat prin intensitatea culorii, iar caseta de informații indică procentul și GWh. |
| **Zonă condiționată** | O zonă cu câmpul `uvjet` (identificatorul măsurii) intră în ordinea de racordare numai atunci când măsura respectivă este implementată în anul respectiv sau se investește în aceasta; până atunci este omisă, iar în caseta de informații apare condiția. |
| **Trasee** | Traseul al cărui `id` este identificatorul măsurii se desenează cu linie continuă în culoarea măsurii atunci când aceasta este implementată, altfel cu linie întreruptă. Suma lungimilor traseelor active reprezintă indicatorul „Nove trase” (Trasee noi). |
| **Amplasamente ale măsurilor** | Mărimea și culoarea cercului reflectă energia asociată măsurii implementate în anul selectat; o măsură cu mai multe amplasamente se repartizează prin câmpul `udio`. |
| **Indicatori sub hartă** | zone racordate (ha și GWh), trasee noi (km), investiții în rețea până în anul selectat, alimentare descentralizată. |

Investițiile în rețea **nu sunt calculate de hartă, ci de motor** (cheia `cx_net`, total `k_net`): investiția pentru extinderea rețelei până la livrarea de referință din registrul Master al orașului (`mreza_capex`, repartizată per GWh de creștere a livrării între `d_ref0` și `d_ref1`) și costul unitar peste livrarea de referință (`jed_mreze_iznad`, adesea ipoteză `[P]`) — `docs/DEFINICIJA_GRADA.md`, valori scalare. Harta arată unde se realizează spațial livrarea de energie termică; lungimile traseelor și suprafețele zonelor nu intră în calculul investițiilor.

Zonele, ordinea lor, cantitatea de energie termică și condițiile se stabilesc în definiția orașului:

```python
SUCELJE = {…, 'zone': [{'id': 'Naziv zone kao u sloju', 'g': 12.0, 'uvjet': None},
                       {'id': 'Koridor uz novi izvor', 'g': 8.0, 'uvjet': 'C3'}]}
```

Dacă `SUCELJE['zone']` nu este definit, se preiau zonele din hartă care conțin o cantitate de energie termică (atributul stratului `toplina_gwh`, opțional `uvjet_mjera`), în ordinea lor din strat. Zonele fără o cantitate de energie termică se desenează, dar nu se racordează.

> Cantitatea de energie termică a zonei este o mărime definită în plan, cu o sursă identificată (analiza spațială a Planului: necesarul clădirilor din zonă care se pot racorda în mod realist). Dacă aceasta lipsește, situația este un aspect nerezolvat `[O]` — nu se estimează prin presupuneri nefundamentate. Marcați valorile care nu sunt calculate dintr-un necesar de energie termică raportat spațial drept indicative `[P]`.

### 1.2 Straturi de intrare

GeoPackage, GML, GeoJSON sau shapefile; sistemul de referință al coordonatelor trebuie să fie înregistrat în fișier (celelalte sisteme se convertesc în EPSG:3765). Acestea sunt, în mod obișnuit, rezultatele analizei spațiale a Planului — tabloul de bord le afișează, nu le generează.

| Strat | Geometrie | Atribute | Obligatoriu |
|---|---|---|---|
| rețea termică | linii | opțional, atribut care exclude conducta de retur din lungimea traseului | da (pentru afișarea rețelei) |
| amplasamente ale măsurilor | puncte | `mjera` (unul sau mai mulți identificatori: `C1`, `C2 + S1`), `naziv` | da |
| trasee ale măsurilor | linii | `mjera`, `naziv` (lungimea se calculează din geometrie) | dacă Planul prevede conducte noi |
| zone de extindere | poligoane | `zona` (denumire), opțional `tip`, `povrsina_ha`, `toplina_gwh`, `uvjet_mjera` | pentru afișarea extinderii |
| zone condiționate | poligoane | `zona` | nu |
| restricții (simplificate) | poligoane | `tip` | nu |
| drumuri, râuri | linii | râuri: atributul denumirii | nu (orientare; de exemplu OpenStreetMap, © OpenStreetMap, ODbL) |

Identificatorii din atributul `mjera` trebuie să fie **identificatorii măsurilor din definiția orașului**, iar denumirile zonelor trebuie să corespundă celor din `SUCELJE['zone']`.

### 1.3 Generarea

1. În `karta_grada.py` completați `PROSTOR` (`X0`, `Y1`, `RES`, `W`, `H`), `MJERE_SLOJEVI` (amplasamente, trasee, zone) și `OSNOVNA_KARTA` (rețea, opțional restricții, drumuri, râuri și afișarea amplasamentelor).
2. Executați:

   ```powershell
   .venv\Scripts\python skripte\karta_osnovna.py "<mapa podataka>" --grad "<mapa podataka>\karta_grada.py" --definicija "<mapa podataka>\definicija_grada.py"
   ```

3. Mesajele afișate indică lungimea rețelei, numărul amplasamentelor, traseele cu lungimile lor, zonele cu suprafețele lor și rezultatele verificării față de definiție. Rezolvați avertismentele (identificator care nu corespunde unei măsuri, zonă absentă din hartă) înainte de a continua.

Harta existentă se salvează ca `mapdata_lokalno.prije.json`. Opțiunea `--zadrzi-podlogu` preia drumurile și râurile din harta existentă atunci când nu există straturi corespunzătoare pentru acestea.

`OSNOVNA_KARTA['prikaz_lokacija']` ajustează afișarea fără modificarea stratului GIS — cheia este perechea (identificator din atributul mjera, numărul de ordine al amplasamentului cu acel identificator):

| Câmp | Efect |
|---|---|
| `oznaka` | eticheta pe hartă (în caz contrar, identificatorul măsurii) |
| `mjere` | lista identificatorilor măsurilor de la amplasament, dacă diferă de cei din atribut |
| `dx`, `dy` | decalajul etichetei și al cercului atunci când amplasamentele se suprapun |
| `vrsta: 'pomocna'` | amplasament alternativ sau indicativ (cerc mic cu contur întrerupt) |
| `udio` | cota din măsură aferentă amplasamentului, când măsura are mai multe amplasamente (de exemplu `0.5`) |
| `napomena` | rând suplimentar în caseta de informații |
| `spoj_na_mrezu` | identificatorul măsurii pentru care se desenează legătura orientativă cea mai scurtă a amplasamentului cu rețeaua (traseu marcat drept indicativ) |

### 1.4 Formatul fișierului `mapdata_lokalno.json`

Exemplu cu date fictive: `demo/podaci/mapdata_lokalno.json`. Căile (`d`) sunt trasee SVG în pixeli ai hărții.

| Câmp | Conținut |
|---|---|
| `W`, `H`, `scale_m_per_px` | lățime și înălțime în pixeli, metri per pixel |
| `obuhvat` | `[X0, Y0, X1, Y1]` în EPSG:3765 (necesar pentru actualizarea de la serverul GIS) |
| `net`, `net_km` | rețeaua termică existentă (o singură cale) și lungimea traseului |
| `roads`, `rivers` | fundal de orientare: drumuri (o singură cale), râuri `[{name, d, w}]` |
| `zones`, `zones_s4` | zone de extindere și zone condiționate `[{id, tip, ha, d, g?, uvjet?}]` |
| `routes` | traseele măsurilor `[{id, km, d, indikativno}]`; `id` este identificatorul măsurii |
| `pts` | amplasamentele măsurilor `[{id, naziv, x, y, oznaka?, mjere?, dx?, dy?, vrsta?, udio?, napomena?, spoj_na_mrezu?}]` |
| `constr` | stratul simplificat de restricții `[{id, vrsta, opis, d}]`; `vrsta`: `priroda` / `bastina` / `vojno` |
| `podrijetlo` | data generării și denumirile straturilor de intrare |

## 2. Straturile planurilor de amenajare a teritoriului — fluxul `skripte/karta_pp/`

Reprezentările cartografice ale planurilor de amenajare a teritoriului sunt adesea PDF-uri în care s-a păstrat structura CAD originală: fiecare strat tematic este un grup denumit de vectori. Fluxul le extrage, le georeferențiază și le transformă în straturi cartografice cu **niveluri de restricții**, calculând totodată intersecțiile cu amplasamentele, traseele și zonele măsurilor.

> **Stadiul verificării.** După separarea în acest repository, fluxul a fost executat din nou, de la PDF la hartă, cu o singură comandă (`izgradi_kartu.py`) pentru un oraș real (două planuri, 10 planșe, 163 de straturi): geometria tuturor straturilor, suprafețele pe niveluri de restricții, intersecțiile cu măsurile și fundalurile raster sunt identice cu cele ale implementării originale. Georeferențierea (etapă separată, 2.2) a fost recalculată cu aceleași instrumente și a produs aceeași transformare. Alte orașe au denumiri diferite ale straturilor CAD și moduri diferite de desenare a suprafețelor — verificați, așadar, fiecare rezultat față de legenda și textul planului.

Tot ceea ce este specific orașului se definește prin `karta_grada.py` în directorul de date al orașului; modulul este transmis scripturilor prin opțiunea `--grad`. Directorul de lucru pentru rezultatele intermediare este în afara OneDrive (de exemplu `C:\pgh-rad\<grad>\karta`).

### 2.1 Procedura

| Etapă | Ce faceți | Ce trebuie verificat |
|---|---|---|
| 0. PDF-ul are straturi? | deschideți planșa într-un vizualizator PDF, panoul „Slojevi” (Straturi) | planșa scanată nu are straturi — fluxul nu ajută în acest caz; înregistrați-o în `NEDOSTAJE` |
| 1. Planșele în modulul orașului | în `karta_grada.py` introduceți `PLANOVI`, `LISTOVI` (identificator, denumire, fișier PDF, cadrul hărții pe pagină), `PDF_MAPA`, `PDF_PODLOGA` | cadrul fără legendă și ștampile |
| 2. Prima execuție | `python skripte\karta_pp\izgradi_kartu.py <radna> <mapa podataka> --grad <karta_grada.py>` — extrage straturile tuturor planșelor și se oprește la georeferențiere | numărul desenelor și imaginilor per planșă în `<radna>\zapisnik\slojevi_<LIST>.txt` |
| 3. Georeferențiere | `georef_mreze.py` (sau `georef_zgrade.py`) pentru fiecare plan — vezi 2.2 | abaterea mediană; două rețele independente dau aceeași transformare |
| 4. A doua execuție | aceeași comandă ca în etapa 2 — componente, suprafețe, hartă, fundaluri | lista „slojevi PDF-a kojih nema u katalogu” (straturi PDF absente din catalog) |
| 5. Catalog | în `karta_grada.py` completați `NAZIVI` (denumire din legendă, grup), `RAZINE` (nivel și justificare), `PRESKOCI`; repetați comanda (durează cât generarea hărții) | suprafețele zonelor în raport cu textul planului; intersecțiile cu măsurile în `<radna>\zapisnik\karta.txt` |
| 6. Examinare în tabloul de bord | butoanele „Slojevi” (Straturi) și „Preklop ograničenja” (Suprapunerea restricțiilor) | fundalul coincide cu rețeaua; straturile ocupă aceleași poziții ca în planșa planului |

`izgradi_kartu.py` omite rezultatele intermediare care există și sunt mai recente decât datele lor de intrare. Opțiuni: `--pdf <mapa>` (dacă `PDF_MAPA` nu este în modul), `--listovi A,B` (numai anumite planșe), `--od sastavnice` (reia de la etapa respectivă, de exemplu după modificarea cadrului planșei, `PRESKOCI` sau `VRSTE_SLOJEVA`), `--procesa N`. În exemplul cu 10 planșe (trei procese simultan): extragerea straturilor aproximativ 4 minute, componente 1–2 minute, suprafețe 5–6 minute, hartă 2–3 minute, fundaluri o jumătate de minut — în total aproximativ 14 minute de la PDF la hartă; după modificarea catalogului se repetă doar generarea hărții.

Transferați directorul de lucru **în întregime**: împreună cu `<LIST>.pkl` se transferă imaginile hașurilor, suprafețelor și fundalurilor aceleiași planșe (`<LIST>_Xop*.jpg`, `*.npy`). Dacă lipsesc, scripturile se opresc cu un mesaj care indică planșa ce trebuie extrasă din nou (`--od slojevi --listovi <LIST>`) — fără acestea, straturile ar rămâne fără suprafețe umplute.

Scripturile individuale (`pdf_slojevi.py`, `slojevi_geo.py`, `povrsine.py`, `gradi_kartu.py`, `podloge.py`) pot fi executate și separat; modul de utilizare se află în antetul fiecăruia.

### 2.2 Georeferențierea

Rețeaua desenată pe planșă (conductă termică, conductă de gaze, linie electrică de transport, limita extinderii hărții) este comparată cu aceeași rețea de coordonate cunoscute; se caută o transformare de similitudine, iar precizia se exprimă prin abaterea mediană.

```powershell
.venv\Scripts\python skripte\karta_pp\georef_mreze.py <radna>\<LIST>.pkl <nazivnik mjerila> <radna>\georef_<plan>.json `
    --par "<CAD sloj mreže na listu>" <mreža poznatih koordinata.gpkg> --par "<drugi sloj>" <druga mreža.gpkg> --slicnost
```

- Utilizați cel puțin două rețele independente; rezultatul afișat indică abaterile pentru fiecare rețea și diferența dintre transformări.
- `--slicnost` (scară, rotație, translație) este recomandată pentru transformarea finală; o transformare afină poate deforma planul la marginile planșei. Planșă orientată lateral: `--rot 90`.
- Planșele aceluiași plan folosesc aceeași transformare; un mic decalaj al unei planșe se introduce în `LISTOVI[…]['pomak']`.
- Un plan al unei zone mai extinse care nu are propria rețea de coordonate cunoscute se poate baza pe un plan deja georeferențiat: `sloj_u_referencu.py` transformă un strat de pe planșa georeferențiată (de exemplu limita extinderii hărții) în puncte de referință.
- Atunci când planșa nu are rețele desenate, dar are un fundal raster cu clădiri: `georef_zgrade.py` (de regulă, mai puțin precis).

Ordinul de mărime rezultat din verificare: plan 1:10 000, abatere mediană de 2–3 m; plan 1:25 000, 6–8 m. Valori mai mari indică o rețea greșită, o scară greșită sau o planșă care nu a fost desenată la scară.

### 2.3 Niveluri de restricții

| Nivel | Semnificație |
|---|---|
| `zabrana` | intervenția nu este permisă, de regulă, fără modificarea planului sau fără o decizie specială |
| `uvjet` | intervenția este posibilă sub rezerva unor condiții speciale sau a unei proceduri (evaluare, aviz, condiții de conservare a patrimoniului sau privind gospodărirea apelor) |
| `preporuka` | circumstanță care trebuie luată în considerare în proiectare |
| `prilika` | condiție prealabilă de planificare: coridor, amplasament sau spațiu deja prevăzut în plan pentru măsură |

Nivelurile sunt **propuneri `[P]`** până la confirmarea lor prin analiza juridică și nu înlocuiesc condițiile speciale impuse de organismele de drept public. Stratul care lipsește (planșă indisponibilă, lipsa straturilor) se menționează în `NEDOSTAJE` — nu se desenează aproximativ.

Pentru straturile de nivel `prilika` (coridoare deja prevăzute în plan), harta calculează suplimentar **concordanța**: proporția traseului măsurii care se află la o distanță de maximum 30 m față de coridorul planificat. Stratul cu propria verificare se menționează în `DOSLJEDNOST_BEZ`, iar cazurile speciale (un strat CAD conține două categorii) se rezolvă prin funcțiile `dodatni_slojevi` și `dodatna_dosljednost` din modulul orașului.

Rezultatul pentru GIS (`PP_slojevi.gpkg`, `PP_ogranicenja.gpkg`, `PP_preklop_mjere.csv`) servește analizei spațiale a Planului.

## 3. Conectarea la serverul GIS — `karta_postavke.json`

Opțional. Clientul (`app/pipgis.py`) este scris pentru platforma pipGIS: autentificare prin formular, listă de straturi din configurația hărții, preluare prin WFS în EPSG:3765. Pentru o altă platformă trebuie adaptate `_login` și `_discover`.

1. Copiați `predlozak/karta_postavke.json` în directorul de date al orașului (această operațiune este efectuată și de `skripte/novi_grad.py`) și completați adresa serverului, denumirea datelor de autentificare, extinderea hărții și cheile sau modelele denumirilor straturilor.
2. **Utilizatorul** execută o singură dată `skripte\Pohrani_GIS_prijavu.cmd` — caseta de dialog Windows salvează datele de autentificare în Windows Credential Manager. Parola nu se introduce în niciun fișier, în nicio comandă și în nicio conversație.
3. În interfață apare butonul „Spoji GIS” (Conectare GIS). Autentificarea este inițiată exclusiv de utilizator prin clic; rezultatul se salvează în memoria cache (`~/.pgh_dashboard/predmemorija/<grad>`), astfel încât harta să funcționeze și offline.

Actualizarea înlocuiește rețeaua, pozițiile amplasamentelor, traseele și zonele cu date de la server; etichetele și afișarea amplasamentelor rămân cele din `mapdata_lokalno.json`. Asamblarea hărții din straturi (`slozi_kartu`) utilizează același cod ca `karta_osnovna.py` și a fost verificată pe straturi reale; **autentificarea la server nu a fost testată din nou după restructurarea clientului**.

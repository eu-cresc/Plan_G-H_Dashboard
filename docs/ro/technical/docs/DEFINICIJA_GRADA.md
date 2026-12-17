# Definiția orașului — referința câmpurilor

Definiția orașului este modulul Python `definicija_grada.py` din **directorul de date al orașului** (în afara
depozitului de cod). Pe baza sa, `skripte/build_engine.py` construiește motorul de calcul în registrul Master; ulterior,
aplicația și celelalte scripturi citesc toate datele din registrul Master. Modelul este `predlozak/definicija_grada.py`,
iar exemplul funcțional cu date fictive este `demo/definicija_grada.py`.

Calea este transmisă scripturilor prin opțiunea `--definicija <datoteka>`, variabila `PGH_DEFINICIJA` sau este preluată
din `<PGH_PODACI>/definicija_grada.py`.

## 1. Cum se introduc valorile

| Formă | Semnificație |
|---|---|
| `'=NazivLista!C12'` | formulă cu referință la o celulă a registrului Master — **regula pentru fiecare valoare numerică** |
| `"='Naziv s razmakom'!C12"` | denumirea unei foi care conține spații se încadrează între ghilimele simple |
| `12.5` | valoare numerică introdusă direct — numai ca ipoteză a tabloului de bord, cu aprobarea coordonatorului planului |
| `(vrijednost, 'izvor', 'M')` | triplet: valoare sau formulă, descrierea sursei, calitate `M` (din registrul Master / măsurat), `P` (ipoteză sau estimare), `O` (aspect nerezolvat) |
| `{S:kljuc}` în formulă | celula scalarului cu cheia respectivă (de ex. `{S:prekidac_godina}`, `{S:hl_snaga}`, cheie din `DODATNI_SKALARI`) |
| `{PREKIDAC}` în formulă | condiția „comutatorul este activat” — de ex. `=IF({PREKIDAC},ListA!C7,ListB!H11)` |
| `{polje}` în formula unei măsuri | celula din același rând al măsurii — de ex. `'capex_var': '=Plan!E25-{capex_fiksni}'`, `'strop_faze1': '={maks}/2'` |

Motorul colorează în portocaliu valorile numerice introduse direct în definiție dacă au calitatea `P` (scalari) sau
dacă respectivul câmp este enumerat în `'pretpostavke': [...]` pentru măsură. Scripturile resping modelul dacă acesta
conține marcaje `POPUNI` necompletate.

## 2. Câmpuri generale

| Câmp | Obligatoriu | Conținut |
|---|---|---|
| `GRAD` | da | `naziv`, `puni_naziv` (pentru antet), `oznaka` (litere mici, fără spații; pentru numele fișierelor) |
| `MASTER` | nu | `list_evidencije` (foaia în care `--log` adaugă înregistrări), `tko` (executantul operațiunii, înregistrat în evidență), `preimenovani_stupci` (nume nou → nume vechi al coloanei `DB_Scenariji` la înlocuirea unui motor mai vechi) |
| `ULAZI` | da | date de intrare implicite = **scenariul țintă al Planului**: `naziv`, `r`, `isporuka`, `plin_do` (obligatorii), `dinamika`, `el_obracun`, `resurs`, `prekidac`; fiecare sub forma `(vrijednost, 'napomena')` |
| `PREKIDAC` | nu | un comutator condițional: `naziv`, `godina`, `opis_da`, `opis_ne`; dacă lipsește, `None` |
| `RESURS` | nu | o resursă comună: `naziv`, `jedinica`, `cts` și `dec` (identificatorii măsurilor care o utilizează în comun), `donja`, `srednja`, `gornja` |
| `PROFIL_OBNOVE` | da | `naziv`, `kratko` (abreviere în interfață), `koraci`: `[(godina do uključivo, %/god), …, (None, zadnja)]` (etape: an-limită inclusiv, %/an; ultima etapă) |
| `PRAGOVI_UCINKOVITOG_CTS` | nu | `[(godina do isključivo, prag %), …, (None, zadnji)]` (an-limită exclusiv, prag %; ultima etapă); implicit `[(2040, 50), (2050, 75), (None, 100)]` |
| `SKALARI` | da | parametri generali (secțiunea 3) |
| `DODATNI_SKALARI` | nu | `(ključ, naziv, vrijednost/formula, jedinica, izvor, kvaliteta)` (cheie, denumire, valoare/formulă, unitate, sursă, calitate) — pentru referințe `{S:ključ}` |
| `NOSITELJI` | da | clase de titulari ai investițiilor (secțiunea 5) |
| `MJERE` | da | lista de măsuri (secțiunea 4) |
| `KONTROLNE_GODINE` | da | traiectoriile pe ani de referință (secțiunea 6) |
| `KONTROLA`, `KONTROLA_OPIS` | recomandat | comparația motorului cu registrul Master pentru scenariul țintă (secțiunea 7) |
| `PRESETI` | nu | scenarii rapide (secțiunea 8) |
| `SUCELJE` | recomandat | texte și afișare (secțiunea 9) |
| `RIZIK` | nu | risc de explorare, în afara totalului: `mjera`, `naziv`, `tekst` cu `{trosak_min}` …, `trosak_min`, `trosak_max`, `gubitak_min`, `gubitak_max` |

## 3. Scalari

Toți sunt obligatorii cu excepția `pv_prinos` (obligatoriu în cazul măsurilor fotovoltaice).

| Cheie | Semnificație | Unitate |
|---|---|---|
| `q0` | necesar de bază pentru încălzire | GWh |
| `usteda100` | economie obținută prin renovarea a 100% din fondul de clădiri | GWh |
| `d0` | livrarea de bază de energie termică din sistemul centralizat | GWh |
| `gubici` | pierderile rețelei termice | proporție |
| `disk` | rata de actualizare | proporție |
| `capex_obnove`, `udio_obnove_ref` | CAPEX pentru renovare la ponderea de referință a fondului de clădiri și ponderea respectivă | mil. EUR, % |
| `udio_javnih` | ponderea clădirilor publice în CAPEX pentru renovare | proporție |
| `trosak_plina` | costul gazului pe MWh de căldură | €/MWh |
| `snaga_rezerve`, `trosak_rezerve_kw` | cazane de rezervă și costul capacității menținute în rezervă | MW, €/kW·god (an) |
| `mreza_capex` | CAPEX al extinderii rețelei de la `d_ref0` la `d_ref1` | mil. EUR |
| `d_ref0`, `d_ref1` | livrarea de referință în primul an de referință și în 2050 | GWh |
| `jed_mreze_iznad` | costul unitar al rețelei peste livrarea de referință (adesea o ipoteză `[P]`) | mil. EUR/GWh |
| `vrh_po_gwh` | sarcina de vârf per GWh de producție | MW/GWh |
| `pv_prinos` | producția specifică a instalațiilor fotovoltaice | GWh/MWp |

Motorul calculează automat CAPEX pentru renovare pe punct procentual, costul anual al rezervei, costul unitar al
rețelei până la livrarea de referință, rata medie a profilului de renovare, limita selectată a resursei și starea
comutatorului.

## 4. Măsuri

Câmpuri comune: `oznaka` (unic, de ex. `C1`, `M2.1`), `naziv`, `kratko` (numele în interfață), `uloga`,
`nacin` și `udio` (valori implicite în scenariul țintă), `jedinica` (textul asociat potențialului), `opis`
(descriere scurtă în interfață), `upozorenje` (mesaj afișat când măsura este activă), `boja` (variabilă CSS,
de ex. `'--s2'`; altfel se atribuie automat), `napomena_ulaza`, `napomena_motora` (note în registrul Master),
`pretpostavke` (lista câmpurilor care sunt ipoteze `[P]`).

Câmpurile tabelului de măsuri (coloanele E–S din foaia `DB_Motor`): `lcoh` (E), `maks` (F), `jedinica` (G),
`od_godine` (H), `strop_faze1` (I), `faza2_od` (J), `capex_fiksni` (K), `capex_var` (L), `capex_kw` (M), `opex_kw` (N),
`srmc` (O), `vijek` (P), `sati` (Q), `zimski_faktor` (R), `spf` (S). Coloana V este CRF (derivat din `vijek` și rata
de actualizare sau câmpul `crf`).

| Rol | Număr | Câmpuri obligatorii | Particularități |
|---|---|---|---|
| `cts` — sursă a sistemului centralizat de alimentare cu energie termică (SACET) | 1 sau mai multe | `lcoh`, `maks`, `od_godine`, `sati`, `vijek` (sau `crf`) | `nositelj`: `operator` / `drugi` / `komunalno`; `capex_fiksni` + `capex_var` (la potențialul maxim); `strop_faze1` și `faza2_od` pentru două faze; `zimski_faktor` (implicit 1); `dizalica_topline` + `spf`; `spf_moze_biti_nula`; `pomocna_el` (proporție din căldură); `uvjet_prekidac` |
| `dec` — sursă descentralizată | 0 sau mai multe | `lcoh`, `maks`, `capex_kw`, `sati` | `dizalica_topline` + `spf`; se introduce liniar până în 2050. |
| `spremnik` | cel mult 1 | `maks`, `od_godine`, `capex_var`, `vijek`, `snaga_pri_punom` | `strop_faze1`, `faza2_od` pentru două faze; nu reprezintă putere garantată |
| `el_kotao` | cel mult 1 | `maks` (MW), `od_godine`, `capex_fiksni`, `vijek`, `sati`, `spf`, `prihod`, `prihod_od` | căldura nu este SRE; necesită activarea stocării termice (dacă există); `udio` = căldură planificată |
| `hladjenje` | cel mult 1 | `maks`, `capex_kw`, `spf` (SEER), `snaga_pri_punom` | în afara bilanțului de încălzire |
| `pv_zgrade` | cel mult 1 | `maks` (MWp), `od_godine`, `capex_kw` | se introduce liniar până în 2050. |
| `pv_elektrana` | cel mult 1 | `maks` (MWp), `od_godine`, `capex_fiksni` | `nositelj` ca la `cts` |
| `el_grijanje` | cel mult 1 | `maks` (rămas în 2050) | se calculează numai conform contabilizării „cu emisii scăzute de carbon” (`niskougljično`); necesită seria `el_grijanje` pentru anii de referință |
| `industrija` | cel mult 1 | `maks`, `od_godine`, `capex_var`, `sati`, `omjer_el` | în afara bilanțului SACET și al clădirilor; necesită clasa de titular `industrija` |

Moduri: `auto` (intră în ordinea LCOH până la ponderea stabilită), `fiks` (nivel stabilit, numai `cts` și `dec`),
`isklj`.

**Dacă Planul conține o măsură care nu se încadrează în niciun rol**, nu o modificați forțat: înregistrați-o ca
aspect nerezolvat și conveniți asupra extinderii nucleului (un rol nou se adaugă în toate cele trei implementări
ale regulilor — consultați `docs/KAKO_RADI.md`, secțiunea 4).

## 5. Titularii investițiilor

Clasele sunt prestabilite; orașul le denumește. Obligatorii: `grad`, `operator`, `privatno_zgrade`, `privatno_oie`.

| Clasă | Responsabilități |
|---|---|
| `grad` | renovarea clădirilor publice |
| `operator` | sursele sistemului centralizat (implicit), stocarea termică, cazanul electric, centrala fotovoltaică și rețeaua |
| `drugi` | sursele sistemului centralizat ale altui titular (`'nositelj': 'drugi'`) |
| `komunalno` | sursele societății de utilități municipale (`'nositelj': 'komunalno'`) |
| `privatno_zgrade` | renovarea clădirilor private |
| `privatno_oie` | sursele descentralizate, răcirea și instalațiile fotovoltaice pe clădiri |
| `industrija` | măsura cu rolul `industrija` |

Câmpuri: `kljuc`, `naziv`, `kratko`, `potpora` (intensitate 0–1; `None` = nu face parte din stratul de sprijin
financiar), `napomena`.

## 6. Anii de referință

```python
KONTROLNE_GODINE = {
    'bazna_godina': 2024,                 # ≤ 2026
    'stupci': list('CDEFGH'),             # stupci Mastera s kontrolnim godinama scenarija
    'godine': '=Scenarij!{s}5',           # '{s}' se zamjenjuje slovom stupca
    'hladjenje': {'naziv': '…', 'bazna': '=…', 'niz': '=Scenarij!{s}6'},
    'isporuka': {'naziv': '…', 'bazna': '=…', 'niz': '=Scenarij!{s}7'},       # referentna putanja isporuke
    'el_grijanje': {'naziv': '…', 'bazna': '=…', 'niz': '=Scenarij!{s}8'},    # samo uz ulogu el_grijanje
}
```

Exemplul de mai sus este neschimbat: `stupci` definește coloanele registrului Master cu anii de referință ai scenariilor;
`{s}` din formule este înlocuit cu litera coloanei; `isporuka` este traiectoria de referință a livrării de energie
termică; `el_grijanje` este inclus numai dacă există rolul `el_grijanje`.

Între anii de referință, motorul interpolează liniar. Traiectoria de referință a livrării definește **forma** extinderii
rețelei; valoarea acesteia în primul an de referință trebuie să fie egală cu livrarea de bază (`d0`).

## 7. Verificarea concordanței

Fiecare rând: `naziv`, `motor` (expresie cu `{ključ:godina}`, de ex. `'{c_op:2050}+{c_dn:2050}'`),
`master` (formulă cu referință la valoarea scenariului țintă din registrul Master), `tolerancija`, `izvor`. Tipul
special `'vrsta': 'udio_obnove'` compară ponderea fondului de clădiri renovat în toți anii de referință
(`godine`, `vrijednosti` cu `{s}`).

Alegeți indicatorii prezentați de registrul Master pentru scenariul țintă: necesarul și livrarea de energie termică
în 2050, investițiile, producția principalelor surse. Abaterea care rezultă din metodă (bilanț anual comparativ cu un
model orar sau zilnic) rămâne vizibilă și este explicată în jurnalul orașului — toleranța nu se mărește doar pentru
ca verificarea să „treacă”.

## 8. Scenarii rapide

```python
PRESETI = [
    {'kljuc': 'CILJ', 'naziv': 'Ciljni scenarij', 'zadani': True},                       # = ULAZI i zadani načini mjera
    {'kljuc': 'REF', 'naziv': 'Bez mjera', 'r': 0, 'd': '=List!C7', 'plin': 2050,
     'ostale': ('isklj', 100), 'mjere': {'E1': ('auto', 100)}},
    {'kljuc': 'X', 'naziv': 'Varijanta', 'mjere': {'D2': ('fiks', 100)}},                # mijenja samo navedeno
]
```

Exemplul de mai sus este neschimbat: `CILJ` folosește `ULAZI` și modurile implicite ale măsurilor; `X` modifică
numai elementele specificate.

Câmpuri scalare: `r`, `prof`, `d`, `res`, `plin`, `el`, `prek`; omiterea unui câmp nu modifică valoarea curentă.
Măsurile pe care scenariul nu le enumeră preiau `ostale` sau, dacă acesta lipsește, valorile implicite din `MJERE`.
Valorile pot fi formule cu referințe la registrul Master — Excel le calculează.

## 9. Interfața

| Câmp | Conținut |
|---|---|
| `isporuka_max` | limita superioară a cursorului de reglare a livrării de energie termică (GWh) — decizia coordonatorului planului; dacă este omisă sau mai mică, se utilizează 1,5 × livrarea de bază |
| `naslov` | titlul paginii |
| `oznake_r`, `oznake_isporuke` | marcajele cursoarelor: `[(vrijednost, 'tekst')]` (valoare, text) |
| `plin_godine` | anii propuși pentru utilizarea gazului fosil la acoperirea vârfurilor de consum: `[(godina, 'tekst')]` (an, text) |
| `plin_naziv`, `rezerva_naziv` | denumirile din graficul ordinii de dispecerizare și din caseta indicatorului de putere |
| `graf_cts`, `graf_dec` | ordinea seriilor în grafice (lista identificatorilor) |
| `zone` | zonele de extindere pe hartă, **în ordinea în care sunt racordate** pe măsură ce crește livrarea: `[{'id': naziv zone kao u karti, 'g': indikativna toplina GWh, 'uvjet': oznaka mjere ili None}]` (numele zonei la fel ca pe hartă, căldură indicativă GWh, identificator măsură sau None). O zonă cu `uvjet` este luată în considerare numai când măsura respectivă este activată. Dacă acest câmp nu este definit, se utilizează zonele de pe hartă cărora li s-a atribuit energie termică (atributul stratului `toplina_gwh`). Reguli de afișare: `docs/KARTA.md`, 1.1 |
| `plocice` | casete suplimentare de indicatori: `[{'naziv', 'zbroj': [ključevi bloka], 'jedinica', 'opis': 'tekst s {ključ}'}]` (denumire, suma cheilor blocului, unitate, descriere cu cheie) |
| `potpore_napomena`, `kontrola_naslov`, `karta_opis`, `izvori` | texte |

Dispunerea, culorile și graficele interfeței sunt comune tuturor orașelor și nu se modifică prin definiție.

# Cum funcționează tabloul de bord — descriere tehnică

Descrierea este valabilă pentru orice oraș. Depozitul de cod nu conține datele niciunui oraș: lista măsurilor,
referințele la registrul Master, datele de intrare implicite și textele interfeței provin din **definiția orașului**
(`definicija_grada.py` din directorul de date al orașului; câmpurile sunt descrise în `docs/DEFINICIJA_GRADA.md`).

## 1. Principii

1. **Toate calculele se realizează în registrul Master al orașului.** Motorul este constituit din patru foi noi
   (`DB_Ulazi`, `DB_Motor`, `DB_Izlazi`, `DB_Scenariji`) și intervalele denumite `DB_*`. Foile motorului doar citesc
   foile existente; nicio celulă existentă nu este modificată.
2. **Tabloul de bord afișează toate măsurile identificate de Plan și numai aceste măsuri.**
3. **Un singur registru Master canonic.** Motorul este construit într-o copie din afara OneDrive, verificat și integrat
   în registrul Master canonic cu aprobare explicită și înscriere în registrul de modificări.
4. **Abaterile față de Plan nu sunt ascunse.** Comparația motorului cu scenariul țintă al Planului este vizibilă permanent.

## 2. Straturi

| Strat | Soluție | Motiv |
|---|---|---|
| Definiția orașului | modul Python din directorul de date al orașului; `skripte/pgh_definicija.py` îl citește și îl verifică | un singur loc pentru toate datele specifice orașului; codul rămâne același pentru toate orașele |
| Motor | formule în Excel; `skripte/build_engine.py` le construiește prin COM, pornind de la definiție | valorile numerice le calculează registrul Master, nu o copie a logicii |
| Descrierea structurii (meta) | JSON pe care procesul de construire îl înscrie în Master (intervalul denumit `DB_meta`) | aplicația și scripturile nu conțin lista măsurilor sau organizarea foilor |
| Aplicație | `app/app.py`: server din biblioteca standard Python, numai `127.0.0.1`; `app/excel_motor.py`: o instanță Excel ascunsă pentru o copie instantanee locală a Masterului, un singur fir de execuție; `app/db_listovi.py`: citirea și scrierea foilor `DB_*` | funcționează pe un laptop cu proiector, inclusiv fără internet |
| Interfață | `app/static/index.html`, `app.js`, `karta_pp.js`; grafice Chart.js din `static/vendor/` | cursoare → calcul → grafice, investiții și hartă; toate denumirile sunt preluate din meta |
| Soluție de rezervă | replică JS a motorului (`run` în `app.js`), activată automat dacă Excel nu este disponibil, cu marcare clară | ședința nu trebuie întreruptă |
| Replică | pagină autonomă (`prototip/build_artifact.py`) cu parametrii încorporați, fără Excel | distribuire rapidă printr-un link |
| Datele orașului | directorul de date al orașului (`--podaci` / `PGH_PODACI`), secțiunea 7 | datele sunt separate de cod |

## 3. Motorul de calcul

**Date de intrare (`DB_Ulazi`, câmpurile galbene):** denumirea scenariului (C5), rata medie de renovare energetică
(C6) și dinamica sa (uniformă sau conform unui profil scalat la medie), livrarea energiei termice prin sistemul
centralizat în 2050 (C7), nivelul resursei comune (C8), anul până la care este admis gazul fosil folosit la acoperirea
vârfurilor de consum (C9), contabilizarea încălzirii electrice directe (C10), comutatorul condițional (C11); pentru
fiecare măsură, modul (`auto` / `fiks` / `isklj`) și ponderea potențialului (de la rândul 13); intensitățile sprijinului
financiar pe titulari ai investiției. Din coloana N începe tabelul scenariilor rapide (`DB_preseti`) — valorile pot
fi formule cu referințe la registrul Master.

**Reguli (`DB_Motor`), în ordinea calculului:**

- Bilanț anual 2026–2050. Ponderea fondului de clădiri renovat este suma ratelor anuale (cel mult 100%); necesarul
  pentru încălzire = necesarul de bază − economia la 100% × ponderea.
- Livrarea prin SACET crește **urmând forma traiectoriei de referință** din registrul Master, către valoarea stabilită
  cu ajutorul cursorului: progres = (traiectoria de referință − valoarea sa din primul an de referință) /
  (ultima valoare − prima valoare), limitat la 0–1; livrare = valoarea de bază + progres × (valoarea țintă − valoarea
  de bază). Producție = livrare / (1 − pierderi).
- Cazanul electric (dacă există) funcționează primul, cu cantitatea de căldură planificată, stabilită cu ajutorul
  cursorului; căldura produsă de acesta **nu este SRE**. Necesită activarea stocării termice.
- Sursele sistemului centralizat sunt selectate **în ordinea LCOH** (cea mai ieftină prima), fiecare până la
  cantitatea admisă (pondere × potențial, ținând seama de anul punerii în funcțiune și de faze). Măsurile fixate
  au prioritate; atunci când depășesc necesarul, se reduc proporțional. Necesarul rămas este acoperit de gaz până
  în anul admis; după aceea se prezintă ca necesar neacoperit.
- Sursele descentralizate se introduc liniar până în 2050 și sunt selectate după aceeași regulă pentru necesarul rămas
  (necesar − livrare − încălzirea electrică luată în calcul). O resursă comună este utilizată de o sursă centralizată
  și de una descentralizată: sursei descentralizate îi rămâne limita diminuată cu producția sursei centralizate.
- Răcirea și industria se calculează în afara bilanțului de încălzire.
- Ponderea SRE și a căldurii reziduale în SACET este comparată cu pragurile fiecărui an (în mod simplificat, conform
  art. 26 din Directiva (UE) 2023/1791; pragurile sunt stabilite în definiție).
- Investiția într-o sursă a sistemului centralizat se înregistrează în primul an de producție (componenta fixă +
  componenta proporțională cu capacitatea construită); faza a doua, în anul în care producția depășește pentru prima
  dată plafonul primei faze. Investițiile descentralizate urmează creșterea capacității instalate. Rețea: cost unitar
  până la livrarea de referință și (ipoteză) peste aceasta.
- Putere garantată = putere în funcțiune × factor de iarnă; este comparată cu sarcina de vârf. Stocarea termică nu
  reprezintă putere garantată.
- LCOH la nivelul sistemului centralizat: anuitatea investițiilor + costuri fixe de exploatare + stocare termică +
  rezervă menținută − venituri din flexibilitate + cost marginal × producție + gaz, împărțit la producție. LCOH al
  unei măsuri individuale servește numai la stabilirea ordinii.
- Investiții pe ani și cumulate pe clase de titulari, cu stratul de sprijin financiar. Riscul de explorare (dacă este
  definit) se prezintă distinct, în afara totalului.
- Bilanț electric (informativ): energia pompelor de căldură și a instalațiilor auxiliare, energia fotovoltaică, răcirea.
- Fiecare parametru este o formulă cu referință la o foaie a registrului Master. Ipotezele tabloului de bord care nu
  există în Master sunt marcate cu `[P]` și cu o celulă portocalie; sunt introduse doar prin decizia coordonatorului Planului.

**Blocul anual** conține câte un rând pentru fiecare mărime; coloana AD conține **cheia** rândului. Cheile sunt identice
în Excel, în referința Python și în replica JS (`k` = identificatorul măsurii fără puncte și spații, de ex. `M2.1` → `M21`):

| Chei | Semnificație |
|---|---|
| `prof`, `rate`, `share`, `sav`, `Q`, `cool` | profilul și rata de renovare, ponderea din fondul de clădiri, economia, necesarul pentru încălzire și răcire |
| `frac`, `D`, `prevD`, `P`, `Pn` | progresul extinderii, livrarea, producția (și fără cazan electric) |
| `cap_<k>`, `a_<k>`, `fixC`, `kfixC`, `remC` | cantitatea admisă și cea produsă pe sursă; măsuri fixate (centralizat) |
| `a_ek`, `n_ek`, `el_ek`, `cx_ek`, `k_ek`, `mw_ek` | cazan electric |
| `gas`, `unC`, `resC`, `shareC`, `thr`, `stat` | gaz, necesar neacoperit, SRE, pondere, prag și statutul sistemului eficient |
| `decD`, `ramp`, `elT`, `elC`, `decR`, `capraw_<k>`, `resCut`, `fixD`, `kfixD`, `remD`, `unD`, `resD` | descentralizat |
| `cov`, `covP`, `gap` | cantitatea acoperită de SRE, gradul de acoperire, diferența neacoperită |
| `hl`, `mw_hl`, `hl_p`, `el_hl`, `cx_hl` · `h_ind`, `el_ind`, `mw_ind`, `cx_ind` | răcire · industrie |
| `cx_<k>`, `k_<k>`, `mw_<k>`, `mwr_<k>` | investiție, investiție cumulată, putere în funcțiune (centralizat), putere instalată (descentralizat) |
| `cx_sp`, `k_sp`, `mw_sp` · `cx_pve`, `cx_pvz` · `cx_net`, `k_net` | stocare termică · fotovoltaice · rețea |
| `peak`, `firm`, `defMW`, `resMW` · `fixM`, `varM`, `lcoh` | putere · LCOH la nivelul sistemului |
| `cx_ren`, `cx_renP`, `cx_renV`, `c_ren` | renovare (total, public, privat, cumulat) |
| `cx_op`, `cx_dn`, `cx_kom`, `cx_dec` | investițiile operatorului, ale altui titular, ale societății municipale de utilități, descentralizate |
| `o_<n>`, `c_<n>`, `o_tot`, `c_tot`, `s_tot` | investițiile pe titular, anuale și cumulate (`n`: `grad`, `op`, `dn`, `kom`, `pz`, `po`, `ind`), sprijin financiar |
| `elHP`, `pvMW`, `pvG`, `pvS` | bilanț electric |

Rândurile pentru rolurile pe care orașul nu le are nu există (de ex. fără cazan electric nu există `a_ek`).

**Date de ieșire (`DB_Izlazi`):** seria anuală, tabelul măsurilor (cantitate construită, primul an, putere, investiție,
LCOH, titular), indicatori și marcaje, precum și **verificarea concordanței față de scenariul țintă al Planului**
(motor / Master / diferență / toleranță / stare / sursă în Master) — valabilă pentru datele de intrare implicite.

**Scenarii (`DB_Scenariji`):** câte un rând pentru fiecare scenariu salvat — date de intrare și rezultate-cheie în 2050.

**Intervale denumite:** `DB_ulaz_skalari`, `DB_ulaz_dinamika`, `DB_ulaz_mjere`, `DB_ulaz_potpore`, `DB_preseti`,
`DB_motor_parametri` (denumire, valoare, unitate, sursă, calitate, cheie), `DB_motor_mjere`, `DB_motor_kontrolne`,
`DB_motor_blok`, `DB_motor_kljucevi`, `DB_izlaz_godisnje`, `DB_izlaz_mjere`, `DB_izlaz_pokazatelji`,
`DB_izlaz_kontrola`, `DB_scenariji`, `DB_meta`.

## 4. Trei implementări ale acelorași reguli

| Unde | Rol |
|---|---|
| `skripte/build_engine.py` (`Plan._godisnji_blok`) | formule în Excel — **sursa autoritativă a calculelor** |
| `skripte/test_engine.py` (`reference`) | calcul Python independent; trebuie să coincidă cu Excel |
| `app/static/app.js` (`run`) | replică JS pentru funcționarea fără Excel și replica publicată; trebuie să coincidă cu Excel |

Orice modificare a regulilor se realizează în toate cele trei. Toate cele trei preiau structura din meta, astfel
încât modificarea listei de măsuri din definiție nu necesită modificarea codului.

## 5. Aplicația

- **Flux:** deplasarea unui cursor transmite datele de intrare serverului; acestea sunt înscrise în `DB_Ulazi` din
  copia instantanee (numai în memorie), Excel recalculează, întregul bloc anual este citit prin intervalele denumite,
  iar interfața îl reprezintă grafic. Există cel mult o cerere în curs de procesare, astfel încât la glisare se aplică
  ultima stare. Timpul de răspuns este de câteva zeci de milisecunde.
- **Copia instantanee a registrului Master:** la pornire, Masterul se copiază în `~/.pgh_dashboard/snimka` (în afara
  OneDrive; se poate modifica prin variabila `PGH_SNIMKA`), iar Excel deschide copia doar pentru citire. Atunci când
  Masterul de pe disc se modifică, copia instantanee se actualizează. Masterul canonic rămâne disponibil. Starea
  implicită (scenariul țintă) se citește din copie înainte de prima scriere.
- **Înscriere:** „Upiši u Master” (Înscrie în Master) adaugă un rând în `DB_Scenariji` din registrul Master canonic,
  printr-o instanță Excel separată și de scurtă durată; refuză operațiunea dacă registrul Master este deschis.
- **Protecție:** serverul ascultă exclusiv la `127.0.0.1`; cererile care declanșează o acțiune necesită antetul
  `X-PGH-Dashboard` și verificarea gazdei și originii; datele de autentificare GIS sunt citite din Windows Credential
  Manager numai în memorie, iar autentificarea este declanșată de utilizator printr-un buton.
- **Fără Excel**, aplicația funcționează cu replica JS dacă parametrii sunt exportați în directorul de date; **fără
  directorul de date**, funcționează cu Excel și motorul din Master, iar harta este goală.
- **Închidere:** Ctrl+C în fereastră, închiderea ferestrei sau `POST /api/zatvori` (cu antetul `X-PGH-Dashboard: 1`).

## 6. Verificări

| Verificare | Instrument | Criteriu |
|---|---|---|
| Definiția este completă și coerentă | `pgh_definicija.py` (la fiecare script) | lista tuturor erorilor simultan; se respinge modelul care conține `POPUNI` |
| Excel = calcul Python independent | `skripte/test_engine.py <kopija>` | diferență < 10⁻⁶ în întregul bloc anual (de regulă 10⁻¹²), toate cheile acoperite |
| Restul registrului Master rămâne intact | `skripte/usporedi_listove.py <prije> <poslije> --dopusti <list evidencije>` | nicio diferență în afara foilor `DB_*` |
| Replica JS = Excel | `dump_engine.py` + adresa aplicației `…/?paritet=1` | identic, pe toate rândurile blocului |
| Motorul față de Plan | tabelul de verificare din `DB_Izlazi` și din interfață | fiecare abatere are o explicație în jurnalul orașului |

## 7. Directorul de date al orașului

Se află în afara depozitului de cod (recomandare: în directorul orașului de pe SharePoint, de ex.
`…\8_Radno\Dashboard_podaci`). Se transmite aplicației și scripturilor prin `--podaci` sau variabila `PGH_PODACI`.

| Fișier | Generat prin | Conținut |
|---|---|---|
| `definicija_grada.py` | `skripte/novi_grad.py` (din `predlozak/`), se completează conform deciziilor coordonatorului planului | toate informațiile specifice orașului, pentru motor și interfață |
| `DNEVNIK_GRADA.md` | `skripte/novi_grad.py` (din `predlozak/`) | decizii, stare, aspecte nerezolvate, explicații ale abaterilor |
| `ULAZI_MOTORA.md` | `skripte/izgradi.py` (`popis_ulaza.py`) | lista tuturor referințelor motorului la registrul Master („contract privind datele de intrare”) |
| `params_lokalno.json` | `skripte/izgradi.py` (`dump_engine.py`) | meta, scalari `P` și tabelul de măsuri `T` (pentru ambele stări ale comutatorului), `ctrl`, starea implicită, scenarii rapide, verificare |
| `engine_dump.json` | `skripte/izgradi.py` (`dump_engine.py`) | rezultatele Excel pentru verificarea replicii JS (`?paritet=1`) |
| `karta_grada.py` | `skripte/novi_grad.py` (din `predlozak/`) | extinderea hărții, straturile măsurilor și rețelei, foile și catalogul planurilor de amenajare a teritoriului — pentru hartă |
| `mapdata_lokalno.json` | `skripte/karta_osnovna.py` din straturile GIS ale orașului | hartă de bază în pixeli: rețea, zone, trasee, locații |
| `karta/…` | `skripte/karta_pp/izgradi_kartu.py` | straturile planurilor de amenajare a teritoriului, nivelurile de restricționare, intersecțiile cu măsurile, hărți de fundal |
| `karta_postavke.json` | `skripte/novi_grad.py` (din `predlozak/`) | conexiunea la serverul GIS (fără parolă) — opțional |
| `preslika/…` | `prototip/build_artifact.py` | pagina pentru publicare și lista fișierelor însoțitoare |

## 8. Capcane tehnice

- **Excel și directoarele sincronizate.** Excel deschide fișierul dintr-un director OneDrive/SharePoint ca document
  în cloud (AutoSave, coeditare, reconcilierea versiunilor); o fereastră de dialog din instanța ascunsă blochează
  automatizarea. Prin urmare, automatizarea operează numai asupra unei copii sau copii instantanee aflate în afara
  directorului sincronizat.
- **Excel ocupat.** `RPC_E_CALL_REJECTED` și `RPC_E_SERVERCALL_RETRYLATER` înseamnă „încercați din nou” — apelurile
  după deschiderea registrului sunt încadrate într-un mecanism de reîncercare (`_retry`).
- **Închidere.** Instanța proprie este închisă cu `Quit`; dacă nu răspunde, este oprit numai procesul respectiv,
  prin handle-ul (referința) procesului deschis la pornire. Procesele Office aparținând altor utilizatori sau aplicații nu
  sunt oprite niciodată. După `Quit`, Excel poate avea nevoie de până la un minut pentru a se închide (măsurat 3–60 s);
  aceasta nu este o instanță rămasă activă accidental.
- **Deplasarea rândurilor în Master.** Inserarea unui rând într-o foaie sursă deplasează datele citite de formulele
  motorului. După fiecare revizie a registrului Master, verificați referințele (`ULAZI_MOTORA.md`) și reconstruiți motorul.
- **Ani de referință.** Anul de bază al traiectoriei trebuie să fie ≤ 2026; traiectoria de referință a livrării din primul
  an de referință trebuie să aibă o valoare egală cu livrarea de bază, altfel motorul nu reproduce traiectoria
  registrului Master (acest lucru este vizibil în verificare).
- **Ordinea în funcție de LCOH în formule** folosește `COUNTIF` cu un criteriu alcătuit dintr-un număr. Verificată
  cu setările regionale care folosesc virgula zecimală; dacă ordinea ar fi diferită cu alte setări, `test_engine.py`
  raportează acest lucru ca diferență.
- **Textul care începe cu caracterul „=”** introdus într-o celulă în afara Excel devine o formulă nevalidă, iar registrul
  nu poate fi deschis fără reparare. Introduceți acest tip de text ca text.
- **`openpyxl` numai pentru citire.** Salvarea prin `openpyxl` a unui registru care conține grafice și tabele pivot
  le distruge.
- **Directoare virtualizate.** Procesele pornite din aplicații instalate ca pachet Windows văd `%LOCALAPPDATA%` ca pe
  o copie privată pe care Excel nu o vede; păstrați fișierele de lucru în directorul utilizatorului sau în `C:\pgh-rad`.
- **Pagină de cod.** În Windows setați `PYTHONIOENCODING=utf-8` înainte de afișarea textului cu diacritice.
- **Replică.** Pagina pentru publicare are o limită de dimensiune, așadar imaginile raster ale hărților de fundal
  sunt reduse; scripturi numai de la CDN-uri permise; verificați tema deschisă și întunecată și lățimea pe dispozitive
  mobile.

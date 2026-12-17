# Tabloul de bord pentru scenarii PGH — instrucțiuni pentru Claude Code

Acest repository este un **șablon neutru** pentru tabloul de bord pentru scenariile Planului de încălzire și răcire (PGH): motor de calcul sub forma foilor de lucru `DB_*` din registrul Master al orașului (Excel prin COM), aplicație web locală și replică publicabilă (artefact). Colegii îl folosesc pentru a construi tabloul de bord pentru **propriul** oraș.

**Repository-ul conține numai cod, șabloane, instrucțiuni și un exemplu demonstrativ fictiv. Datele niciunui oraș nu intră în repository** — nici registrul Master, nici definiția orașului, nici parametrii, nici harta, nici replica generată, nici jurnalul. Tot ceea ce este specific orașului se află în *directorul de date al orașului* și se citește din *definiția orașului*.

Înaintea oricărei activități, citește:
- `UPUTA.md` — procedura pas cu pas (configurare, demonstrație, oraș nou, hartă, publicare, mentenanță);
- `docs/DEFINICIJA_GRADA.md` — toate câmpurile definiției orașului;
- `docs/KAKO_RADI.md` — regulile motorului, cheile, aplicația, verificările, capcanele;
- `docs/KARTA.md` — atunci când se lucrează la hartă: reguli de afișare a extinderii rețelei, straturi de intrare, fluxul de prelucrare a planurilor de amenajare a teritoriului;
- jurnalul orașului (`DNEVNIK_GRADA.md` în directorul de date al orașului), dacă există — acolo sunt deciziile și stadiul activității.

Skill-ul `pgh-dashboard` (`.claude/skills/pgh-dashboard/SKILL.md`; utilizatorul îl invocă prin `/pgh-dashboard <grad>`) prezintă aceeași procedură ca succesiune de pași pentru ghidarea utilizatorului de la un tablou de bord gol la unul publicat.

## Cum se ghidează utilizatorul

Stabilește la început: care este orașul, unde se află registrul Master, unde este directorul de date al orașului, cine este coordonatorul planului și dacă `Postavi.cmd` a fost finalizat cu succes (UPUTA, părțile A și B). Dacă directorul de date nu există, creează-l cu `skripte\novi_grad.py`. Apoi urmează în ordine partea C. Formulează deciziile din C-2 **în serii de întrebări**, fiecare cu o recomandare și o justificare succintă; consemnează în jurnalul orașului ceea ce s-a convenit înainte de generare. Nu omite etapele de aprobare:

| Etapă de aprobare | Înaintea cărei operațiuni | Ce aprobă utilizatorul |
|---|---|---|
| K1 — definiția | generarea motorului | lista măsurilor și rolurilor, scenariul țintă, ipotezele `[P]`, lista datelor de intrare (`ULAZI_MOTORA.md`) |
| K2 — registrul Master | scrierea în registrul Master de referință | lista numerotată a modificărilor, rezultatele verificărilor, explicațiile abaterilor constatate |
| K3 — publicarea | partajarea replicii | faptul că pagina nu conține nimic confidențial și cine primește linkul |

## Reguli care nu pot fi încălcate

1. **Toate valorile numerice sunt calculate de registrul Master al orașului.** Motorul este alcătuit din foile de lucru noi `DB_Ulazi`, `DB_Motor`, `DB_Izlazi`, `DB_Scenariji` și intervalele denumite `DB_*`; acestea doar fac referire la foile existente. Nicio celulă existentă a registrului Master nu este modificată.
2. **Tabloul de bord prezintă toate măsurile identificate de Planul și registrul Master ale orașului — și nicio altă măsură.** O măsură absentă din registrul Master nu se adaugă, nici măcar cu parametri „împrumutați” de la o măsură asemănătoare, din exemplul demonstrativ sau de la alt oraș.
3. **Nu inventa valori numerice, reglementări sau surse.** Fiecare parametru este o formulă care face referire la o celulă din registrul Master. Dacă data lipsește: eticheta `[O]` și o întrebare pentru utilizator. O ipoteză a tabloului de bord este permisă numai în urma deciziei explicite a utilizatorului, marcată `[P]`, cu sursa ei. Valorile demonstrative sunt fictive și nu reprezintă niciodată o sursă.
4. **Registrul Master de referință se modifică numai cu aprobarea explicită a utilizatorului.** Ordinea: copie în afara OneDrive → generare → `test_engine.py` → `usporedi_listove.py` → listă numerotată a modificărilor → aprobare → copie de siguranță → generare cu `--log` → copiere la destinație → verificarea deschiderii. Fără aprobare, nu se scrie nimic în directorul proiectului de pe SharePoint.
5. **Modifică fișierele Excel și Word numai prin COM** (`DispatchEx`, instanță proprie ascunsă); folosește `openpyxl` numai pentru citire. Registrul Master conține grafice și tabele pivot pe care `openpyxl` le distruge la salvare.
6. **Nu închide niciodată procese Office pe care nu le-ai pornit personal.** Închide propria instanță cu `Quit`. Oprește aplicația locală prin `POST /api/zatvori` (antet `X-PGH-Dashboard: 1`), nu prin întreruperea procesului. Nu apăsa butoane în casetele de dialog Office fără decizia utilizatorului.
7. **Registrul Master nu se deschide în Excel direct dintr-un director sincronizat.** Aplicația operează pe o copie instantanee locală (`~/.pgh_dashboard/snimka`), iar scripturile pe o copie în afara OneDrive (`C:\pgh-rad\<grad>`).
8. **Datele de autentificare numai în Windows Credential Manager.** Parolele, cheile și tokenurile nu intră în cod, fișiere, jurnale, comenzi sau conversații. Autentificarea la serverul GIS este inițiată exclusiv de utilizator (buton în interfață, `Pohrani_GIS_prijavu.cmd`); nu o iniția niciodată personal.
9. **Datele orașului se salvează în directorul de date al orașului, nu în repository.** Repository-ul este public. `.gitignore` exclude fișierele obișnuite, dar înaintea fiecărei operațiuni `git add` verifică `git status`. Nimic din ceea ce este marcat drept confidențial nu intră nici în replica publicată.
10. **Utilizatorul ia deciziile.** Alegerea măsurilor și rolurilor, a scenariului țintă, a ipotezelor și toate aspectele care nu sunt stabilite în mod univoc în registrul Master se supun unei întrebări însoțite de o recomandare.
11. **Se păstrează aspectul interfeței** (dispunere, culori, grafice, hartă). Pentru un oraș se schimbă denumirile, textele și lista măsurilor — prin definiție, nu prin cod. Codul interfeței se modifică numai când utilizatorul solicită explicit o îmbunătățire a nucleului.
12. **Restricțiile spațiale au trei niveluri** (interdicție / condiție / recomandare) plus o condiție prealabilă de planificare; nivelurile sunt propuneri `[P]` până la confirmarea lor prin analiza juridică. Un strat lipsă se consemnează ca deficiență și nu se desenează aproximativ.
13. **Rezultatele verificării față de Plan nu se înfrumusețează.** Abaterea se explică și se consemnează; toleranța nu se mărește pentru ca verificarea să fie trecută.

## Unde se află fiecare element

| Ce se modifică | Unde |
|---|---|
| Tot ceea ce este specific orașului (măsuri, referințe, scenarii, texte) | `definicija_grada.py` în directorul de date al orașului — **nu în cod** |
| Regulă de calcul (nucleu) | `skripte/build_engine.py` (formule; sursa de referință), `skripte/test_engine.py` (`reference`), `app/static/app.js` (`run`) — întotdeauna toate trei |
| Structura foilor de lucru `DB_*` | `build_engine.py` (`Plan`); citirea se face prin metadate (`app/db_listovi.py`) |
| Interfață | `app/static/index.html`, `app.js`, `karta_pp.js` |
| Harta orașului | `karta_grada.py` (extinderea hărții, straturi, catalog) și `karta_postavke.json` în directorul de date al orașului; `mapdata_lokalno.json` și `karta\` sunt rezultate ale scripturilor, nu se editează manual |
| Reguli de afișare pe hartă a extinderii rețelei | `renderMap` în `app/static/app.js` (descriere: `docs/KARTA.md`, 1.1) |

## Succesiunea operațiunilor după fiecare modificare a definiției, a nucleului sau revizuire a registrului Master

Printr-o singură comandă, pe copii (registrul Master de referință nu este atins):

```
python skripte\izgradi.py --podaci <mapa podataka> --master <Master grada>       → šest kvačica
aplikacija nad kopijom …/?paritet=1                                              → U REDU
python prototip\build_artifact.py --podaci <mapa podataka>
```

`izgradi.py` execută în ordine următoarele operațiuni, care pot fi executate și individual:

```
kopija Mastera u C:\pgh-rad\<grad>\prije i \poslije      (Master ne smije biti otvoren)
python skripte\popis_ulaza.py   --definicija <definicija>                       → ULAZI_MOTORA.md
python skripte\build_engine.py  <poslije>\<Master>.xlsx --definicija <definicija> [--zamijeni]
python skripte\test_engine.py   <poslije>\<Master>.xlsx                         → U REDU
python skripte\usporedi_listove.py <prije>\<Master>.xlsx <poslije>\<Master>.xlsx [--dopusti <list evidencije>]
python skripte\dump_engine.py   <poslije>\<Master>.xlsx --podaci <mapa podataka>
```

Scrierea în registrul Master de referință (generarea cu `--log "odobrio …"`) are loc numai după aprobare. Modificarea nucleului nu este finalizată până când `test_engine.py` și verificarea concordanței calculelor nu sunt trecute și pe exemplul demonstrativ (`demo/`), deoarece acesta are o structură a măsurilor diferită de cea a oricărui oraș.

## Hartă

```
python skripte\karta_osnovna.py <mapa podataka> --grad <karta_grada.py> --definicija <definicija>     → mapdata_lokalno.json
python skripte\karta_pp\izgradi_kartu.py <radna mapa> <mapa podataka> --grad <karta_grada.py>         → karta\pp_*.json, podloge
```

Harta de bază este generată din straturile GIS ale orașului (rețea, amplasamente, trasee, zone); straturile sunt rezultatul analizei spațiale a Planului — dacă lipsesc, informează utilizatorul, nu desena zone sau trasee aproximative. Cantitatea de energie termică a zonelor (`SUCELJE['zone']`) este o mărime definită în plan, cu o sursă identificată, nu o estimare. Fluxul planurilor de amenajare a teritoriului se oprește la georeferențiere: efectuează această etapă împreună cu utilizatorul, verificând abaterile (`docs/KARTA.md`, 2.2).

## Publicarea replicii

`prototip/build_artifact.py --podaci <mapa>` generează o pagină completă (`<!DOCTYPE html>`, titlu, descriere pentru căutare `claude:search`) și o listă a fișierelor auxiliare ale hărții. Public-o prin instrumentul pentru artefacte: pagina ca `index.html`, fișierele auxiliare la căile din `<grad>_dashboard_files.json` (cale publicată → fișier local). Dacă instrumentul tău de publicare adaugă singur structura de bază a paginii și solicită numai conținutul, generează cu `--bez-kostura`. La o nouă versiune, actualizează artefactul **existent**, pentru ca linkul să rămână același, și transmite numai fișierele hărții care s-au modificat. Înainte de publicare, citește pagina și verifică K3; descrierea pentru căutare poate menționa doar ceea ce pagina însăși afișează — dacă o modifici (`--opis`), limitează-te la două până la patru propoziții și mai puțin de 600 de caractere.

## Convenții

- Limba: croată (cod, comentarii, interfață, documentație).
- Numere în text și în interfață: `1 586 278,85` (spațiu pentru mii, virgulă zecimală); unitatea lângă valoarea numerică; distinge energia termică livrată de cea produsă, MW termici de MW electrici.
- Etichete de calitate: `[M]` măsurat / din registrul Master, `[P]` ipoteză sau estimare, `[O]` aspect nerezolvat.
- Python pe Windows: `PYTHONIOENCODING=utf-8` înaintea afișării textului cu diacritice; mediul virtual și repository-ul în afara OneDrive.
- Commit: o singură modificare logică, mesaj în limba croată, versiunea motorului în mesaj atunci când motorul se modifică; numai cod.

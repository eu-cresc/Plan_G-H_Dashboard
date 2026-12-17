---
name: pgh-dashboard
description: Realizarea tabloului de bord pentru scenariile Planului de încălzire și răcire (PGH) al unui oraș, pe baza acestui șablon — motor în registrul Master al orașului, aplicație locală, hartă cu extinderea sistemului centralizat de alimentare cu energie termică (rețea, zone, trasee, amplasamente ale măsurilor, straturi ale planurilor de amenajare a teritoriului) și replică publicabilă (artefact). Utilizează când utilizatorul spune „/pgh-dashboard”, „dashboard za grad X” (tablou de bord pentru orașul X), „postavi dashboard” (configurează tabloul de bord), „napravi kartu za dashboard” (creează harta pentru tabloul de bord), „širenje mreže na karti” (extinderea rețelei pe hartă), „izgradi motor u Masteru” (generează motorul în registrul Master), „objavi presliku dashboarda” (publică replica tabloului de bord) sau reia lucrul la tabloul de bord al orașului.
---

# Tabloul de bord PGH — ghidare de la stadiul gol la publicare

Tu ghidezi utilizatorul; acesta ia deciziile. Regulile din `CLAUDE.md` se aplică fără excepție (registrul Master de referință numai cu aprobare, datele orașului în afara repository-ului, nimic nu se inventează sau nu se preia din exemplul demonstrativ ori din alt oraș, parolele numai în Windows Credential Manager, procesele Office ale altor utilizatori nu se opresc). Execută comenzile din rădăcina repository-ului; setează `PYTHONIOENCODING=utf-8` înaintea comenzilor Python. Python este `.venv\Scripts\python` dacă există, altfel `python`.

## 0. Stabilește situația (întotdeauna la început)

1. Care este orașul? Unde sunt registrul Master, directorul de date al orașului și (pentru hartă) straturile GIS? Cine este coordonatorul planului?
2. Există `.venv`? Dacă nu: utilizatorul execută `Postavi.cmd` (venv, pachete, test pe orașul demonstrativ). Nu continua până când demonstrația nu se încheie cu `U REDU` — acesta dovedește că Excel, Python și aplicația funcționează pe calculatorul respectiv.
3. Există directorul de date cu `DNEVNIK_GRADA.md`? Dacă da, citește-l și reia de unde s-a întrerupt activitatea. Dacă nu:

   ```
   python skripte\novi_grad.py "<Naziv grada>" --podaci "<mapa grada>\8_Radno\Dashboard_podaci" --master "<Master grada>"
   ```

## 1. Decizii (etapa K1) — înaintea oricărei generări

Citește Planul și registrul Master **numai pentru citire** (`openpyxl`, o dată cu `data_only=False`, o dată cu `True`). Adresează întrebările în serii, fiecare cu o recomandare și o justificare; consemnează imediat răspunsurile în `DNEVNIK_GRADA.md`:

1. Măsurile Planului și rolurile acestora (`docs/DEFINICIJA_GRADA.md`, partea 4). Toate măsurile Planului și numai acestea. O măsură care nu se încadrează în niciun rol este un aspect nerezolvat `[O]` — nu o forța să ia o altă formă.
2. Scenariul țintă (datele de intrare implicite) și locul unde se află în registrul Master.
3. Comutatorul condițional și resursa partajată — dacă există.
4. Ipotezele tabloului de bord `[P]` — numai cele care nu există în registrul Master, cu valoare și sursă.
5. Scenariile rapide și indicatorii de verificare față de registrul Master.

Apoi completează `definicija_grada.py` (fiecare `POPUNI`). Fiecare valoare numerică este o formulă care face referire la o celulă din registrul Master. Prezintă utilizatorului `ULAZI_MOTORA.md` (generat în etapa următoare) și solicită confirmarea listei datelor de intrare.

## 2. Motorul: generare și verificări printr-o singură comandă

```
python skripte\izgradi.py --podaci "<mapa podataka>" --master "<Master grada>"
```

Lucrează exclusiv pe copii în `C:\pgh-rad\<grad>`. Procesul trebuie să se încheie cu toate cele șase bife. Apoi:

- Explică fiecare `odstupa` din verificarea față de Plan împreună cu utilizatorul și consemneaz-o în jurnal (cel mai frecvent: bilanț anual față de modelul orar sau zilnic din Plan). Dacă motivul este o eroare în definiție, corecteaz-o și repetă. Toleranța nu se mărește.
- Pornește aplicația pe copie și verifică `…/?paritet=1` → `U REDU`.
- Erori: mesajul scriptului indică ce este în neregulă; cauzele frecvente se află în `UPUTA.md`, partea G.

## 3. Scrierea în registrul Master de referință (etapa K2) — numai cu aprobare explicită

Prezintă utilizatorului lista numerotată a modificărilor (patru foi de lucru noi `DB_*`, intervale denumite, înregistrări în jurnalul de evidență) și rezultatele verificărilor. După aprobare: copie de siguranță a registrului Master de referință → generare pe o copie nouă cu `--zamijeni --log "odobrio Ime Prezime, datum"` → `usporedi_listove.py … --dopusti <list evidencije>` → copiere la destinație în timp ce nimeni nu are registrul Master deschis (copiere, nu mutare) → utilizatorul îl deschide și confirmă că se deschide corect. Apoi `dump_engine.py` pe acea copie și lansatorul `Pokreni_lokalno_<grad>.cmd`.

## 4. Hartă: extinderea sistemului centralizat de alimentare cu energie termică pe un fundal GIS

Tabloul de bord funcționează și fără hartă; harta se adaugă în trei etape independente (`docs/KARTA.md`). Pentru hartă este necesară suplimentar instalarea `pip install --only-binary=:all: -r requirements-karta.txt`.

**4a. Harta de bază** — rețea, zone de extindere, trasee și amplasamente ale măsurilor din straturile GIS ale orașului (EPSG:3765):

1. În `karta_grada.py` completează `PROSTOR` (extinderea hărții: `X0`, `Y1`, `RES`, `W`, `H`), `MJERE_SLOJEVI` și `OSNOVNA_KARTA`. Straturile necesită atributele: amplasamente `mjera`, `naziv`; trasee `mjera`, `naziv`; zone `zona` (și, în măsura posibilului, `tip`, `povrsina_ha`). Identificatorii din atributul `mjera` trebuie să fie identificatorii măsurilor din definiție (`'C1'`, `'C2 + S1'`).
2. `python skripte\karta_osnovna.py "<mapa podataka>" --grad "<mapa podataka>\karta_grada.py"` — scriptul verifică identificatorii și zonele în raport cu definiția; rezolvă avertismentele înainte de a continua.
3. Logica extinderii: în `SUCELJE['zone']` din definiție menționează zonele în ordinea racordării, cu cantitatea indicativă de energie termică a zonei (`g`, GWh) și măsura care reprezintă condiția (`uvjet`), sau furnizează-le ca atribute ale stratului de zone (`toplina_gwh`, `uvjet_mjera`). Cantitatea de energie termică a zonei este o mărime definită în plan, cu o sursă identificată — dacă lipsește, întreabă utilizatorul; nu o estima personal.

Dacă straturile măsurilor nu există, elaborarea acestora este sarcina analizei spațiale a Planului (agentul `pgh-prostorni` din PGH toolkit), nu a tabloului de bord — informează utilizatorul în loc să desenezi zone aproximative.

**4b. Straturile planurilor de amenajare a teritoriului și suprapunerea restricțiilor** — fluxul `skripte\karta_pp\` (PDF cu straturi → georeferențiere → suprafețe → hartă), `docs/KARTA.md`, partea 2:

1. Verifică împreună cu utilizatorul dacă PDF-urile planșelor au straturi (o planșă scanată se înregistrează în `NEDOSTAJE`, nu se desenează aproximativ).
2. În `karta_grada.py` introdu `PLANOVI`, `LISTOVI`, `PDF_MAPA`, `PDF_PODLOGA`, apoi execută
   `python skripte\karta_pp\izgradi_kartu.py C:\pgh-rad\<grad>\karta "<mapa podataka>" --grad "<mapa podataka>\karta_grada.py"`.
   Prima execuție extrage straturile și se oprește la georeferențiere.
3. Efectuează georeferențierea (`georef_mreze.py … --slicnost`) împreună cu utilizatorul: care rețea de pe planșă, cu care rețea de coordonate cunoscute. Prezintă abaterea mediană și diferența dintre transformările din cele două rețele; fără confirmarea utilizatorului nu continua.
4. Repetă comanda din punctul 2. Din lista „slojevi PDF-a kojih nema u katalogu” (straturi PDF absente din catalog) și legenda planșei alcătuiește `NAZIVI`; propune nivelurile (`RAZINE`) cu justificare (reglementare sau prevedere a planului) și prezintă-le utilizatorului spre confirmare — acestea sunt propuneri `[P]` până la confirmarea lor prin analiza juridică. Repetă comanda până la completarea catalogului.
5. Compară suprafețele zonelor cu textul planului și examinează harta în tabloul de bord („Slojevi” — Straturi, „Preklop ograničenja” — Suprapunerea restricțiilor).

**4c. Conectarea la serverul GIS** — `karta_postavke.json` și `Pohrani_GIS_prijavu.cmd`. Autentificarea este inițiată exclusiv de utilizator; parola nu se introduce nicăieri în afara casetei de dialog Windows.

## 5. Publicarea replicii (etapa K3)

Condiții: parametri recenți (`dump_engine.py`) și concordanța calculelor `U REDU`. Apoi:

```
python prototip\build_artifact.py --podaci "<mapa podataka>"
```

Rezultatul este o pagină completă, pregătită pentru publicare (`<!DOCTYPE html>`, titlu, descriere pentru căutare `claude:search` pe care scriptul o alcătuiește singur; text diferit: `--opis "…"`, două până la patru propoziții, mai puțin de 600 de caractere, numai ceea ce afișează pagina). Dacă instrumentul tău de publicare adaugă singur structura de bază a paginii, generează cu `--bez-kostura`.

Citește pagina generată, verifică împreună cu utilizatorul că nu conține nimic confidențial, apoi public-o drept artefact: pagina `preslika\<grad>_dashboard.html` ca `index.html`, fișierele auxiliare din `<grad>_dashboard_files.json` (cale publicată → fișier local). La fiecare nouă versiune, actualizează **același** artefact, pentru ca linkul să rămână același, și transmite numai fișierele hărții care s-au modificat; consemnează adresa în jurnal. Partajarea prin link se activează de către proprietar.

## 6. La finalul fiecărei sesiuni

Actualizează `DNEVNIK_GRADA.md`: stadiul, deciziile, aspectele nerezolvate, explicațiile abaterilor, adresa replicii. Nimic din directorul de date al orașului nu intră în repository; înainte de `git add`, verifică `git status`.

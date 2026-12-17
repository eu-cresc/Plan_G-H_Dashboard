# Ghid — tabloul de bord al scenariilor planului de încălzire și răcire pentru orașul dumneavoastră

[Original croat](../../UPUTA.md) | [English](../en/UPUTA.md)

Destinat colegilor care elaborează planuri de încălzire și răcire și doresc să construiască tabloul de bord pentru propriul oraș cu același motor și aceeași logică. Activitatea se realizează în **Claude Code** (aplicație desktop sau terminal). Ghidul stabilește succesiunea pașilor. Descrierea tehnică se află în `docs/KAKO_RADI.md`.

**Calea cea mai scurtă:** `Postavi.cmd` (partea A) → `/pgh-dashboard <grad>` în Claude Code. Claude vă conduce prin părțile C, D și E și execută comenzile; dumneavoastră decideți și aprobați etapele. Ghidul rămâne descrierea de referință a fluxului, pentru lucru pas cu pas și pentru verificarea activității Claude.

**Trei reguli valabile pe tot parcursul:**

1. **Codul este comun, datele sunt ale dumneavoastră.** Repository-ul este public. Nimic din orașul propriu nu se include: Master, definiție, hartă sau replica generată.
2. **Valorile sunt calculate de Master-ul orașului.** Motorul este alcătuit din foi noi `DB_*`; celulele existente nu se modifică. Master-ul oficial se modifică numai după verificări și aprobarea explicită a coordonatorului planului.
3. **Deciziile aparțin coordonatorului planului.** Claude Code formulează întrebări în serii, fiecare cu o recomandare; deciziile se înscriu în jurnalul orașului înainte de construire.

**Ce este necesar pentru orașul dumneavoastră:**

| Pentru | Ce | De unde |
|---|---|---|
| Motor și interfață | Registru Master al orașului cu măsuri, potențiale, costuri și scenariu țintă | Planul de încălzire și răcire al orașului |
| Harta extinderii rețelei | Straturi GIS în EPSG:3765: rețea termică, locațiile și traseele măsurilor, zone de extindere | Analiza spațială a planului |
| Suprapunerea cu planurile urbanistice | Hărți PDF cu straturi păstrate și cel puțin o grilă de coordonate cunoscute pentru georeferențiere | Municipalitate, operatorul rețelei |

Tabloul funcționează și numai cu Master; harta și suprapunerile se adaugă când există straturi. EPSG:3765 este sistemul de referință al fluxului croat original, nu un sistem validat automat pentru România.

Cuprins: [A. Configurare](#a-configurare) · [B. Test pe orașul demo](#b-test-pe-orașul-demo) · [C. Orașul dumneavoastră: motor](#c-orașul-dumneavoastră-motor) · [D. Hartă](#d-hartă) · [E. Publicarea replicii](#e-publicarea-replicii-artefact-claude) · [F. Întreținere](#f-întreținere) · [G. Erori frecvente](#g-erori-frecvente).

---

## A. Configurare

O dată pentru fiecare calculator.

1. **Cerințe:** Windows 10/11, Microsoft Excel (desktop, Microsoft 365), [Python](https://www.python.org/downloads/) 3.12 sau ulterior (verificat pe 3.14; la instalare activați „Add python.exe to PATH”), [Git](https://git-scm.com/download/win), Claude Code.
2. **Clonați repository-ul în afara OneDrive** (directorul sincronizat poate afecta Git și Excel):

   ```powershell
   git clone https://github.com/ivanprzulj-max/Plan_G-H_Dashboard.git C:\repos\Plan_G-H_Dashboard
   ```

3. **Dublu clic pe `Postavi.cmd`** în directorul repository-ului. Scriptul creează mediul virtual `.venv`, instalează pachetele din `requirements.txt` și execută întregul flux pentru un oraș fictiv (partea B). Copiile de lucru merg în `C:\pgh-rad`; puteți indica alt director din afara OneDrive prin variabila de mediu `PGH_RAD`.

   Alternativ, manual: `python -m venv .venv` apoi `.venv\Scripts\python -m pip install -r requirements.txt`. Pentru hartă (D), suplimentar: `.venv\Scripts\python -m pip install --only-binary=:all: -r requirements-karta.txt`.

4. **Claude Code:** deschideți `C:\repos\Plan_G-H_Dashboard` ca proiect; se încarcă regulile (`CLAUDE.md`) și comanda `/pgh-dashboard`. Adăugați directorul orașului ca director suplimentar al sesiunii și introduceți:

   ```
   /pgh-dashboard <naziv grada>
   ```

În PowerShell, înainte de rularea manuală a scripturilor, setați `$env:PYTHONIOENCODING = "utf-8"` (mesajele conțin diacritice).

---

## B. Test pe orașul demo

`Postavi.cmd` execută pe orașul fictiv „Demograd” aceiași pași ca pentru orașul dumneavoastră: creează Master, construiește motorul pe copie, îl verifică și exportă parametrii. Trebuie să se încheie astfel (mesajele originale):

```
  [✓] Definicija i popis ulaza
  [✓] Kopije Mastera izvan OneDrivea
  [✓] Gradnja motora (0 grešaka u ćelijama)
  [✓] Motor = neovisna referenca
  [✓] Ostatak Mastera netaknut
  [✓] Parametri za sučelje i presliku
  Kontrola naspram ciljnog scenarija Plana: 4 od 4 ✓
```

Aceasta confirmă că Excel, Python și scripturile funcționează pe calculator. La întrebarea finală răspundeți „D” pentru a deschide tabloul demo (`http://127.0.0.1:8765/`); adresa `http://127.0.0.1:8765/?paritet=1` trebuie să afișeze `U REDU` (OK). Opriți aplicația cu Ctrl+C în fereastra sa.

Deschideți `demo\definicija_grada.py` și `C:\pgh-rad\demo\poslije\MasterSheet_Demo.xlsx` (foile `DB_*`): exemplul a ceea ce veți crea pentru orașul propriu. Comenzile individuale pentru aceiași pași sunt în `demo\README.md`.

---

## C. Orașul dumneavoastră: motor

### C-1. Pregătirea directorului de date

```powershell
.venv\Scripts\python skripte\novi_grad.py "<Naziv grada>" --podaci "<mapa grada>\8_Radno\Dashboard_podaci" --master "<Master na SharePointu>"
```

Se creează următoarele (fișierele existente nu sunt suprascrise):

| Ce | Unde | Rol |
|---|---|---|
| `definicija_grada.py` | Directorul de date al orașului | Tot ce este specific orașului pentru motor și interfață (completat la C-3) |
| `DNEVNIK_GRADA.md` | Directorul de date | Decizii, situație, puncte deschise; completat din prima zi |
| `karta_grada.py`, `karta_postavke.json` | Directorul de date | Setările hărții (partea D) |
| `prije\`, `poslije\` | `C:\pgh-rad\<oznaka grada>\` | Copii de lucru ale Master-ului în afara OneDrive |
| `Pokreni_lokalno_<oznaka>.cmd` | Rădăcina repository-ului (neurmărit de Git) | Dublu clic pornește dashboardul orașului |

Directorul de date este în directorul orașului pe SharePoint, niciodată în repository (scriptul refuză).

### C-2. Decizii (serii de întrebări)

Claude Code citește planul și Master-ul (numai citire) și adresează întrebări coordonatorului planului. Fără aceste decizii nu se construiește:

| # | Întrebare | Ce se decide |
|---|---|---|
| 1 | Ce măsuri și cu ce rol? | Toate măsurile identificate în plan și Master, fără altele. Roluri: sursă SACET, sursă descentralizată, stocare, cazan electric, răcire, fotovoltaice pe clădiri, centrală fotovoltaică, încălzire electrică directă, industrie (`docs/DEFINICIJA_GRADA.md`, partea 4). |
| 2 | Care este scenariul țintă? | Intrările implicite ale tabloului: rata renovării, livrarea în 2050, anul până la care este permis gazul, modurile și ponderile măsurilor — și localizarea lor în Master. |
| 3 | Există condiționări și resurse comune? | Ex. decizie care deblochează măsura; limită de biomasă comună a două surse. |
| 4 | Care sunt ipotezele `[P]` ale tabloului? | Numai ce lipsește din Master, cu valoare și sursă. Restul este o formulă către Master. |
| 5 | Scenarii rapide și control? | Butoane în interfață; indicatori pentru comparația permanentă a motorului cu scenariul țintă din Master. |

Dacă o măsură nu se încadrează în niciun rol sau Master-ul nu conține un input necesar motorului, se consemnează un **aspect nerezolvat `[O]`** în jurnal, nu o ipoteză. Nimic nu se copiază din demo sau din alt oraș.

### C-3. Definiția orașului

Completați `definicija_grada.py` conform deciziilor (Claude Code vă asistă); fiecare câmp este descris în `docs/DEFINICIJA_GRADA.md`. Fiecare valoare numerică este o formulă către o celulă Master.

### C-4. Construire și verificări pe copie — o singură comandă

Master-ul nu trebuie să fie deschis în Excel când este copiat de script.

```powershell
.venv\Scripts\python skripte\izgradi.py --podaci "<mapa podataka>" --master "<Master na SharePointu>"
```

Master-ul oficial **nu se modifică**: scriptul îl copiază în `C:\pgh-rad\<oznaka>\prije` și `\poslije` și lucrează acolo.

| Pas | Ce realizează | Rezultat obligatoriu |
|---|---|---|
| 1. Lista intrărilor | Verifică definiția și scrie `ULAZI_MOTORA.md` — fiecare celulă Master citită de motor | Fără erori; **analizați lista cu coordonatorul planului** (acord privind intrările) |
| 2. Copii | Master → `prije\` și `poslije\` | — |
| 3. Construire | Foi `DB_*` în copia `poslije` | `greške u ćelijama: 0` (0 erori în celule) |
| 4. Verificare independentă | Excel față de calculele Python într-o serie de scenarii | `U REDU` (OK) |
| 5. Comparare foi | `prije` față de `poslije` | `NEMA RAZLIKA izvan listova DB_*` (fără diferențe în afara foilor DB_*) — restul Master-ului intact |
| 6. Parametri | `params_lokalno.json` și `engine_dump.json` în directorul de date | — |

La final se afișează sinteza (șase bife), controlul față de scenariul țintă al planului și pasul următor. Opțiuni: `--bez-kopiranja` (lucrează pe copiile existente), `--bez-usporedbe` (omite pasul 5 pentru Master mare; pas obligatoriu înainte de înscrierea în Master-ul oficial). Scripturile individuale (`popis_ulaza.py`, `build_engine.py`, `test_engine.py`, `usporedi_listove.py`, `dump_engine.py`) se pot executa separat; ordinea este în `CLAUDE.md`.

### C-5. Verificare față de plan

Construirea afișează tabelul de control: motor / Master / diferență / statut. Fiecare `odstupa` (abatere) trebuie explicată, cel mai frecvent prin diferența metodologică (bilanț anual față de modelul orar/zilnic din plan). Explicația și persoana care a acceptat-o se consemnează în jurnal. Toleranța nu se majorează doar pentru trecerea controlului; dacă există o eroare în definiție, corectați-o.

### C-6. Aprobare și înscriere în Master-ul oficial

1. Claude Code întocmește **lista numerotată a modificărilor** (patru foi noi, intervale denumite, înregistrări în evidență) și rezultatele verificărilor. Coordonatorul planului aprobă explicit.
2. Copie de siguranță a Master-ului oficial în directorul orașului (ex. `…\Radno\_rev_<datum>\`).
3. Construire pe copie proaspătă cu evidență, apoi repetarea verificărilor:

   ```powershell
   .venv\Scripts\python skripte\build_engine.py C:\pgh-rad\<grad>\poslije\<Master>.xlsx --definicija "…\definicija_grada.py" --zamijeni --log "odobrio Ime Prezime, 4. 11. 2026."
   .venv\Scripts\python skripte\test_engine.py C:\pgh-rad\<grad>\poslije\<Master>.xlsx
   .venv\Scripts\python skripte\usporedi_listove.py C:\pgh-rad\<grad>\prije\<Master>.xlsx C:\pgh-rad\<grad>\poslije\<Master>.xlsx --dopusti <list evidencije>
   ```

4. Când nimeni nu are Master-ul deschis: copiați (nu mutați) fișierul din `poslije\` în locația oficială, deschideți-l în Excel și verificați absența avertismentelor și prezența foilor `DB_*`.
5. Exportați parametrii din copia finală:

   ```powershell
   .venv\Scripts\python skripte\dump_engine.py C:\pgh-rad\<grad>\poslije\<Master>.xlsx --podaci "<mapa podataka>"
   ```

Fără aprobare nu se scrie nimic în directorul proiectului pe SharePoint.

### C-7. Lansare

Dublu clic pe `Pokreni_lokalno_<oznaka>.cmd` (creat la C-1; puteți corecta în acest fișier căile către Master și directorul de date). Sau:

```powershell
.venv\Scripts\python app\app.py --master "<Master na SharePointu>" --podaci "<mapa podataka>"
```

Aplicația utilizează propriul instantaneu al Master-ului, astfel încât acesta poate rămâne deschis în Excel. Verificați `http://127.0.0.1:8765/?paritet=1` → `U REDU`. Controlul față de Master este vizibil în partea de jos a paginii. Înainte de înscrierea în Master-ul oficial, porniți aplicația pe copia din `poslije\` (comanda este afișată de `izgradi.py`).

---

## D. Hartă

Tabloul funcționează și fără hartă; harta se adaugă în trei pași independenți. Detalii, atributele straturilor și reguli de afișare: `docs/KARTA.md`. Sunt necesare pachete suplimentare (A, pasul 3).

### D-1. Harta de bază — extinderea SACET

Harta arată rețeaua existentă, zonele de extindere racordate pe măsură ce crește energia livrată, traseele și locațiile activate la implementarea măsurilor. Se construiește din straturile GIS ale orașului (EPSG:3765):

1. În `karta_grada.py` completați `PROSTOR` (extinderea hărții), `MJERE_SLOJEVI` (locații, trasee, zone) și `OSNOVNA_KARTA` (rețea termică; opțional: restricții, drumuri, râuri, afișare locații). Atributul `mjera` trebuie să conțină codurile măsurilor din definiția orașului.
2. În definiția orașului, indicați zonele în ordinea racordării, cu energia termică indicativă și măsura condiționantă (`SUCELJE['zone'])), sau furnizați-le ca atribute ale stratului (`toplina_gwh`, `uvjet_mjera`).
3. Executați:

   ```powershell
   .venv\Scripts\python skripte\karta_osnovna.py "<mapa podataka>" --grad "<mapa podataka>\karta_grada.py" --definicija "<mapa podataka>\definicija_grada.py"
   ```

Se creează `mapdata_lokalno.json`; mesajele prezintă lungimea rețelei, locațiile, traseele, zonele și rezultatul verificării față de definiție. Straturile măsurilor sunt rezultatul analizei spațiale a planului: dacă nu există, tabloul nu le înlocuiește cu schițe aproximative.

### D-2. Straturile planurilor urbanistice și suprapunerea restricțiilor

Dacă reprezentările cartografice ale planurilor sunt PDF-uri cu straturi păstrate, fluxul `skripte\karta_pp\` extrage straturile, le georeferențiază și calculează intersecțiile cu măsurile. Toate datele specifice orașului (planșe, catalog de straturi, niveluri de restricții) sunt în `karta_grada.py`. Apoi o comandă, repetată până la completarea catalogului:

```powershell
.venv\Scripts\python skripte\karta_pp\izgradi_kartu.py C:\pgh-rad\<grad>\karta "<mapa podataka>" --grad "<mapa podataka>\karta_grada.py"
```

Scriptul se oprește la georeferențiere (singurul pas care necesită discernământ) și indică ce trebuie făcut; procedura și verificările sunt descrise în `docs/KARTA.md`, partea 2. Nivelurile de restricții sunt propuneri `[P]` până la confirmarea analizei juridice.

### D-3. Conectare la server GIS (opțional)

`karta_postavke.json` (director date) și `skripte\Pohrani_GIS_prijavu.cmd`, executat de **utilizator**. Nu introduceți vreodată parola în fișier, comandă sau conversația cu Claude. Numai utilizatorul pornește autentificarea în interfață.

---

## E. Publicarea replicii (artefact Claude)

Replica este o pagină independentă: aceeași interfață și hartă, calcule realizate în browser (replica JS a motorului), fără Excel.

1. Condiții: parametri recent exportați din Master (C-4 sau C-6) și concordanță `U REDU` (C-7).
2. Construire:

   ```powershell
   .venv\Scripts\python prototip\build_artifact.py --podaci "<mapa podataka>"
   ```

   Se creează `<mapa podataka>\preslika\<grad>_dashboard.html` și `<grad>_dashboard_files.json` (lista fișierelor hărții). Pagina completă este gata de publicare; titlul este însoțit de o descriere scurtă pentru căutare (eticheta `claude:search`), compusă din numele orașului și conținutul afișat. O descriere diferită se stabilește prin `--opis "…"`: două–patru propoziții, sub 600 de caractere, numai informații vizibile (fără nume de persoane sau date inexistente în pagină).
3. În Claude Code: *Publică `<…>\preslika\<grad>_dashboard.html` ca artefact; fișierele hărții sunt în `<grad>_dashboard_files.json`.* Claude citește pagina înainte de publicare, o publică (pagina ca `index.html`, fișierele hărții pe căile din listă) și furnizează linkul. Artefactul este inițial privat; distribuirea prin link se activează de proprietar.
4. Publicați fiecare versiune nouă **la aceeași adresă** (solicitați actualizarea artefactului existent), pentru ca linkurile transmise să rămână valabile. Înregistrați adresa în jurnalul orașului.

Înainte de distribuire verificați absența informațiilor confidențiale: replica include parametrii din Master și denumirile măsurilor. Oricine are linkul vede întregul conținut.

Aceeași pagină funcționează și în afara Claude, pe orice server static: copiați alături directorul `karta\`. Dacă instrumentul de publicare adaugă automat structura HTML și cere numai conținutul, construiți cu `--bez-kostura`.

---

## F. Întreținere

| Când | Ce trebuie făcut |
|---|---|
| **Revizuire Master** | Verificați `ULAZI_MOTORA.md` (rândurile inserate deplasează referințele!) → repetați C-4 până la C-7 → reconstruiți replica. |
| **Modificarea măsurilor sau scenariului țintă** | Decizie în jurnal → modificarea definiției → C-4 până la C-7. |
| **Straturi GIS noi sau modificate** | D-1 (`karta_osnovna.py`); dacă s-au modificat locațiile, traseele sau zonele, și D-2 (`izgradi_kartu.py` — repetă numai construirea hărții) → reconstruiți replica. |
| **Versiune nouă de cod** | `git pull` în repository. Dacă versiunea motorului s-a modificat (mesajele construcției), repetați C-4 până la C-7. |
| **Îmbunătățirea nucleului** | Ramură sau pull request către repository; modificarea regulilor trebuie aplicată în toate cele trei implementări și trece verificările. |

Nu păstrați modificările de cod numai local: fie le propuneți repository-ului, fie nu le realizați — altfel următorul `git pull` poate produce conflicte.

---

## G. Erori frecvente

| Simptom | Cauză și soluție |
|---|---|
| `Postavi.cmd`: „Python 3.12 ili noviji nije pronađen” | Python nu este instalat sau nu se află în PATH (ori apare scurtătura Microsoft Store). Instalați de pe python.org cu „Add python.exe to PATH” și deschideți o fereastră nouă. |
| `Postavi.cmd` se oprește la instalarea pachetelor | Lipsește internetul sau firewall-ul restricționează accesul; executați manual `.venv\Scripts\python -m pip install -r requirements.txt` și citiți mesajul. |
| Scriptul afișează „oznaka POPUNI ostala je u …” | Definiția nu este completată integral. |
| „Master je otvoren u Excelu” | Închideți Master-ul (sau `izgradi.py --bez-kopiranja` pe copii existente). |
| Construire: `greške u ćelijama` mai mare de 0 | Formulă care indică foaie inexistentă sau celulă goală; mesajul arată foaia, rândul și coloana. |
| `#N/A` în rândul livrării sau răcirii | Anul de bază al traiectoriilor de control este ulterior lui 2026 sau coloanele anilor de referință sunt definite greșit. |
| Control: abatere a livrării în anii intermediari | Traiectoria de referință în primul an de control nu este egală cu livrarea de bază. |
| Excel afișează „Can't Save Your Changes” sau scriptul așteaptă | Master-ul este deschis din director sincronizat. Rulați scripturile doar pe copia din `C:\pgh-rad`. |
| Aplicație: „Master nema ugrađen motor ove verzije” | Lipsește `DB_meta`; motor absent sau în versiune veche; construiți-l (C-4). |
| Aplicație: „Nema parametara grada” | Nu ați indicat `--master` sau directorul care conține `params_lokalno.json`. |
| „Upiši u Master” refuză înscrierea | Master-ul este deschis în Excel; închideți și repetați. |
| Concordanța nu este `U REDU` | Parametrii provin din altă versiune a Master-ului — repetați exportul (`dump_engine.py`); dacă abaterea persistă, raportați eroare a nucleului. |
| Harta este goală | Directorul de date nu conține `mapdata_lokalno.json` (D-1). |
| Zonele sunt desenate, dar nu se racordează | Lipsește energia termică a zonelor: `SUCELJE['zone']` în definiție sau atributul `toplina_gwh`; denumirile zonelor trebuie să coincidă în ambele. |
| `karta_osnovna.py`: avertisment de cod | Atributul `mjera` nu corespunde codului măsurii din definiție; corectați stratul sau definiția. |
| `izgradi_kartu.py` se oprește cu „Nedostaje: georef_….json” | Normal la prima rulare: georeferențiați (`docs/KARTA.md`, 2.2), apoi repetați. |
| `izgradi_kartu.py`: „u radnoj mapi nedostaje … slika maski” | În directorul de lucru s-a copiat numai `<LIST>.pkl`, fără imaginile asociate planșei. Reluați extragerea cu aceeași comandă și `--od slojevi --listovi <LIST>`. |
| Instalarea pachetelor GIS încearcă compilarea din surse | Folosiți întotdeauna `--only-binary=:all:`; `fiona` nu este necesar. |
| Diacriticele č, ć, ž nu se afișează sau apare `UnicodeEncodeError` | Setați `$env:PYTHONIOENCODING = "utf-8"` înainte de scripturi. |
| Excel ascuns rămas în Task Manager | După închiderea aplicației sau scriptului, instanța ascunsă de Excel poate rămâne până la circa un minut (măsurat 3–60 s), apoi dispare singură. Nu opriți Excel fără verificare — printre procese se poate afla documentul dumneavoastră deschis. |

*Traducere a ghidului în limba croată. Comenzile originale, cheile de configurare, căile fișierelor și mesajele de consolă în croată au fost păstrate. Localizarea nu echivalează cu testarea tabloului, a platformei sau a compatibilității GIS pentru România.*

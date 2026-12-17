# Tablou de bord pentru scenariile planului de încălzire și răcire — șablon neutru

[Hrvatski](README.md) | [English](README.en.md) | Română

Instrument pentru realizarea unui **tablou de bord al scenariilor planului de încălzire și răcire (PGH)** pentru orice oraș. Cursoarele permit modificarea ratei renovării energetice, extinderii sistemului centralizat de alimentare cu energie termică (SACET) și implementării măsurilor; tabloul de bord afișează imediat acoperirea necesarului din surse regenerabile, ponderea SRE în SACET, LCOH la nivel de sistem, puterea, investițiile pe responsabili și harta.

Trei componente:

1. **Motor de calcul în registrul Master al orașului** — foi `DB_*` cu formule care doar citesc foile existente din Master. Calculele sunt efectuate de Excel, nu de o copie a logicii.
2. **Aplicație web locală** — interfață în browser care controlează Excel în fundal; funcționează pe laptop, inclusiv fără internet.
3. **Replică publicabilă** — pagină independentă cu replica JS a motorului (verificată ca fiind echivalentă cu Excel), care poate fi distribuită prin link, de exemplu ca artefact Claude.

**În repository există numai cod, șabloane, instrucțiuni și un exemplu demonstrativ fictiv. Nu există date ale vreunui oraș real.** Tot ce este specific orașului (măsuri, referințe la Master, scenariu țintă, texte, hartă) se păstrează în directorul datelor orașului, în afara repository-ului. Nucleul citește aceste date din definiția orașului.

## Pornire rapidă — trei pași

Sunt necesare Windows, Microsoft Excel (desktop), Python 3.12 sau o versiune ulterioară, Git și Claude Code.

1. Clonați repository-ul în afara OneDrive:

   ```powershell
   git clone https://github.com/ivanprzulj-max/Plan_G-H_Dashboard.git C:\repos\Plan_G-H_Dashboard
   ```

2. Dublu clic pe `Postavi.cmd`. Scriptul creează mediul Python, instalează pachetele și execută întregul flux pentru orașul fictiv „Demograd” (Master, construire motor, verificări, parametri). Trebuie să afișeze șase bife și mesajul „Sve radi” (Totul funcționează), apoi oferă acces la demo: `http://127.0.0.1:8765/`.
3. Deschideți directorul repository-ului în Claude Code și introduceți `/pgh-dashboard <grad>`. Claude vă conduce prin decizii, definirea orașului, construirea motorului pe o copie a Master-ului, cartografiere și publicarea replicii, conform `CLAUDE.md`.

Procedura manuală, pas cu pas: [ghidul în limba română](docs/ro/UPUTA.md) ([original](UPUTA.md)). Păstrați repository-ul și directoarele de lucru în afara OneDrive.

## Ce oferă șablonul și ce trebuie să furnizați

| Șablonul — comun tuturor orașelor | Datele orașului — păstrate în afara repository-ului |
|---|---|
| Motor de calcul: selecția surselor după LCOH, bilanț anual până în 2050, putere, investiții pe responsabili, subvenții | **Registrul Master al orașului** cu măsuri, potențiale, costuri și scenariul țintă |
| Interfață: cursoare, scenarii rapide, salvare și comparare, grafice, verificare permanentă față de plan | **Deciziile coordonatorului planului:** măsuri și rolurile acestora, scenariu țintă, ipoteze |
| Harta extinderii SACET: zonele sunt conectate pe măsură ce crește energia livrată; traseele și locațiile se activează odată cu măsurile; investiții în rețea | **Straturi GIS ale orașului:** rețea termică, locațiile și traseele măsurilor, zone de extindere (rezultatul analizei spațiale) |
| Straturi ale planurilor urbanistice, niveluri de restricții și suprapuneri cu măsurile | **PDF-urile planurilor de amenajare** cu straturile păstrate și catalogul straturilor cu nivelurile aferente |
| Verificări: Excel = calcul Python independent = replică JS; restul Master-ului rămâne intact | — |
| Replică publicabilă (artefact), cu aceeași hartă și aceleași valori | Decizia privind datele care pot fi distribuite |

## Pentru orașul dumneavoastră — patru comenzi

Restul constă în decizii și completarea a două fișiere ale orașului (`definicija_grada.py`, `karta_grada.py`), cu asistența Claude Code. Procedura cu etape de aprobare este descrisă în [ghidul original](UPUTA.md).

| Etapă | Comandă | Rezultat |
|---|---|---|
| Pregătire | `python skripte\novi_grad.py "<Grad>" --podaci <mapa podataka> --master <Master>` | Director de date cu șabloane, director de lucru, lansator personal |
| Motor | `python skripte\izgradi.py --podaci <mapa podataka> --master <Master>` | Motor pe o **copie** a Master-ului, trei verificări, parametri pentru interfață |
| Harta extinderii | `python skripte\karta_osnovna.py <mapa podataka> --grad <karta_grada.py>` | Hartă de bază din straturile GIS ale orașului |
| Planuri urbanistice | `python skripte\karta_pp\izgradi_kartu.py <radna mapa> <mapa podataka> --grad <karta_grada.py>` | Straturile planurilor, restricții, suprapunere cu măsurile |

Introducerea motorului în Master-ul oficial și publicarea replicii au loc numai după aprobarea explicită a coordonatorului planului.

## Conținut

| Cale | Rol |
|---|---|
| `Postavi.cmd` | Configurare o singură dată pe calculator și test pe orașul demo |
| `UPUTA.md` | Instrucțiuni pas cu pas |
| `CLAUDE.md`, `.claude/skills/pgh-dashboard/` | Reguli de lucru și comanda `/pgh-dashboard` pentru Claude Code |
| `docs/KAKO_RADI.md` | Descriere tehnică: reguli ale motorului, chei, aplicație, verificări, capcane |
| `docs/DEFINICIJA_GRADA.md` | Referință pentru toate câmpurile definiției orașului |
| `docs/KARTA.md` | Hartă: reguli de afișare a extinderii, straturi de intrare, fluxul planurilor urbanistice, conectare la serverul GIS |
| `predlozak/` | Șabloane pentru directorul de date al orașului: definiție, modul de hartă, setări GIS, jurnal, lansator personal |
| `demo/` | Oraș fictiv: definiție, generator Master, hartă schematică |
| `skripte/` | Pregătirea orașului, construirea și verificarea motorului, exportul parametrilor, harta de bază, fluxul hărții urbanistice |
| `app/` | Aplicație locală (server, punte către Excel, interfață) |
| `prototip/build_artifact.py` | Construirea replicii publicabile |
| `LICENCE` | Licența EUPL-1.2 (text oficial în engleză) |

## Ce a fost verificat și ce nu

Situația declarată de autorii originali la publicarea șablonului (motor v4.0):

| Verificare | Rezultat |
|---|---|
| Nucleu față de motorul anterior pentru un singur oraș (același Master și aceleași intrări) | 61 scenarii, 202 825 valori, diferență maximă 5,7 × 10⁻¹⁴ |
| Excel față de calculul Python independent — oraș real (16 măsuri) | 110 scenarii, 371 250 valori, diferență maximă 1,4 × 10⁻¹² |
| Excel față de calculul Python independent — demo (9 măsuri, altă structură) | 87 scenarii, 210 975 valori, diferență maximă 2,8 × 10⁻¹³ |
| Replica JS față de Excel — oraș real / demo | 73 700 / 50 400 valori, diferență maximă 1,1 × 10⁻¹³ / 2,8 × 10⁻¹⁴ |
| Aplicație în browser (mod Excel, fără Excel, replică publicabilă) | Verificată pe ambele exemple |
| Configurare și construire printr-o comandă (`Postavi.cmd`, `skripte/izgradi.py`, `skripte/novi_grad.py`) | Export curat și mediu Python gol: scriptul creează mediul, descarcă pachetele (pywin32 312, openpyxl 3.1.5; circa 7 MB) și trece toate șase verificările demo în circa 1,5 minute (reluare: 15 secunde). Aplicația calculează prin Excel și confirmă concordanța. **Pachetele pentru harta planurilor urbanistice (`requirements-karta.txt`) nu au fost descărcate într-un mediu gol**; fluxul a fost testat cu pachete deja instalate, în versiunile din acel fișier. |
| Harta de bază din straturi GIS (`skripte/karta_osnovna.py`) | Oraș real: locații identice cu harta existentă, trasee în limita a 5 m, 99% din rețea în limita a 10 m, zone concordante (cu excepția unui strat revizuit între timp). |
| Harta extinderii în browser (aplicație cu Excel și replică) | În ambele exemple, zonele se conectează în ordine pe măsură ce livrarea crește; zonele condiționate numai când este activată măsura; traseele și locațiile urmăresc măsurile; investiția în rețea corespunde motorului. Valabil și când zonele provin din atributele stratului. |
| Fluxul hărții planurilor urbanistice printr-o comandă (`skripte/karta_pp/izgradi_kartu.py`) | De la PDF la hartă, oraș real (10 planșe, 163 straturi, aproximativ 14 minute); georeferențiere recalculată cu instrumentele șablonului (`georef_mreze.py`, `sloj_u_referencu.py`), geometrie, suprafețe pe niveluri, intersecții și fundaluri identice cu implementarea inițială. |
| Conectare la server GIS | Compoziția hărții din straturi reale verificată; **autentificarea la server după restructurare nu a fost retestată**. |

Motorul realizează un bilanț anual cu selecția surselor în funcție de LCOH. Este un instrument de comparație a scenariilor și de dialog cu părțile interesate, nu un substitut pentru modelul orar al sistemului sau pentru calculele din plan; de aceea, comparația cu scenariul țintă al planului este permanent vizibilă.

## Reguli aplicabile tuturor

- Datele orașului nu intră în repository. Verificați `git status` înainte de fiecare `git add`.
- Modificați Master-ul oficial numai cu aprobarea explicită a coordonatorului planului, în modul descris în ghid.
- Nu inventați valori, reglementări sau surse; fiecare parametru este o formulă către Master sau o ipoteză marcată `[P]`.
- Parolele și cheile nu se introduc în cod, fișiere sau conversații, ci numai în Windows Credential Manager.

## Contribuții

Trimiteți îmbunătățirile nucleului (roluri noi ale măsurilor, corectarea regulilor, interfață) prin pull request sau conveniți-le cu proprietarul repository-ului. O modificare a regulilor de calcul se aplică tuturor celor trei implementări (`build_engine.py`, `test_engine.py`, `app.js`) și trebuie să treacă verificările din `docs/KAKO_RADI.md`, secțiunea 6.

## Licența

```
Copyright © 2026 REGEA — Regionalna energetsko-klimatska agencija Sjeverozapadne Hrvatske
Licensed under the EUPL
```

Codul, șabloanele și documentația sunt disponibile sub **Licența publică a Uniunii Europene, versiunea 1.2 (EUPL-1.2)**. Textul integral în engleză este în [LICENCE](LICENCE); textele cu aceeași valoare în croată și celelalte limbi oficiale UE sunt în anexa la Decizia de punere în aplicare (UE) 2017/863 a Comisiei: <https://eur-lex.europa.eu/legal-content/RO/TXT/?uri=CELEX:32017D0863>.

Pe scurt: instrumentul poate fi utilizat, modificat și distribuit. Distribuirea versiunilor originale sau modificate se face sub aceeași licență (sau una desemnată compatibilă de EUPL), cu codul sursă și menținerea notificărilor privind drepturile de autor și licența. Instrumentul este oferit „ca atare”, fără garanții. Textul licenței prevalează asupra rezumatului.

Licența se aplică conținutului repository-ului. Datele orașelor (registre Master, parametri, hărți, replici) nu sunt incluse.

Chart.js 4.4.1 în `app/static/vendor/` reprezintă o lucrare a unor terți, sub licență MIT (vezi `IZVOR.txt`).

*Traducere a documentului original în croată. Rezultatele verificărilor sunt cele raportate de autori; nu au fost repetate independent pentru această traducere.*


[Stadiul localizării și limite](LOCALIZATION.md) · [RO–EN–HR glossary](docs/GLOSSARY.md).

**Documentație tehnică v0.2:** [Index RO](docs/ro/technical/INDEX.md) · [Localizare / Localisation](LOCALIZATION.md)

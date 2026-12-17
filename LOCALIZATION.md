# Localizare / Localisation — RO + EN, v0.2

**Repository original / Upstream:** https://github.com/ivanprzulj-max/Plan_G-H_Dashboard

**Data / Date:** 17.12.2026

## Acces / Access

- [README în română](README.ro.md) · [English README](README.en.md) · [Original README](README.md)
- [Index tehnic RO](docs/ro/technical/INDEX.md) · [Technical index EN](docs/en/technical/INDEX.md)
- [Glosar / Glossary RO–EN–HR](docs/GLOSSARY.md)
- [Inventar complet / Complete inventory (CSV)](docs/LOCALIZATION_INVENTORY.csv)
- [Raport de verificare / QA report](docs/LOCALIZATION_QA.md)

## Ce include versiunea / Release scope

- Etapa 1: documentația de utilizare. / Phase 1: user documentation.
- Etapa 2: 6 documente tehnice sursă, inclusiv 1 definiții Skills, instrucțiuni CLAUDE, referințe și șabloane Markdown. / Phase 2: 6 technical source documents, including 1 skill definitions, CLAUDE instructions, references and Markdown templates.
- Acoperire: 9/9 fișiere Markdown originale, fiecare disponibil în RO și EN. Documentele deja în limba engleză sunt păstrate ca versiuni EN acolo unde nu este necesară traducerea. / Coverage: 9/9 original Markdown files, each available in RO and EN. Already-English documents are retained as EN versions where translation is unnecessary.

## Integritate / Integrity

Toate cele 54 fișiere originale, inclusiv licențele, scripturile și configurațiile active, rămân identice byte cu byte. Traducerile tehnice sunt păstrate separat în `docs/ro/technical/` și `docs/en/technical/`. Denumirile `*.reference.md` marchează definițiile de referință, nu fișiere active. / All 54 original files, including licences, scripts and active configurations, remain byte-for-byte identical. Technical translations are stored separately under `docs/ro/technical/` and `docs/en/technical/`. The `*.reference.md` names mark reference definitions, not active files.

Comenzile, blocurile de cod, căile, nomenclatoarele și identificatorii tehnici originali sunt păstrați. Exemplele executabile și unele texte de prompt din blocurile de cod nu au fost traduse. / Original commands, code blocks, paths, controlled values and technical identifiers are retained. Executable examples and some prompt text inside code blocks remain untranslated.

## Limite și etapa următoare / Limitations and next phase

Nu s-au executat scripturile proiectului și nu s-au validat afirmațiile legislative sau calculele din documentația sursă. Nu s-au localizat textele aplicației, codul și datele/șabloanele non-Markdown ale proiectului (cu excepția manualului Word deja localizat, dacă este prezent). Nu s-au adaptat cerințele croate la România și nu s-au portat agenții/Skills pentru ChatGPT/Codex. Adaptarea la TALA și București trebuie realizată separat, cu validare tehnică și juridică. / Project scripts were not executed and original legal assertions and calculations were not validated. UI strings, code, project data and non-Markdown templates have not been localised (except the already localised Word user guide, where present). Croatian requirements have not been adapted to Romania, nor have agents/skills been ported to ChatGPT/Codex. Adaptation for TALA and Bucharest should be undertaken separately, with technical and legal validation.

## Import în GitHub / GitHub import

Clonați fork-ul dumneavoastră. Creați o ramură nouă, de exemplu `localization-ro-en`. Dezarhivați ZIP-ul separat; copiați conținutul directorului în copia locală a fork-ului, fără a înlocui directorul ascuns `.git`. Verificați cu GitHub Desktop sau `git status` modificările; față de sursa originală trebuie să apară doar fișiere noi. Dacă actualizați o ramură v0.1, unele fișiere de localizare vor apărea modificate. Faceți commit și push pe ramura nouă. Nu încărcați date de oraș, parole ori registre Master. / Clone your fork. Create a separate branch, for example `localization-ro-en`. Extract the ZIP separately and copy the directory contents into your fork's local working copy without replacing `.git`. Inspect the changes in GitHub Desktop or with `git status`; compared with the upstream source, only added files should be present. When upgrading a v0.1 branch, some localisation files will show as modified. Commit and push to the new branch. Do not upload city data, credentials or Master workbooks.

**Copyright original:** REGEA (2026). See original [LICENCE](LICENCE) and third-party notices. Translations are identified as localisation additions and distributed with the original project.

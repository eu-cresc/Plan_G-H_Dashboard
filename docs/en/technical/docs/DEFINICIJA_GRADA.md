# City definition — field reference

The city definition is the Python module `definicija_grada.py` in the **city data folder** (outside the repository). From it,
`skripte/build_engine.py` builds the engine in the Master workbook; the application and the other scripts then read everything
from the Master workbook. The template is `predlozak/definicija_grada.py`, and the working example with fictitious data is
`demo/definicija_grada.py`.

The path is supplied to the scripts using the option `--definicija <datoteka>`, the variable `PGH_DEFINICIJA`, or is taken as
`<PGH_PODACI>/definicija_grada.py`.

## 1. How values are written

| Format | Meaning |
|---|---|
| `'=NazivLista!C12'` | a formula referencing a Master workbook cell — **the rule for every number** |
| `"='Naziv s razmakom'!C12"` | a worksheet with a space in its name is enclosed in single quotes |
| `12.5` | a directly entered number — only as a dashboard assumption approved by the plan manager |
| `(vrijednost, 'izvor', 'M')` | a triple: value or formula, source description, quality `M` (from the Master workbook / measured), `P` (assumption or estimate), `O` (open issue) |
| `{S:kljuc}` in a formula | cell of the scalar with that key (e.g. `{S:prekidac_godina}`, `{S:hl_snaga}`, key from `DODATNI_SKALARI`) |
| `{PREKIDAC}` in a formula | condition “switch is on” — e.g. `=IF({PREKIDAC},ListA!C7,ListB!H11)` |
| `{polje}` in a measure formula | cell in the same measure row — e.g. `'capex_var': '=Plan!E25-{capex_fiksni}'`, `'strop_faze1': '={maks}/2'` |

The engine colours numbers entered directly in the definition orange when the quality is `P` (scalars) or when the field is
listed in the measure's `'pretpostavke': [...]`. The scripts reject a template containing unfilled `POPUNI` placeholders.

## 2. General fields

| Field | Required | Contents |
|---|---|---|
| `GRAD` | yes | `naziv`, `puni_naziv` (for the header), `oznaka` (lowercase, without spaces; for file names) |
| `MASTER` | no | `list_evidencije` (worksheet to which `--log` adds records), `tko` (person carrying out the operation, entered in the log), `preimenovani_stupci` (new → old column name in `DB_Scenariji` when replacing an older engine) |
| `ULAZI` | yes | default inputs = **target scenario of the Plan**: `naziv`, `r`, `isporuka`, `plin_do` (required), `dinamika`, `el_obracun`, `resurs`, `prekidac`; each as `(vrijednost, 'napomena')` |
| `PREKIDAC` | no | one conditional switch: `naziv`, `godina`, `opis_da`, `opis_ne`; without it, `None` |
| `RESURS` | no | one shared resource: `naziv`, `jedinica`, `cts` and `dec` (identifiers of the measures sharing it), `donja`, `srednja`, `gornja` |
| `PROFIL_OBNOVE` | yes | `naziv`, `kratko` (abbreviation in the interface), `koraci`: `[(godina do uključivo, %/god), …, (None, zadnja)]` (steps: year through which rate applies, inclusive, %/year; last step) |
| `PRAGOVI_UCINKOVITOG_CTS` | no | `[(godina do isključivo, prag %), …, (None, zadnji)]` (year upper limit, exclusive, threshold %; last step); default `[(2040, 50), (2050, 75), (None, 100)]` |
| `SKALARI` | yes | general parameters (section 3) |
| `DODATNI_SKALARI` | no | `(ključ, naziv, vrijednost/formula, jedinica, izvor, kvaliteta)` (key, name, value/formula, unit, source, quality) — for references `{S:ključ}` |
| `NOSITELJI` | yes | classes of investment owners (section 5) |
| `MJERE` | yes | list of measures (section 4) |
| `KONTROLNE_GODINE` | yes | trajectories by reference year (section 6) |
| `KONTROLA`, `KONTROLA_OPIS` | recommended | comparison of the engine with the Master workbook for the target scenario (section 7) |
| `PRESETI` | no | quick scenarios (section 8) |
| `SUCELJE` | recommended | texts and display (section 9) |
| `RIZIK` | no | exploration risk excluded from the total: `mjera`, `naziv`, `tekst` with `{trosak_min}` …, `trosak_min`, `trosak_max`, `gubitak_min`, `gubitak_max` |

## 3. Scalars

All are required except `pv_prinos` (required when there are photovoltaic measures).

| Key | Meaning | Unit |
|---|---|---|
| `q0` | baseline heat demand | GWh |
| `usteda100` | savings achieved when 100% of the stock is renovated | GWh |
| `d0` | baseline heat delivery from the district heating system | GWh |
| `gubici` | heat network losses | proportion |
| `disk` | discount rate | proportion |
| `capex_obnove`, `udio_obnove_ref` | renovation CAPEX at the reference share of the stock, and that share | million EUR, % |
| `udio_javnih` | share of public buildings in renovation CAPEX | proportion |
| `trosak_plina` | gas cost per MWh of heat | €/MWh |
| `snaga_rezerve`, `trosak_rezerve_kw` | reserve boilers and cost of retaining capacity | MW, €/kW·god (year) |
| `mreza_capex` | network expansion CAPEX from `d_ref0` to `d_ref1` | million EUR |
| `d_ref0`, `d_ref1` | reference heat delivery in the first reference year and in 2050 | GWh |
| `jed_mreze_iznad` | unit network cost above reference heat delivery (often an assumption `[P]`) | million EUR/GWh |
| `vrh_po_gwh` | peak load per GWh of production | MW/GWh |
| `pv_prinos` | specific photovoltaic yield | GWh/MWp |

The engine itself derives the renovation CAPEX per percentage point, annual reserve cost, unit network cost up to reference
heat delivery, average renovation profile rate, selected resource limit and switch status.

## 4. Measures

Common fields: `oznaka` (unique, e.g. `C1`, `M2.1`), `naziv`, `kratko` (name in the interface), `uloga`,
`nacin` and `udio` (defaults in the target scenario), `jedinica` (text accompanying the potential), `opis` (short
description in the interface), `upozorenje` (message when the measure is active), `boja` (CSS variable, e.g. `'--s2'`;
otherwise assigned automatically), `napomena_ulaza`, `napomena_motora` (notes in the Master workbook), `pretpostavke`
(list of fields that are assumptions `[P]`).

Fields in the measures table (columns E–S of sheet `DB_Motor`): `lcoh` (E), `maks` (F), `jedinica` (G), `od_godine` (H),
`strop_faze1` (I), `faza2_od` (J), `capex_fiksni` (K), `capex_var` (L), `capex_kw` (M), `opex_kw` (N), `srmc` (O),
`vijek` (P), `sati` (Q), `zimski_faktor` (R), `spf` (S). Column V is CRF (derived from `vijek` and the discount rate,
or field `crf`).

| Role | Quantity | Required fields | Specific features |
|---|---|---|---|
| `cts` — district heating source | 1 or more | `lcoh`, `maks`, `od_godine`, `sati`, `vijek` (or `crf`) | `nositelj`: `operator` / `drugi` / `komunalno`; `capex_fiksni` + `capex_var` (at full potential); `strop_faze1` and `faza2_od` for two phases; `zimski_faktor` (default 1); `dizalica_topline` + `spf`; `spf_moze_biti_nula`; `pomocna_el` (proportion of heat); `uvjet_prekidac` |
| `dec` — decentralised source | 0 or more | `lcoh`, `maks`, `capex_kw`, `sati` | `dizalica_topline` + `spf`; phased in linearly until 2050. |
| `spremnik` | at most 1 | `maks`, `od_godine`, `capex_var`, `vijek`, `snaga_pri_punom` | `strop_faze1`, `faza2_od` for two phases; not firm capacity |
| `el_kotao` | at most 1 | `maks` (MW), `od_godine`, `capex_fiksni`, `vijek`, `sati`, `spf`, `prihod`, `prihod_od` | heat is not RES; requires heat storage to be enabled (if present); `udio` = planned heat |
| `hladjenje` | at most 1 | `maks`, `capex_kw`, `spf` (SEER), `snaga_pri_punom` | outside the heating balance |
| `pv_zgrade` | at most 1 | `maks` (MWp), `od_godine`, `capex_kw` | phased in linearly until 2050. |
| `pv_elektrana` | at most 1 | `maks` (MWp), `od_godine`, `capex_fiksni` | `nositelj` as with `cts` |
| `el_grijanje` | at most 1 | `maks` (remaining in 2050) | only calculated under “low-carbon” (`niskougljično`) accounting; requires the `el_grijanje` series in the reference years |
| `industrija` | at most 1 | `maks`, `od_godine`, `capex_var`, `sati`, `omjer_el` | outside the balance of the district heating system and buildings; requires the investment owner class `industrija` |

Modes: `auto` (enters in LCOH order up to the share), `fiks` (specified level, only `cts` and `dec`), `isklj`.

**If the Plan contains a measure that does not fit any role**, do not force it into one: record it as an open issue and
agree on an extension of the core (a new role is added to all three rule implementations — see `docs/KAKO_RADI.md`,
section 4).

## 5. Investment owners

The classes are fixed; the city supplies their names. Required: `grad`, `operator`, `privatno_zgrade`, `privatno_oie`.

| Class | Responsibilities |
|---|---|
| `grad` | renovation of public buildings |
| `operator` | district heating sources (default), heat storage, electric boiler, solar power plant and network |
| `drugi` | district heating sources of another investment owner (`'nositelj': 'drugi'`) |
| `komunalno` | sources of the municipal utility company (`'nositelj': 'komunalno'`) |
| `privatno_zgrade` | renovation of private buildings |
| `privatno_oie` | decentralised sources, cooling and photovoltaics on buildings |
| `industrija` | the measure with the role `industrija` |

Fields: `kljuc`, `naziv`, `kratko`, `potpora` (intensity 0–1; `None` = not in the subsidies layer), `napomena`.

## 6. Reference years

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

The example above is unchanged: `stupci` defines Master workbook columns for scenario reference years; `{s}` in the formulas
is replaced by the column letter; `isporuka` is the reference heat delivery trajectory; `el_grijanje` is only included with
the `el_grijanje` role.

Between reference years, the engine interpolates linearly. The reference heat delivery trajectory gives the **shape** of
network expansion; its value in the first reference year should equal the baseline heat delivery (`d0`).

## 7. Control

Each row: `naziv`, `motor` (expression with `{ključ:godina}`, e.g. `'{c_op:2050}+{c_dn:2050}'`), `master` (formula referencing
the target scenario value in the Master workbook), `tolerancija`, `izvor`. The special type `'vrsta': 'udio_obnove'` compares
the share of the stock renovated in all reference years (`godine`, `vrijednosti` with `{s}`).

Select indicators that the Master workbook reports for the target scenario: demand and heat delivery in 2050, investment,
production from the main sources. Differences that result from the method (annual balance versus hourly or daily model)
remain visible and are explained in the city's logbook — the tolerance is not widened simply so the control “passes”.

## 8. Quick scenarios

```python
PRESETI = [
    {'kljuc': 'CILJ', 'naziv': 'Ciljni scenarij', 'zadani': True},                       # = ULAZI i zadani načini mjera
    {'kljuc': 'REF', 'naziv': 'Bez mjera', 'r': 0, 'd': '=List!C7', 'plin': 2050,
     'ostale': ('isklj', 100), 'mjere': {'E1': ('auto', 100)}},
    {'kljuc': 'X', 'naziv': 'Varijanta', 'mjere': {'D2': ('fiks', 100)}},                # mijenja samo navedeno
]
```

The example above is unchanged: `CILJ` uses `ULAZI` and the default measure modes; `X` changes only what is specified.

Scalar fields: `r`, `prof`, `d`, `res`, `plin`, `el`, `prek`; an omitted field does not change the current value.
Measures not mentioned in the scenario use `ostale` or, if absent, the default from `MJERE`. Values may be formulas referencing
the Master workbook — Excel calculates them.

## 9. Interface

| Field | Contents |
|---|---|
| `isporuka_max` | upper limit of the heat delivery slider (GWh) — plan manager's decision; if omitted or smaller, 1.5 × baseline heat delivery is used |
| `naslov` | page title |
| `oznake_r`, `oznake_isporuke` | slider labels: `[(vrijednost, 'tekst')]` (value, text) |
| `plin_godine` | available years for fossil gas used to cover peak demand: `[(godina, 'tekst')]` (year, text) |
| `plin_naziv`, `rezerva_naziv` | names in the dispatch order chart and capacity indicator tile |
| `graf_cts`, `graf_dec` | order of series in charts (list of identifiers) |
| `zone` | expansion zones on the map, **in the order in which they are connected** as heat delivery increases: `[{'id': naziv zone kao u karti, 'g': indikativna toplina GWh, 'uvjet': oznaka mjere ili None}]` (zone name as on map, indicative heat GWh, measure identifier or None). A zone with `uvjet` is reached only when that measure is engaged. If this field is not specified, the zones from the map that carry heat demand are used (layer attribute `toplina_gwh`). Display rules: `docs/KARTA.md`, 1.1 |
| `plocice` | additional indicator tiles: `[{'naziv', 'zbroj': [ključevi bloka], 'jedinica', 'opis': 'tekst s {ključ}'}]` (name, sum of block keys, unit, description with key) |
| `potpore_napomena`, `kontrola_naslov`, `karta_opis`, `izvori` | texts |

The interface layout, colours and charts are shared by all cities and are not changed by the definition.

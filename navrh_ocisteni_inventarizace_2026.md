# Návrh postupu očištění, komparace a slinkování inventarizace (Bakaláři)

Datum analýzy: 14. 12. 2026  
Zdrojová složka: `/root/invent25`

---

## 1. Audit zdrojů a klíčové nálezy

### A. Jaké zdroje máme k dispozici

| Role | Soubor | Zjištění |
|---|---|---|
| **Účetní základ (Bakaláři)** | `Inventarizace/2024/INVENTAR_Baklari.csv` | **15 664 řádků** (9 959 aktivních, 5 705 vyřazených s `DATUM_ODP_` do r. 2024). **Použít CSV, ne XLSX!** V `INVENTAR_Baklari_2024.xlsx` Excel poškodil čísla místností (např. `3/5`, `2/3` přepsal na data `2024-02-03` / `45476`). |
| **Pracovní IT evidence** | `Inventarizace/Inventory_Merged_2025_final.xlsx` vs. `Inventarizace/2026/Inventory_Merged_2026_final.xlsx` | Oba mají **957 položek** a liší se jen v **5 řádcích** (`Š-5307` má v `2025_final` `VYRAD=2026`, v `2026_final` prázdné; v `2026_final` přibyly poznámky `Elen`, `FraK`, `Eliasova`). **350 řádků nemá vyplněnou místnost.** |
| **Výpis IVT 2026** | `2026/Inventarizace_pc_2026.md` | **404 položek** (k 11. 11. 2026), **výhradně řada `UP-`** (sbírka `IVT`). Chybí zde řada `Š-` (školní majetek – v Bakalářích pod sbírkou `B`). Obsahuje **57 položek, které v `Merged` vůbec nejsou** (vč. nákupů z konce 2025: `UP-7611–7617`, `UP-7790–7802`). |
| **Fyzický nález 2026** | `2026/rws_2026.md` (19 pol.) a `2026/sken_inventar_notasy.md` (35 pol.) | Obsahují reálné přesuny do `1/27` / k novým uživatelům, 8 položek bez inv. čísla a drobné OCR/rukopisné odchylky (např. `Brygová` vs. `Grygová`). |
| **Osobní karty a výpůjčky** | `Inventarizace/2025/Inventarizace - mobilní zařízení - 2025.xlsx`, `Inventarizace/ostatni/RWS - zapujčeno.xlsx` | 69 záznamů u 24 osob (z toho 36 s chybějícím/nestandardním formátem IČ, např. `DDHM UP-5917`, `5087`). |
| **Protokoly o vyřazení (2020–2026)** | `.docx` protokoly v `Inventarizace_2019`, `2020_2021`, `ostatni`, `2025`, dále `Inventarizace/2025/Odpisy PC_2025.xlsx` a listy `Vyradit_2022–2024` v `Inventarizace/2025/Inventarizace -2025-12 - IT.xlsx` | Celkem **217 unikátních inv. čísel** napříč protokoly. `Odpisy PC_2025.xlsx` a `2026 - Seznam HW - protokol, tech. posouzení.docx` (ze 6. 1. 2026) obsahují **totožných 46 položek** (37 `Š-`, 9 `UP-`). Žádná z těch 9 `UP-` už není v `Inventarizace_pc_2026.md` → v Bakalářích už tedy proběhl jejich odpis. |

### B. Konkrétní chyby, které je nutné vyřešit

1. **Skryté duplicity způsobené záměnou `Š` vs. `UP` (zásadní nález):**
   - V `Merged` jsou 3 zjevné duplicity (např. `Š-4853` je 2× v `2/7` jako `Myš` i `NTB HP Spectrax360`; `Š-3634 (vyřazeno)` 2× v `1/27`) a **37 čísel se vyskytuje současně jako `Š-xxxx` i `UP-xxxx`**.
   - Porovnáním s `INVENTAR_Baklari.csv` lze přesně oddělit **skutečné duplicity** od **rozdílných věcí se stejným čtyřčíslím**:
     - *Skutečné duplicity (špatný prefix v IT tabulce):* např. `5917`, `5919`, `5920`, `5922` (v Bakalářích jsou `UP-` notebooky Acer, kdežto `Š-5919/5920/5922` jsou truhlíky!), dále `4762/4765` (`Š-` = závěs, `UP-` = PC HP EliteDesk), `4769/4770` (`Š-` = stěrka na okno, `UP-` = monitor/projektor), `5207/5208` (Raspberry Pi), `5807` (repro), `5842` (VR brýle), `4843` (PC Acer).
     - *Legitimně rozdílné IT položky (nesmí se sloučit!):* např. `Š-4772` (PC ProDesk) vs. `UP-4772` (projektor ViewSonic), `Š-3564` (PC Lynx) vs. `UP-3564` (SMART Board), `Š-4176` (repro) vs. `UP-4176` (PC Lynx), `Š-6589` (monitor) vs. `UP-6589` (sluchátka).
2. **„Duchové“ – položky dávno vyřazené, ale stále vedené jako aktivní:**
   - **67 položek** v `Merged` už má v Bakalářích vyplněné `DATUM_ODP_` (vyřazeno 2016–2024), ale v `Merged` mají prázdný `VYRAD` (5 z nich dokonce `Stav=OK`, např. `UP-3362` zlikvidovaný 3. 2. 2020).
   - Jen v učebně **1/25** je ze 117 řádků celkem **43 položek už vyřazených v Bakalářích** (staré PC Lynx a monitory ASUS).
   - Dalších **25 položek** z protokolu `06. 1. 2026` / `Odpisy PC_2025` má v `Merged` stále prázdný `VYRAD` (např. `Š-4654` se `Stav=OK`).
3. **Přímé rozpory (vyřazeno vs. fyzicky nalezeno / stále v Bakalářích):**
   - `Š-4899` (HP EliteDesk 800G2): v `Merged` má `VYRAD=2025` (a v `Poznámka` datum `46144` = 2. 5. 2026, `Změna=FraK`), ale fyzicky byl nalezen v `rws_2026.md`.
   - `UP-5963` vs. `UP-5964` (Apple iPad): `UP-5964` je v protokolu 6. 1. 2026 a už není v `Inventarizace_pc_2026.md`, přesto je v `Merged_2026` aktivní u `Elen`; naopak `UP-5963` má v `Merged` `VYRAD=2025` (a v mobilních zařízeních `vadný`), ale v `Inventarizace_pc_2026.md` je stále aktivní.
   - `UP-4765`, `UP-4628`, `UP-5748`: v `Merged` mají `VYRAD=2025`, ale v `Inventarizace_pc_2026.md` (11. 11. 2026) stále figurují jako aktivní.
   - `UP-5948`: v `sken_inventar_notasy.md` i `Merged` je veden jako notebook (`HP ProBook`), v Bakalářích jde o sdruženou položku `3D tisk.Original Prusa i3 MK3S+/NTB` (nutno evidovat jako součást sady, ne jako duplicitu či chybu).
4. **Podlomená čísla `/2` a rozbité kódy místností:**
   - V `Inventarizace_pc_2026.md` existují položky `3361/2`, `3367/2`, `3368/2`, `3371/2`, `3377/2`, `3461/2` (staré monitory s cenou `0.00 Kč`), jejichž „nové IČ“ je uvedeno bez `/2` (`UP-3361` apod.), což koliduje se zlikvidovaným PC `UP-3361` v Bakalářích.
   - Rozdíly v zápisu místností: `107/None` místo `1/07` (`Š-5316`), `P/19`, `TV/17`, `RWS` v `Změna` místo mapování pod `1/27` (`1/27 – RWS`).

---

## 2. Navrhovaný postup očištění, komparace a slinkování

Celý proces je navržen **skriptovaně (reprodukovatelný Python pipeline)** nad původními soubory beze změny originálů, v 6 navazujících krocích:

### Krok 1: Normalizace klíčů a slovníků (Standardizace)
- **Kanonické inventární číslo (`INV_KEY`):**
  - Sjednotit `S` → `Š`, odstranit `DDHM`/`DHM`, mezery a zdvojené sloupce (`IČ`, `IČ1`, `IČ2`, `Inv. číslo`) do formátu `Š-XXXX` / `UP-XXXX` (se zachováním podlomení `/2`, aby se neslily monitory `/2` s vyřazenými PC).
  - Odstranit poznámky vlepené v IČ (např. `3634 (vyřazeno)` → `Š-3634` + příznak).
- **Kanonické umístění (`LOKACE`):**
  - Jednotný formát `Pavilon/Místnost` (`1/25`, `1/23`, `3/5`, `1/27`, `P/19`, `TV/17`), oprava `107` → `1/07`.
  - Oddělit **`Lokace_evidencni`** (místnost dle Bakalářů/učebny) a **`Podlokace / Drzitel`** (např. `1/27` + podlokace `RWS`, nebo `Osobní karta: Nico Makara`).
- **Slovník osob a iniciál (`mapping_osob.csv`):**
  - Sjednotit iniciály a zkratky ze sloupců `Poznámka` a `Změna` (`NM` → Nico Makara, `Elen`, `FraK`, `OV`, `Z`, `K`, `H`, `DH`, `MS`, `CIAH`, `Brygová` → `Grygová M.`) oproti jmennému seznamu v `Inventarizace - mobilní zařízení - 2025.xlsx` a `sken_inventar_notasy.md`.

### Krok 2: Sestavení registru všech historických vyřazení (Timeline vyřazení)
- Vytvořit jednotnou tabulku `historie_vyrazeni` ze všech zdrojů:
  1. `DATUM_ODP_` a `ZPUS_ODP_` z `INVENTAR_Baklari.csv` (do r. 2024),
  2. všechny `.docx` vyřazovací/likvidační protokoly (2020, 2021, 2021b, 2022, 2023, 2024, Ekologická likvidace 2024, 06. 1. 2026),
  3. listy `Vyradit_2022–2024` a `Odpisy PC_2025.xlsx`,
  4. sloupec `VYRAD` v `Inventory_Merged_2025_final.xlsx` / `2026_final.xlsx` (`≤ 2025` = vyřazeno, `2026` = návrh).
- Každá vyřazená položka dostane **rok vyřazení**, **zdrojový doklad** a kontrolní příznak, zda už zmizela z Bakalářů (`Inventarizace_pc_2026.md` / `INVENTAR_Baklari.csv`).

### Krok 3: Řešení duplicit (Sémantické párování proti Bakalářům)
- **Přímé duplicity** (shodný `INV_KEY`) sloučit se zachováním nejkompletnějších atributů (cena, datum pořízení, SN, aktuální lokace); u konfliktu typu `Š-4853` (Myš vs. NTB) vypsat do reportu k ručnímu potvrzení.
- **Kolize `Š-xxxx` vs. `UP-xxxx` (37 párů):**
  - Automaticky zkontrolovat název a sbírku v `INVENTAR_Baklari.csv` a `Inventarizace_pc_2026.md`:
    - Pokud jeden z prefixů patří v Bakalářích ne-IT věci (truhlík, závěs, učebnice, stěrka), opravit prefix na správný a **sloučit duplicitu do 1 řádku**.
    - Pokud oba prefixy patří různému IT majetku, **ponechat oba jako samostatné položky**.

### Krok 4: Slinkování všech zdrojů do jedné „Master“ tabulky (Priorita pravdy)
Slinkovat přes `INV_KEY` v jasné hierarchii autority:
1. **Účetní identita (název, cena, datum pořízení, sbírka):** `Inventarizace_pc_2026.md` (pro `UP-` k 11. 11. 2026) → `INVENTAR_Baklari.csv` (pro `Š-` a historická data) → `Inventory_Merged_2026_final` + diff z `2025_final` (`Š-5307`).
2. **Technický popis (Typ, Podtyp, SN, původní IT poznámky):** `Inventory_Merged_2026_final.xlsx` + doplnění SN/detailů z `Inventarizace -2025-12 - IT.xlsx`.
3. **Aktuální fyzická lokace a držitel (k 2026):**
   - Priorita 1: fyzický nález 2026 (`rws_2026.md` → lokace `1/27`, štítek `RWS`; `sken_inventar_notasy.md` → lokace/osoba; `Inventarizace_pc_2026.md`).
   - Priorita 2: `Inventarizace - mobilní zařízení - 2025.xlsx` (osobní karty).
   - Priorita 3: `Inventory_Merged_2026_final` / Bakaláři.
   - Při změně místnosti/držitele oproti evidenci automaticky vygenerovat příznak **`ZMENA_LOKACE`** (např. `3/27 Petříčková → 1/27` u `Š-5087`, `2/4 Vojtěšek → 1/27` u `UP-6335`, `1/27 → Pyszková` u `UP-6330`), aby se změny daly rovnou promítnout do Bakalářů.
4. **Kategorizace majetku:** přiřadit oblast (`Výpočetní technika – PC/NTB/Monitory/Tablety`, `AV/Projektory/Tabule`, `Periferie/Drobné`, `3D/Robotika/VR`, `SW/Licence`, `Ostatní`) + filtr na prioritní učebny (`1/25`, `1/23`, `3/5`, `1/27`, ostatní učebny/kabinety, osobní karty).

### Krok 5: Životní cyklus položek a určení kandidátů na vyřazení (2026)
Každá položka dostane jednoznačný **`Stav_2026`**:
- `AKTIVNI_OVERENO_2026` – fyzicky nalezeno v roce 2026.
- `AKTIVNI_OVERENO_2025` – nalezeno v inventuře 2025, v 2026 dosud neověřeno (např. řada `Š-` v učebnách mimo RWS/notasy).
- `AKTIVNI_NEOVERENO` – v účetní evidenci (Bakaláři / `pc_2026`), ale bez fyzického nálezu 2025/2026.
- `VYRAZENO_HISTORICKY` – prokazatelně vyřazeno `≤ 2025` (Bakaláři `DATUM_ODP_` / protokoly 2020–01/2026) → **vyčistit z aktivního seznamu, přesunout do archivu vyřazených**.
- `KONFLIKT` – např. vedeno jako vyřazené, ale fyzicky nalezené (`Š-4899`), nebo `VYRAD=2025`, ale stále v `pc_2026` (`UP-5963`, `UP-4765`, `UP-4628`, `UP-5748`).
- `NAVRH_VYRAZENI_2026` – automaticky navržení kandidáti k posouzení podle pravidel:
  1. explicitně označeno `VYRAD=2026` nebo poznámkou `poškozený`/`vadný` (`UP-7795`, `UP-5963`, `Š-5307`, přeškrtnuté z RWS `Š-3901`, `4412`),
  2. morálně zastaralá technika v aktivní evidenci (např. PC a monitory pořízené `≤ 2016` – v `Merged` je přes 150 položek z let 2004–2016, vč. `PC-LYNX MS` z r. 2014 a `0 Kč` monitorů z let 2007–2009 v `Inventarizace_pc_2026.md`),
  3. dlouhodobě nedohledané položky (nenalezené v 2025 ani 2026, bez místnosti či s `Stav=N`/`?`),
  4. zastaralý SW / drobné periferie po životnosti.

### Krok 6: Výstupy (přehledné soubory pro práci i import do Bakalářů)
1. **`Master_IT_Inventar_2026.xlsx`** (nebo sada CSV + přehledový Excel) s listy:
   - `Aktivni_IT` (očištěný, deduplikovaný seznam, 1 řádek = 1 zařízení, filtrovatelné dle učeben `1/25`, `1/23`, `3/5`, `1/27`, RWS, osobních karet),
   - `Navrh_Vyrazeni_2026` (kandidáti s důvodem, stářím a cenou – podklad pro technický posudek / AWOR),
   - `Vyrazeno_Historie` (kompletní přehled co bylo vyřazeno, kdy a podle jakého protokolu),
   - `Zmeny_a_Presuny_2026` (rozdíly lokací/držitelů pro aktualizaci Bakalářů),
   - `Konflikty_a_K_Overeni` (duplicity ke schválení, `VYRAD` vs. fyzický nález, položky bez inv. čísla z RWS/notasů/2025).
2. **Stručný souhrn po učebnách** (`1/25`, `1/23`, `3/5`, `1/27` vč. `RWS`, ostatní učebny, kabinety, osobní karty).

---

## 3. Otevřené body k potvrzení před spuštěním čištění

1. **Význam `2026/Inventarizace_pc_2026.md`:** V hlavičce je uveden jako tiskový výpis *Seznam prostředků – IVT* z 11. 11. 2026 (404 položek `UP-`, vč. starých programů z r. 2001, monitorů z r. 2007 a PC-LYNX z r. 2014). Byly všech těchto 404 položek skutečně fyzicky odškrtány jako přítomné, nebo jde o aktuální účetní stav sbírky IVT, ze kterého budeme staré/nenalezené kusy teprve vyřazovat?
2. **46 položek z `Odpisy PC_2025.xlsx` / `2026 - Seznam HW - protokol, tech. posouzení.docx` (6. 1. 2026):** Podle absence 9 `UP-` položek v listopadovém výpisu `pc_2026` to vypadá, že těchto 46 kusů už bylo účetně vyřazeno počátkem r. 2026 – zařadit je všechny do **již vyřazených (2025/01-2026)**?
3. **Kritérium stáří pro návrh vyřazení 2026:** Jakou věkovou hranici použít pro automatické označení kandidátů k posouzení na vyřazení (např. výpočetní technika pořízená `≤ 2016`, tedy 10+ let, případně `≤ 2018` u PC/NTB)?
4. **Zkratky / iniciály ve sloupcích `Poznámka` a `Změna`:** Kromě `NM = Nico Makara` a `RWS → 1/27` se v tabulce objevují hlavně `K` (10×), `Z` (8×), `OV` (5×), `H` (3×), `A` (2×), `D` (2×), `FraK`, `DH`, `MS`, `CIAH`, `Elen`, `Daniel`. Které z nich jsou osoby a které jen stavové značky, případně připravit tabulku k doplnění?

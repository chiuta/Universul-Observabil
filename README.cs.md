# Pozorovatelný vesmír — 1D · 2D · 3D

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.2.3 · **Naposledy aktualizováno:** 2026-11-22

**Stav:** stabilní · **Offline:** úplně (jediný soubor; tři aplikace se spouštějí z odkazů)

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Úvodní stránka, která představuje a porovnává tři verze (1D, 2D, 3D) vizualizace pozorovatelného vesmíru.

**Naživo:** https://chiuta.github.io/Universul-Observabil/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Tento soubor HTML je ústřední stránka série „Pozorovatelný vesmír“: neobsahuje samotné vizualizace (má jen malou offline kosmologickou kalkulačku), ale představuje je, porovnává a odkazuje na ně. Tři verze, jak je popisuje stránka:

- 1D (v2.1.9, „Radiální osa“): 112 galaxií na jediné ose, se čtyřmi režimy osy (čas zpětného pohledu, komobilní vzdálenost, rudý posuv z, měřítkový faktor); cca 160 KB.
- 2D (v6.2.8, „Plochá mapa“): 12 kosmických horizontů, adaptivní přiblížení, trvalý odkaz se stavem, kvíz s žebříčkem; cca 550 KB.
- 3D (v2.2.9, „Skutečný prostor“): skutečné souřadnice RA/Dec, kosmologie ΛCDM, volba H₀ (Planck 67.4 oproti SH0ES 73.0), WebGL s Three.js r128; cca 1 MB.

Stránka uvádí katalog aktualizovaný v květnu 2026 a MoM-z14 (z = 14.44, spektroskopicky potvrzeno pomocí JWST; Naidu et al. 2025) jako rekord vzdálenosti **k datu katalogu (květen 2026)**; nezaručujeme, že zůstane rekordem i později. Výše uvedené údaje jsou ty, které stránka deklaruje, a zde nebyly ověřeny.

## Funkce

- „Jak daleko, jak dávno?“: offline kosmologická kalkulačka (z mezi 0 a 20, H₀ = 67.4 Planck nebo 73.0 SH0ES), která udává čas zpětného pohledu, komobilní vzdálenost, stáří vesmíru v okamžiku emise, měřítkový faktor a = 1/(1+z), svítivostní vzdálenost D_L = (1+z)·D_C a úhlovou průměrovou vzdálenost D_A = D_C/(1+z) (D_L a D_A vyplývají z definic; při z = 1: D_L = 22.19 Gly, D_A = 5.55 Gly); plochý model ΛCDM s Ωm = 0.315, záření je zanedbáno (orientační hodnoty; ověřeno nezávislou integrací, např. z = 1 → 7.95 Gyr a 3.40 Gpc při H₀ = 67.4).
- Představení tří verzí s tlačítky „Spustit“ a odkazy na kopie na GitHubu („GitHub mirror“).
- Srovnávací tabulka podle kategorií (vizualizace, kosmologie, UX a export, technické) pro 1D / 2D / 3D.
- Výběr jazyka (RO, EN, FR, IT, ES, PT, DE, HU) v rohu stránky.
- Odkazy na Buy Me a Coffee.

- **Sjednocený prohlížeč 1D · 2D · 3D** (v2.0): katalog 112 objektů z aplikace 1D je zabudován do stránky; vyberte galaxii v kterémkoli ze tří zobrazení (osa zpětného pohledu, mapa RA/vzdálenost, rotující 3D mračno se skutečnými RA/Dec) nebo ze seznamu a v ostatních dvou se zvýrazní, se stejnou kosmologickou kalkulačkou jako v sekci Kalkulačka. Karta porovnává dva modely (Planck 2018, H₀ = 67.4 oproti SH0ES, H₀ = 73.0) a ukazuje rozdíly; kalkulačka má srovnávací režim se stejnou tabulkou. Odkazy na 1D a 2D nesou vybranou galaxii; 3D se otevře bez výběru (aplikace 3D zatím nemá odkaz na galaxii). Trvalý odkaz `#x=<number>`.

## Uživatelská příručka

1. Přečtěte si prezentaci a srovnávací tabulku, abyste si vybrali verzi.
2. Stiskněte „🔭 Launch 3D (recommended)“, „🌐 2D version“ nebo „📡 1D version“; každá se otevře v nové kartě na alexio.tf.
3. Případně použijte odkazy „GITHUB MIRRORS“ 1D / 2D / 3D na kopie na chiuta.github.io.
4. Jazyk změníte tlačítkem EN / RO.

## Soukromí a síť

- V `localStorage` se ukládá pouze zvolený jazyk (`universul-observabil.lang`).
- Stránka neprovádí žádné automatické síťové požadavky (žádné `fetch`, žádné externí skripty ani styly). Odkazy po kliknutí vedou na alexio.tf, chiuta.github.io, Buy Me a Coffee a partnerské stránky uvedené v zápatí (včetně centrulstring.ro).
- Spouštěné verze jsou samostatné aplikace s vlastními zásadami; zde se neanalyzují.

## Lokální spuštění / offline

Stáhněte si `index.html` a otevřete jej v prohlížeči: stránka se zobrazí bez internetu, ale tlačítka spuštění a zrcadla vyžadují připojení, protože směřují na stránky hostované online.

## Velikosti katalogů napříč sérií (2.0.1)

- **Počty.** Hub: 112 záznamů (kopie katalogu 1D, totožná). 1D: 112. 2D: 112 (111 galaxií + horizont CMB; některé texty uvádějí 111). 3D: 118 („přes 115“ v popisech). Čísla se liší, protože katalogy jsou oddělené, nikoli kvůli chybě v počítání.
- **Nesjednoceno.** 3D má vlastní katalog v jiné struktuře (RA v hodinách, jiné názvy a pravopisy), takže jeho názvy se s 1D/2D shodují jen částečně. Sloučení do jednoho společného souboru nebylo provedeno: každá aplikace je jediný offline soubor bez společného kroku sestavení a sloučení by změnilo data ve třech aplikacích bez možnosti je zde ověřit. Označeno pro autora.
- **Konflikt 1D ↔ 2D (vyřešen 2026-10-28; zdroje a vzorce v `docs/DISCREPANTE.md` hubu).** Všech 8 vzdáleností (NGC 1132, IC 310, 3C 48, Abell 370, CL 0024+1654, SDSS J1004+4112, IC 4296, Abell 1689) nyní v obou aplikacích dodržuje jednu konvenci: d = lb = lookback(z), v Mly, plochý ΛCDM Planck 2018 (H₀ = 67.4, Ωm = 0.315), se z potvrzeným alespoň 2 zdroji; 2D převzala hodnoty z 1D (330, 270, 4150, 4200, 4400, 10050, 180, 2330). Rudý posuv Andromedy (M31) je v obou −0.001 (M31 je posunutá k modré, −301 km/s). Označení „Perseus (BCG IC 310)“ se změnilo na „IC 310 (Perseus)“: IC 310 není nejjasnější galaxie kupy (tou je NGC 1275, samostatný záznam).

## Skutečné verze a nesrovnalosti (2.1.0)

- **Popisky karet** („v2.1.0 · 112“, „v6.2.0 · 112“, „v2.1.0 · 118“) už nejsou zastaralé překladové klíče: čísla pocházejí z jedné konstanty (`UO_APPS`), kterou test `tests/versions.test.mjs` kontroluje vůči `application-version` v repozitářích 1D/2D/3D a vůči skutečným počtům záznamů.
- **Kopie katalogu** v hubu je porovnána s 1D (pole `n, ra, dec, d, t, z, lb`): totožná.
- **Nesrovnalosti 1D ↔ 2D** (8 vzdáleností a znaménko z Andromedy) jsou nyní ve vygenerované tabulce `docs/DISCREPANTE.md` (`node tools/compare-catalogs.mjs <1D> <2D> --md docs/DISCREPANTE.md`). **Žádná hodnota nebyla vybrána:** NED/SIMBAD nebyly v relaci dostupné. Tabulka ukazuje také interní aritmetickou kontrolu (hodnoty 1D odpovídají času zpětného pohledu vypočtenému z vlastního z katalogu; hodnoty 2D ne), která **není zdrojem**.
- **Sloučení katalogů do jednoho společného souboru: neprovedeno**; vyžadovalo by to vybrat jednu z protichůdných hodnot.

## Historie / Seznam změn

### 2.1.2 — 2026-10-28
- Kopie v hubu následuje 1D (7 vzdáleností, NGC 1277, „Abell 2744 (Pandora)“); `docs/DISCREPANTE.md` byl znovu vygenerován; `tests/catalog-consistency.test.mjs` rozšířen (zdroje, nezměněné záznamy, audit z > 0.01); karty zobrazují 1D 2.1.2 / 2D 6.2.2 / 3D 2.1.1.


### 2.1.1 — 2026-10-28
- Opravy katalogu: kopie v hubu následuje 1D (označení „IC 310 (Perseus)“); 8 vzdáleností a znaménko z Andromedy jsou vyřešeny se zdroji v `docs/DISCREPANTE.md` (generátor `tools/compare-catalogs.mjs`); nový test `tests/catalog-consistency.test.mjs`; karty zobrazují 1D 2.1.1 / 2D 6.2.1 / 3D 2.1.1.


### 2.1.0 — 2026-10-27
- Popisky se skutečnou verzí, test verzí, `docs/DISCREPANTE.md`.


### 2.0.0 — 2026-10-26
- Sjednocený prohlížeč 1D·2D·3D se synchronním výběrem a porovnáním dvou modelů (Planck ↔ SH0ES), také v kalkulačce.

### 1.2.8 — 2026-10-23
- `prefers-reduced-motion` se nyní respektuje i u animací JavaScriptu (mlhovina, blikání hvězdného pole, částice po kliknutí, efekt psaní, naklánění karet, sledování kurzoru, čítač); dříve se omezovaly pouze animace CSS.
- Kosmická kalkulačka: přijímají se pouze prosté desetinné hodnoty (`0x10`, `1e1`, `0b11` se již nečtou jako čísla).
- Na dotykových obrazovkách (`pointer: coarse`) mají odkazy, výběr jazyka, čipy a karty dotykovou plochu 44 px.

### 1.2.7 — 2026-10-23
- fff-kit 1.2.0: jazyk se nyní ukládá pod `universul-observabil.lang`; starý klíč `uo_lang` se při spuštění automaticky migruje (také po importu staré zálohy .fff.json). Text verze v zápatí nyní sleduje verzi ve všech jazycích.

### 1.2.5 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimální velikost textu; opraveny dotykové plochy/text

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu.

### 1.2.3 — 2026-10-22
- Mobil: text má alespoň 12 px a tlačítka a pole mají na úzkých obrazovkách větší dotykové plochy.

- 1.2.2 — 2026-10-22: Oprava překladu: popis (a název) v panelu transparentnosti nyní sledují jazyk rozhraní.
- 1.2.1 — 2026-10-22: název stránky nyní sleduje jazyk rozhraní (<title> se při změně jazyka aktualizuje).

- 1.1.0 — 2026-10-14: Záloha a označování dat (fff-kit).

- 1.0.0 — 2026-10-12: verze a datum poslední aktualizace se zobrazují v aplikaci
- Kolo 7: kosmologická kalkulačka nyní udává také měřítkový faktor, svítivostní vzdálenost a úhlovou průměrovou vzdálenost (RO/EN); velikost souboru se snížila z ~616 KB na ~461 KB odstraněním 8 nepoužitých deklarací @font-face (Barlow 300/500/300 italic a JetBrains Mono 300), ověřeno porovnáním snímků obrazovky a výpisem vypočtených písem; bez ztráty obsahu.
- Přidána offline kosmologická kalkulačka; odstraněno 2px horizontální přetékání (oddělovací čára); dekorativní plovoucí popisky v záhlaví jsou nyní generovaný obsah (už nezpůsobují kolísání kontrastu v axe-core); CSP: `script-src` založený na hashi SHA-256, bez `'unsafe-inline'`.
- Počet galaxií je nyní konzistentní: 1D a 2D = 112, 3D a celkový katalog = 118 (dříve tabulka uváděla „115+“ a záhlaví 118).
- Přidána viditelná poznámka, že stránka slouží pouze k prezentaci a že spuštění verzí vyžaduje internet.
- Hlavní obsah je v `<main>`, dekorativní prvky jsou skryty před čtečkami obrazovky, srovnávací tabulka a karty už při 360 px nepřesahují obrazovku a kontrast ztlumených popisků byl zvýšen; axe-core: 0 porušení při 1280 a 360 px.
- Rekord MoM-z14 (z = 14.44) zůstává formulován „k datu katalogu (květen 2026)“; při vyhledávání z 11.10.2026 jsme nenašli žádné pozdější spektroskopické potvrzení, které by jej překonalo, ale datované znění bylo záměrně ponecháno. Zdroje zkontrolované 11.10.2026: arXiv 2505.11263 (Naidu et al.).

## Licence

MIT — viz soubor LICENSE

## Audit

Audit: 2026-10-10; kolo 3: 2026-10-11 — rychle zastarávající tvrzení („rekord JWST 2026“) přeformulována na „k datu katalogu (květen 2026)“ se zdrojem; odstraněn odkaz na „Zenodo DOI“ z popisu 3D (aplikace 3D nemá DOI).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Zápatí stránky odkazuje také na Centrul StrING.

## Shrnutí

Jednosouborová úvodní stránka série „Pozorovatelný vesmír“, která představuje a porovnává její verze 1D, 2D a 3D (radiální osa, plochá mapa, WebGL zobrazení skutečného prostoru) se spouštěcími odkazy a zrcadly na GitHubu, v 8 jazycích, plus malou offline kosmologickou kalkulačku (rudý posuv na čas zpětného pohledu a komobilní vzdálenost). Lokálně ukládá pouze volbu jazyka a neprovádí žádné automatické síťové požadavky; odkazy na spuštění a zrcadla otevírají externí stránky.

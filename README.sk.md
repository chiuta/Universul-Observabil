# Pozorovateľný vesmír — 1D · 2D · 3D

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.2.3 · **Naposledy aktualizované:** 2026-11-22

**Stav:** stabilná · **Offline:** úplne (jeden súbor; tri aplikácie sa spúšťajú z odkazov)

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Úvodná stránka, ktorá predstavuje a porovnáva tri verzie (1D, 2D, 3D) vizualizácie pozorovateľného vesmíru.

**Naživo:** https://chiuta.github.io/Universul-Observabil/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

Tento súbor HTML je centrálna stránka série „Pozorovateľný vesmír“: neobsahuje samotné vizualizácie (má iba malú offline kozmologickú kalkulačku), ale predstavuje ich, porovnáva a odkazuje na ne. Tri verzie, ako ich opisuje stránka:

- 1D (v2.1.9, „Radiálna os“): 112 galaxií na jedinej osi so štyrmi režimami osi (čas spätného pohľadu, komobilná vzdialenosť, červený posun z, mierkový faktor); cca 160 KB.
- 2D (v6.2.8, „Plochá mapa“): 12 kozmických horizontov, adaptívne priblíženie, trvalý odkaz so stavom, kvíz s rebríčkom; cca 550 KB.
- 3D (v2.2.9, „Skutočný priestor“): skutočné súradnice RA/Dec, kozmológia ΛCDM, výber H₀ (Planck 67.4 oproti SH0ES 73.0), WebGL s Three.js r128; cca 1 MB.

Stránka uvádza katalóg aktualizovaný v máji 2026 a MoM-z14 (z = 14.44, spektroskopicky potvrdený pomocou JWST; Naidu et al. 2025) ako rekord vzdialenosti **k dátumu katalógu (máj 2026)**; nezaručujeme, že zostane rekordom aj neskôr. Uvedené údaje sú tie, ktoré stránka deklaruje, a tu neboli overené.

## Funkcie

- „Ako ďaleko, ako dávno?“: offline kozmologická kalkulačka (z od 0 do 20, H₀ = 67.4 Planck alebo 73.0 SH0ES), ktorá udáva čas spätného pohľadu, komobilnú vzdialenosť, vek vesmíru v čase emisie, mierkový faktor a = 1/(1+z), svietivostnú vzdialenosť D_L = (1+z)·D_C a vzdialenosť podľa uhlového priemeru D_A = D_C/(1+z) (D_L a D_A vyplývajú z definícií; pri z = 1: D_L = 22.19 Gly, D_A = 5.55 Gly); plochý model ΛCDM s Ωm = 0.315, žiarenie sa zanedbáva (orientačné hodnoty; skontrolované nezávislou integráciou, napr. z = 1 → 7.95 Gyr a 3.40 Gpc pri H₀ = 67.4).
- Predstavenie troch verzií s tlačidlami „Spustiť“ a odkazmi na kópie na GitHub („GitHub mirror“).
- Porovnávacia tabuľka podľa kategórií (vizualizácia, kozmológia, UX a export, technické) pre 1D / 2D / 3D.
- Výber jazyka (RO, EN, FR, IT, ES, PT, DE, HU) v rohu stránky.
- Odkazy na Buy Me a Coffee.

- **Zjednotený prieskumník 1D · 2D · 3D** (v2.0): katalóg 112 objektov z aplikácie 1D je zabudovaný do stránky; vyberte galaxiu v ktoromkoľvek z troch zobrazení (os spätného pohľadu, mapa RA/vzdialenosť, rotujúci 3D oblak so skutočnými RA/Dec) alebo zo zoznamu a v ostatných dvoch sa zvýrazní, s rovnakou kozmologickou kalkulačkou ako v sekcii Kalkulačka. Karta porovnáva dva modely (Planck 2018, H₀ = 67.4 oproti SH0ES, H₀ = 73.0) a zobrazuje rozdiely; kalkulačka má porovnávací režim s rovnakou tabuľkou. Odkazy na 1D a 2D nesú vybranú galaxiu; 3D sa otvorí bez výberu (aplikácia 3D zatiaľ nemá odkaz na galaxiu). Trvalý odkaz `#x=<number>`.

## Používateľská príručka

1. Prečítajte si prezentáciu a porovnávaciu tabuľku, aby ste si vybrali verziu.
2. Stlačte „🔭 Launch 3D (recommended)“, „🌐 2D version“ alebo „📡 1D version“; každá sa otvorí na novej karte na alexio.tf.
3. Prípadne použite odkazy „GITHUB MIRRORS“ 1D / 2D / 3D na kópie na chiuta.github.io.
4. Jazyk zmeníte tlačidlom EN / RO.

## Súkromie a sieť

- V `localStorage` sa ukladá iba zvolený jazyk (`universul-observabil.lang`).
- Stránka nevykonáva žiadne automatické sieťové požiadavky (žiadne `fetch`, žiadne externé skripty ani štýly). Odkazy po kliknutí vedú na alexio.tf, chiuta.github.io, Buy Me a Coffee a partnerské stránky uvedené v pätičke (vrátane centrulstring.ro).
- Spúšťané verzie sú samostatné aplikácie s vlastnými zásadami; tu sa neanalyzujú.

## Lokálne spustenie / offline

Stiahnite si `index.html` a otvorte ho v prehliadači: stránka sa zobrazí bez internetu, ale tlačidlá spustenia a zrkadlá vyžadujú pripojenie, pretože smerujú na stránky hostované online.

## Veľkosti katalógov v rámci série (2.0.1)

- **Počty.** Hub: 112 záznamov (kópia katalógu 1D, totožná). 1D: 112. 2D: 112 (111 galaxií + horizont CMB; niektoré texty uvádzajú 111). 3D: 118 („viac ako 115“ v popisoch). Čísla sa líšia, pretože katalógy sú oddelené, nie kvôli chybe v počítaní.
- **Nezjednotené.** 3D má vlastný katalóg v inej štruktúre (RA v hodinách, iné názvy a pravopisy), takže jeho názvy sa s 1D/2D zhodujú iba čiastočne. Zlúčenie do jedného spoločného súboru sa neurobilo: každá aplikácia je jediný offline súbor bez spoločného build kroku a zlúčenie by zmenilo dáta v troch aplikáciách bez možnosti ich tu overiť. Označené pre autora.
- **Konflikt 1D ↔ 2D (vyriešený 2026-10-28; zdroje a vzorce v `docs/DISCREPANTE.md` hubu).** 8 vzdialeností (NGC 1132, IC 310, 3C 48, Abell 370, CL 0024+1654, SDSS J1004+4112, IC 4296, Abell 1689) teraz v oboch aplikáciách dodržiava jednu konvenciu: d = lb = lookback(z), v Mly, plochý ΛCDM Planck 2018 (H₀ = 67.4, Ωm = 0.315), pričom z potvrdili aspoň 2 zdroje; 2D prevzala hodnoty z 1D (330, 270, 4150, 4200, 4400, 10050, 180, 2330). Červený posun Andromedy (M31) je v oboch −0.001 (M31 je posunutá k modrej, −301 km/s). Označenie „Perseus (BCG IC 310)“ sa zmenilo na „IC 310 (Perseus)“: IC 310 nie je najjasnejšia galaxia kopy (tou je NGC 1275, samostatný záznam).

## Skutočné verzie a nezrovnalosti (2.1.0)

- **Označenia kariet** („v2.1.0 · 112“, „v6.2.0 · 112“, „v2.1.0 · 118“) už nie sú zastarané prekladové kľúče: čísla pochádzajú z jednej konštanty (`UO_APPS`), kontrolovanej testom `tests/versions.test.mjs` voči `application-version` v repozitároch 1D/2D/3D a voči skutočným počtom záznamov.
- **Kópia katalógu** v hube je porovnaná s 1D (polia `n, ra, dec, d, t, z, lb`): totožná.
- **Nezrovnalosti 1D ↔ 2D** (8 vzdialeností a znamienko z Andromedy) sú teraz vo vygenerovanej tabuľke `docs/DISCREPANTE.md` (`node tools/compare-catalogs.mjs <1D> <2D> --md docs/DISCREPANTE.md`). **Žiadna hodnota sa nevybrala:** NED/SIMBAD neboli v relácii dostupné. Tabuľka ukazuje aj internú aritmetickú kontrolu (hodnoty 1D zodpovedajú spätnému času vypočítanému z vlastného z katalógu; hodnoty 2D nie), ktorá **nie je zdrojom**.
- **Zlúčenie katalógov do jedného spoločného súboru: neurobilo sa**; vyžadovalo by to vybrať jednu z protichodných hodnôt.

## História / Zoznam zmien

### 2.1.2 — 2026-10-28
- Kópia v hube nasleduje 1D (7 vzdialeností, NGC 1277, „Abell 2744 (Pandora)“); `docs/DISCREPANTE.md` bol vygenerovaný znova; `tests/catalog-consistency.test.mjs` rozšírený (zdroje, nezmenené záznamy, audit z > 0.01); karty zobrazujú 1D 2.1.2 / 2D 6.2.2 / 3D 2.1.1.


### 2.1.1 — 2026-10-28
- Opravy katalógu: kópia v hube nasleduje 1D (označenie „IC 310 (Perseus)“); 8 vzdialeností a znamienko z Andromedy sú vyriešené so zdrojmi v `docs/DISCREPANTE.md` (generátor `tools/compare-catalogs.mjs`); nový test `tests/catalog-consistency.test.mjs`; karty zobrazujú 1D 2.1.1 / 2D 6.2.1 / 3D 2.1.1.


### 2.1.0 — 2026-10-27
- Označenia so skutočnou verziou, test verzií, `docs/DISCREPANTE.md`.


### 2.0.0 — 2026-10-26
- Zjednotený prieskumník 1D·2D·3D so synchrónnym výberom a porovnaním dvoch modelov (Planck ↔ SH0ES), aj v kalkulačke.

### 1.2.8 — 2026-10-23
- `prefers-reduced-motion` sa teraz rešpektuje aj v animáciách JavaScriptu (hmlovina, blikanie hviezdneho poľa, častice po kliknutí, efekt písania, naklonenie kariet, sledovanie kurzora, počítadlo); predtým sa obmedzovali iba animácie CSS.
- Kozmická kalkulačka: akceptujú sa iba obyčajné desatinné čísla (`0x10`, `1e1`, `0b11` sa už nečítajú ako čísla).
- Na dotykových obrazovkách (`pointer: coarse`) majú odkazy, výber jazyka, čipy a karty dotykovú plochu 44 px.

### 1.2.7 — 2026-10-23
- fff-kit 1.2.0: jazyk sa teraz ukladá pod `universul-observabil.lang`; starý kľúč `uo_lang` sa pri štarte automaticky migruje (aj po importe starej zálohy .fff.json). Text verzie v pätičke teraz sleduje verziu vo všetkých jazykoch.

### 1.2.5 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu; opravené dotykové plochy/text

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu.

### 1.2.3 — 2026-10-22
- Mobil: text má aspoň 12 px a tlačidlá a polia majú na úzkych obrazovkách väčšie dotykové plochy.

- 1.2.2 — 2026-10-22: Oprava prekladu: popis (a názov) v paneli transparentnosti teraz sleduje jazyk rozhrania.
- 1.2.1 — 2026-10-22: názov stránky teraz sleduje jazyk rozhrania (<title> sa aktualizuje pri zmene jazyka).

- 1.1.0 — 2026-10-14: Zálohovanie a označovanie dát (fff-kit).

- 1.0.0 — 2026-10-12: verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii
- Kolo 7: kozmologická kalkulačka teraz udáva aj mierkový faktor, svietivostnú vzdialenosť a vzdialenosť podľa uhlového priemeru (RO/EN); veľkosť súboru sa znížila z ~616 KB na ~461 KB odstránením 8 nepoužitých deklarácií @font-face (Barlow 300/500/300 italic a JetBrains Mono 300), čo bolo overené porovnaním snímok obrazovky a výpisom vypočítaných písiem; bez straty obsahu.
- Pridaná offline kozmologická kalkulačka; odstránené 2 px horizontálne pretekanie (oddeľovacia čiara); dekoratívne plávajúce označenia v hlavičke sú teraz generovaný obsah (už nespôsobujú kolísanie kontrastu v axe-core); CSP: `script-src` založený na hashi SHA-256, bez `'unsafe-inline'`.
- Počet galaxií je teraz konzistentný: 1D a 2D = 112, 3D a celkový katalóg = 118 (predtým tabuľka uvádzala „115+“ a hlavička 118).
- Pridaná viditeľná poznámka, že stránka slúži iba na prezentáciu a že spustenie verzií vyžaduje internet.
- Hlavný obsah je v `<main>`, dekoratívne prvky sú skryté pred čítačkami obrazovky, porovnávacia tabuľka a karty už pri 360 px nepresahujú obrazovku a zvýšil sa kontrast stlmených označení; axe-core: 0 porušení pri 1280 a 360 px.
- Rekord MoM-z14 (z = 14.44) zostáva formulovaný „k dátumu katalógu (máj 2026)“; vo vyhľadávaní z 11.10.2026 sme nenašli žiadne neskoršie spektroskopické potvrdenie, ktoré by ho prekonalo, no datované znenie sa zámerne ponechalo. Zdroje skontrolované 11.10.2026: arXiv 2505.11263 (Naidu et al.).

## Licencia

MIT — pozri súbor LICENSE

## Audit

Audit: 2026-10-10; kolo 3: 2026-10-11 — pominuteľné tvrdenia („rekord JWST 2026“) preformulované na „k dátumu katalógu (máj 2026)“ so zdrojom; odstránený odkaz na „Zenodo DOI“ z popisu 3D (aplikácia 3D nemá DOI).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Pätička stránky odkazuje aj na Centrul StrING.

## Zhrnutie

Jednosúborová úvodná stránka série „Pozorovateľný vesmír“, ktorá predstavuje a porovnáva jej verzie 1D, 2D a 3D (radiálna os, plochá mapa, WebGL zobrazenie skutočného priestoru) so spúšťacími odkazmi a zrkadlami na GitHub, v 8 jazykoch, plus malú offline kozmologickú kalkulačku (červený posun na čas spätného pohľadu a komobilnú vzdialenosť). Lokálne ukladá iba voľbu jazyka a nevykonáva žiadne automatické sieťové požiadavky; odkazy na spustenie a zrkadlá otvárajú externé stránky.

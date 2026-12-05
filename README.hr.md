# Vidljivi svemir — 1D · 2D · 3D

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.2.3 · **Zadnje ažuriranje:** 2026-11-22

**Status:** stabilna · **Izvan mreže:** potpuno (jedna datoteka; tri aplikacije pokreću se putem poveznica)

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Početna stranica koja predstavlja i uspoređuje tri verzije (1D, 2D, 3D) vizualizacije vidljivog svemira.

**Uživo:** https://chiuta.github.io/Universul-Observabil/

![Snimka zaslona](screenshot.en.png)

## Što je to

Ova HTML datoteka središnja je stranica serije „Vidljivi svemir“: ne sadrži same vizualizacije (ima samo mali kozmološki kalkulator izvan mreže), nego ih predstavlja, uspoređuje i povezuje na njih. Tri verzije, kako ih opisuje stranica:

- 1D (v2.1.9, „Radijalna os“): 112 galaksija na jednoj osi, s četiri načina osi (vrijeme povratnog pogleda, komovirajuća udaljenost, crveni pomak z, faktor skale); oko 160 KB.
- 2D (v6.2.8, „Ravna karta“): 12 kozmičkih horizonata, prilagodljivo zumiranje, trajna poveznica sa stanjem, kviz s ljestvicom poretka; oko 550 KB.
- 3D (v2.2.9, „Stvarni prostor“): stvarne koordinate RA/Dec, kozmologija ΛCDM, izbornik H₀ (Planck 67.4 prema SH0ES 73.0), WebGL s Three.js r128; oko 1 MB.

Stranica navodi katalog ažuriran u svibnju 2026. i MoM-z14 (z = 14.44, spektroskopski potvrđen pomoću JWST-a; Naidu et al. 2025) kao rekord udaljenosti **na datum kataloga (svibanj 2026.)**; ne jamčimo da to ostaje rekord i poslije. Gornji podaci su oni koje stranica navodi i ovdje nisu provjereni.

## Značajke

- „Koliko daleko, prije koliko vremena?“: kozmološki kalkulator izvan mreže (z između 0 i 20, H₀ = 67.4 Planck ili 73.0 SH0ES) koji daje vrijeme povratnog pogleda, komovirajuću udaljenost, starost svemira u trenutku emisije, faktor skale a = 1/(1+z), luminozitetnu udaljenost D_L = (1+z)·D_C i udaljenost prema kutnom promjeru D_A = D_C/(1+z) (D_L i D_A proizlaze iz definicija; za z = 1: D_L = 22.19 Gly, D_A = 5.55 Gly); ravni model ΛCDM s Ωm = 0.315, zračenje je zanemareno (okvirne vrijednosti; provjereno neovisnom integracijom, npr. z = 1 → 7.95 Gyr i 3.40 Gpc za H₀ = 67.4).
- Predstavljanje triju verzija, s gumbima „Pokreni“ i poveznicama na kopije na GitHubu („GitHub mirror“).
- Usporedna tablica po kategorijama (vizualizacija, kozmologija, UX i izvoz, tehničko) za 1D / 2D / 3D.
- Izbornik jezika (RO, EN, FR, IT, ES, PT, DE, HU) u kutu stranice.
- Poveznice na Buy Me a Coffee.

- **Objedinjeni istraživač 1D · 2D · 3D** (v2.0): katalog od 112 objekata iz aplikacije 1D ugrađen je u stranicu; odaberite galaksiju u bilo kojem od triju prikaza (os povratnog pogleda, karta RA/udaljenost, rotirajući 3D oblak sa stvarnim RA/Dec) ili s popisa i ona će biti istaknuta u druga dva, uz isti kozmološki kalkulator kao u odjeljku Kalkulator. Kartica uspoređuje dva modela (Planck 2018, H₀ = 67.4 prema SH0ES, H₀ = 73.0) i prikazuje razlike; kalkulator ima način usporedbe s istom tablicom. Poveznice na 1D i 2D nose odabranu galaksiju; 3D se otvara bez odabira (aplikacija 3D još nema poveznicu na galaksiju). Trajna poveznica `#x=<number>`.

## Korisnički vodič

1. Pročitajte predstavljanje i usporednu tablicu kako biste odabrali verziju.
2. Pritisnite „🔭 Launch 3D (recommended)“, „🌐 2D version“ ili „📡 1D version“; svaka se otvara u novoj kartici na alexio.tf.
3. Alternativno, upotrijebite poveznice „GITHUB MIRRORS“ 1D / 2D / 3D prema kopijama na chiuta.github.io.
4. Jezik promijenite gumbom EN / RO.

## Privatnost i mreža

- U `localStorage` pohranjuje se samo odabrani jezik (`universul-observabil.lang`).
- Stranica ne šalje nikakve automatske mrežne zahtjeve (nema `fetch`, nema vanjskih skripti ni stilova). Poveznice nakon klika vode na alexio.tf, chiuta.github.io, Buy Me a Coffee i partnerske stranice prikazane u podnožju (uključujući centrulstring.ro).
- Pokrenute verzije zasebne su aplikacije s vlastitim pravilima; ovdje se ne analiziraju.

## Lokalno pokretanje / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku: stranica se prikazuje bez interneta, ali gumbi za pokretanje i zrcala zahtijevaju vezu jer upućuju na stranice smještene na mreži.

## Veličine kataloga u seriji (2.0.1)

- **Brojevi.** Središte: 112 zapisa (kopija kataloga 1D, identična). 1D: 112. 2D: 112 (111 galaksija + horizont CMB; neki tekstovi navode 111). 3D: 118 („preko 115“ u opisima). Brojevi se razlikuju jer su katalozi odvojeni, a ne zbog pogreške u brojanju.
- **Nisu objedinjeni.** 3D ima vlastiti katalog u drukčijoj strukturi (RA u satima, druga imena i pravopisi), pa se njegova imena samo djelomično podudaraju s 1D/2D. Spajanje u jednu zajedničku datoteku nije učinjeno: svaka je aplikacija jedna datoteka izvan mreže bez zajedničkog koraka izgradnje, a spajanje bi promijenilo podatke u tri aplikacije bez načina da ih se ovdje provjeri. Označeno za autora.
- **Sukob 1D ↔ 2D (riješen 2026-10-28; izvori i formule u `docs/DISCREPANTE.md` središta).** Svih 8 udaljenosti (NGC 1132, IC 310, 3C 48, Abell 370, CL 0024+1654, SDSS J1004+4112, IC 4296, Abell 1689) sada slijedi jednu konvenciju u objema aplikacijama: d = lb = lookback(z), u Mly, ravni ΛCDM Planck 2018 (H₀ = 67.4, Ωm = 0.315), sa z potvrđenim iz najmanje 2 izvora; 2D je preuzeo vrijednosti iz 1D (330, 270, 4150, 4200, 4400, 10050, 180, 2330). Crveni pomak Andromede (M31) iznosi −0.001 u obje (M31 je plavo pomaknuta, −301 km/s). Oznaka „Perseus (BCG IC 310)“ postala je „IC 310 (Perseus)“: IC 310 nije najsjajnija galaksija skupa (to je NGC 1275, zaseban zapis).

## Stvarne verzije i neslaganja (2.1.0)

- **Oznake kartica** („v2.1.0 · 112“, „v6.2.0 · 112“, „v2.1.0 · 118“) više nisu zastarjeli ključevi prijevoda: brojevi dolaze iz jedne konstante (`UO_APPS`), koju testom `tests/versions.test.mjs` provjeravamo prema `application-version` u repozitorijima 1D/2D/3D i prema stvarnom broju zapisa.
- **Kopija kataloga** u središtu uspoređena je s 1D (polja `n, ra, dec, d, t, z, lb`): identična.
- **Neslaganja 1D ↔ 2D** (8 udaljenosti i predznak z Andromede) sada su u generiranoj tablici, `docs/DISCREPANTE.md` (`node tools/compare-catalogs.mjs <1D> <2D> --md docs/DISCREPANTE.md`). **Nijedna vrijednost nije odabrana:** NED/SIMBAD nisu bili dostupni tijekom sesije. Tablica prikazuje i unutarnju aritmetičku provjeru (vrijednosti 1D odgovaraju vremenu povratnog pogleda izračunatom iz vlastitog z kataloga; one iz 2D ne), koja **nije izvor**.
- **Spajanje kataloga u jednu zajedničku datoteku: nije učinjeno**; zahtijevalo bi odabir jedne od proturječnih vrijednosti.

## Povijest / Popis promjena

### 2.1.2 — 2026-10-28
- Kopija u središtu slijedi 1D (7 udaljenosti, NGC 1277, „Abell 2744 (Pandora)“); `docs/DISCREPANTE.md` ponovno je generiran; `tests/catalog-consistency.test.mjs` proširen (izvori, nepromijenjeni zapisi, revizija z > 0.01); kartice prikazuju 1D 2.1.2 / 2D 6.2.2 / 3D 2.1.1.


### 2.1.1 — 2026-10-28
- Ispravci kataloga: kopija u središtu slijedi 1D (oznaka „IC 310 (Perseus)“); 8 udaljenosti i predznak z Andromede riješeni su s izvorima u `docs/DISCREPANTE.md` (generator `tools/compare-catalogs.mjs`); novi test `tests/catalog-consistency.test.mjs`; kartice prikazuju 1D 2.1.1 / 2D 6.2.1 / 3D 2.1.1.


### 2.1.0 — 2026-10-27
- Oznake sa stvarnom verzijom, test verzija, `docs/DISCREPANTE.md`.


### 2.0.0 — 2026-10-26
- Objedinjeni istraživač 1D·2D·3D sa sinkronim odabirom i usporedbom dvaju modela (Planck ↔ SH0ES), također u kalkulatoru.

### 1.2.8 — 2026-10-23
- `prefers-reduced-motion` sada poštuju i JavaScript animacije (maglica, treperenje zvjezdanog polja, čestice pri kliku, efekt tipkanja, naginjanje kartica, praćenje pokazivača, brojač); prije su se smanjivale samo CSS animacije.
- Kozmički kalkulator: prihvaćaju se samo obični decimalni brojevi (`0x10`, `1e1`, `0b11` više se ne čitaju kao brojevi).
- Na zaslonima osjetljivima na dodir (`pointer: coarse`) poveznice, izbornik jezika, čipovi i kartice imaju ciljnu površinu dodira od 44 px.

### 1.2.7 — 2026-10-23
- fff-kit 1.2.0: jezik se sada pohranjuje pod `universul-observabil.lang`; stari ključ `uo_lang` automatski se migrira pri pokretanju (također nakon uvoza stare sigurnosne kopije .fff.json). Tekst verzije u podnožju sada prati verziju na svim jezicima.

### 1.2.5 — 2026-10-22
- fff-kit 1.1.4: ciljne površine dodira i minimalna veličina teksta; ispravljene ciljne površine dodira/tekst

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 s 600 000 iteracija, zaštita od clickjackinga.

### 1.2.3 — 2026-10-22
- Mobilni uređaji: tekst je najmanje 12 px, a gumbi i polja imaju veće ciljne površine dodira na uskim zaslonima.

- 1.2.2 — 2026-10-22: Ispravak prijevoda: opis (i naziv) u ploči transparentnosti sada prate jezik sučelja.
- 1.2.1 — 2026-10-22: naslov stranice sada prati jezik sučelja (<title> se ažurira pri promjeni jezika).

- 1.1.0 — 2026-10-14: Sigurnosna kopija i označavanje podataka (fff-kit).

- 1.0.0 — 2026-10-12: verzija i datum zadnjeg ažuriranja prikazuju se u aplikaciji
- Krug 7: kozmološki kalkulator sada daje i faktor skale, luminozitetnu udaljenost i udaljenost prema kutnom promjeru (RO/EN); veličina datoteke smanjena je s ~616 KB na ~461 KB uklanjanjem 8 neiskorištenih deklaracija @font-face (Barlow 300/500/300 italic i JetBrains Mono 300), provjereno usporedbom snimaka zaslona i popisom izračunatih fontova; bez gubitka sadržaja.
- Dodan je kozmološki kalkulator izvan mreže; uklonjeno je vodoravno preljevanje od 2 px (razdjelna crta); dekorativne plutajuće oznake u zaglavlju sada su generirani sadržaj (više ne uzrokuju kolebanje kontrasta u axe-core); CSP: `script-src` temeljen na SHA-256 hashu, bez `'unsafe-inline'`.
- Broj galaksija sada je dosljedan: 1D i 2D = 112, 3D i ukupni katalog = 118 (prije je tablica navodila „115+“, a zaglavlje 118).
- Dodana je vidljiva napomena da je stranica samo za predstavljanje i da pokretanje verzija zahtijeva internet.
- Glavni sadržaj je u `<main>`, dekorativni elementi skriveni su od čitača zaslona, usporedna tablica i kartice više ne prelaze zaslon na 360 px, a kontrast prigušenih oznaka povećan je; axe-core: 0 povreda na 1280 i 360 px.
- Rekord MoM-z14 (z = 14.44) i dalje je formuliran „na datum kataloga (svibanj 2026.)“; u pretraživanju od 11.10.2026. nismo našli kasniju spektroskopsku potvrdu koja ga nadmašuje, ali je datirana formulacija namjerno zadržana. Izvori provjereni 11.10.2026.: arXiv 2505.11263 (Naidu et al.).

## Licencija

MIT — vidi datoteku LICENSE

## Revizija

Revizija: 2026-10-10; krug 3: 2026-10-11 — tvrdnje koje brzo zastarijevaju („rekord JWST-a 2026.“) preformulirane su u „na datum kataloga (svibanj 2026.)“ s izvorom; uklonjena je referenca na „Zenodo DOI“ iz opisa 3D (aplikacija 3D nema DOI).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Podnožje stranice povezuje i na Centrul StrING.

## Sažetak

Početna stranica u jednoj datoteci za seriju „Vidljivi svemir“, koja predstavlja i uspoređuje njezine verzije 1D, 2D i 3D (radijalna os, ravna karta, WebGL prikaz stvarnog prostora) s poveznicama za pokretanje i zrcalima na GitHubu, na 8 jezika, uz mali kozmološki kalkulator izvan mreže (crveni pomak u vrijeme povratnog pogleda i komovirajuću udaljenost). Lokalno pohranjuje samo odabir jezika i ne šalje automatske mrežne zahtjeve; poveznice za pokretanje i zrcala otvaraju vanjske stranice.

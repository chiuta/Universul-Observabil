# Universi i Vëzhgueshëm — 1D · 2D · 3D

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.2.3 · **Përditësuar së fundi:** 22 nëntor 2026

**Statusi:** i qëndrueshëm · **Offline:** i plotë (një skedar i vetëm; tri aplikacionet hapen nga lidhjet)

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Faqe hyrëse që paraqet dhe krahason tri versionet (1D, 2D, 3D) e vizualizimit të Universit të vëzhgueshëm.

**Live:** https://chiuta.github.io/Universul-Observabil/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

Ky skedar HTML është faqja qendrore e serisë "Universi i Vëzhgueshëm": nuk përmban vetë vizualizimet (ka vetëm një kalkulator të vogël kozmologjik offline), por i paraqet, i krahason dhe lidh me to. Tri versionet, siç përshkruhen në faqe:

- 1D (v2.1.9, "Boshti radial"): 112 galaktika në një bosht të vetëm, me katër mënyra boshti (koha e kthimit prapa, largësia bashkëlëvizëse, zhvendosja drejt të kuqes z, faktori i shkallës); përafërsisht 160 KB.
- 2D (v6.2.8, "Harta e sheshtë"): 12 horizonte kozmike, zmadhim adaptiv, lidhje e përhershme me gjendjen, kuiz me tabelë renditjeje; përafërsisht 550 KB.
- 3D (v2.2.9, "Hapësira reale"): koordinata reale RA/Dec, kozmologji ΛCDM, përzgjedhës i H₀ (Planck 67.4 kundrejt SH0ES 73.0), WebGL me Three.js r128; përafërsisht 1 MB.

Faqja citon një katalog të përditësuar në maj 2026 dhe MoM-z14 (z = 14.44, i konfirmuar spektroskopikisht me JWST; Naidu et al. 2025) si rekordin e largësisë **që nga data e katalogut (maj 2026)**; nuk garantojmë se ai mbetet rekord më pas. Shifrat e mësipërme janë ato që deklaron faqja, nuk janë verifikuar këtu.

## Veçoritë

- "Sa larg, sa kohë më parë?": një kalkulator kozmologjik offline (z midis 0 dhe 20, H₀ = 67.4 Planck ose 73.0 SH0ES) që jep kohën e kthimit prapa, largësinë bashkëlëvizëse, moshën e Universit në çastin e emetimit, faktorin e shkallës a = 1/(1+z), largësinë e shkëlqimit D_L = (1+z)·D_C dhe largësinë e diametrit këndor D_A = D_C/(1+z) (D_L dhe D_A rrjedhin nga përkufizimet; për z = 1: D_L = 22.19 Gly, D_A = 5.55 Gly); model ΛCDM i sheshtë me Ωm = 0.315, rrezatimi i neglizhuar (vlera orientuese; kontrolluar me një integrim të pavarur, p.sh. z = 1 → 7.95 Gyr dhe 3.40 Gpc për H₀ = 67.4).
- Paraqitja e tri versioneve, me butona "Nise" dhe lidhje për kopjet në GitHub ("GitHub mirror").
- Tabelë krahasuese sipas kategorive (vizualizim, kozmologji, UX dhe eksport, teknike) për 1D / 2D / 3D.
- Përzgjedhës gjuhe (RO, EN, FR, IT, ES, PT, DE, HU) në cep të faqes.
- Lidhje Buy Me a Coffee.

- **Eksplorues i unifikuar 1D · 2D · 3D** (v2.0): katalogu me 112 objekte i aplikacionit 1D është i integruar në faqe; zgjidhni një galaktikë në cilindo nga tri pamjet (boshti i kthimit prapa, harta RA/largësi, reja 3D rrotulluese me RA/Dec reale) ose nga lista dhe ajo theksohet në dy të tjerat, me të njëjtin kalkulator kozmologjik si në seksionin Kalkulatori. Karta krahason dy modele (Planck 2018, H₀ = 67.4 kundrejt SH0ES, H₀ = 73.0) dhe tregon dallimet; kalkulatori ka një mënyrë krahasimi me të njëjtën tabelë. Lidhjet për 1D dhe 2D mbartin galaktikën e zgjedhur; 3D hapet pa përzgjedhje (aplikacioni 3D nuk ka ende lidhje për galaktikë). Lidhje e përhershme `#x=<number>`.

## Udhëzues përdorimi

1. Lexoni paraqitjen dhe tabelën krahasuese për të zgjedhur një version.
2. Shtypni "🔭 Nise 3D (e rekomanduar)", "🌐 Versioni 2D" ose "📡 Versioni 1D"; secili hapet në një skedë të re në alexio.tf.
3. Si alternativë, përdorni lidhjet "GITHUB MIRRORS" 1D / 2D / 3D për kopjet në chiuta.github.io.
4. Ndryshoni gjuhën me butonin EN / RO.

## Privatësia dhe rrjeti

- Në `localStorage` ruhet vetëm gjuha e zgjedhur (`universul-observabil.lang`).
- Faqja nuk bën kërkesa automatike rrjeti (pa `fetch`, pa skripte ose stile të jashtme). Lidhjet çojnë, me klikim, te alexio.tf, chiuta.github.io, Buy Me a Coffee dhe faqet partnere të treguara në fund të faqes (përfshirë centrulstring.ro).
- Versionet e nisura janë aplikacione të veçanta me politikat e tyre; ato nuk analizohen këtu.

## Ekzekutimi lokal / offline

Shkarkoni `index.html` dhe hapeni në një shfletues: faqja shfaqet pa internet, por butonat e nisjes dhe kopjet kërkojnë lidhje, sepse tregojnë faqe të vendosura në internet.

## Madhësitë e katalogëve në seri (2.0.1)

- **Numrat.** Qendra: 112 hyrje (kopje e katalogut 1D, identike). 1D: 112. 2D: 112 (111 galaktika + horizonti CMB; disa tekste thonë 111). 3D: 118 ("mbi 115" në përshkrime). Numrat ndryshojnë sepse katalogët janë të veçantë, jo nga një gabim numërimi.
- **Jo i unifikuar.** 3D ka katalogun e vet me strukturë tjetër (RA në orë, emra dhe shkrime të tjera), prandaj emrat e tij përputhen vetëm pjesërisht me 1D/2D. Bashkimi në një skedar të përbashkët nuk u bë: çdo aplikacion është një skedar offline i vetëm pa hap ndërtimi të përbashkët, dhe bashkimi do të ndryshonte të dhëna në tri aplikacione pa mundësi vlerësimi këtu. I sinjalizuar për autorin.
- **Konflikti 1D ↔ 2D (zgjidhur më 2026-10-28; burimet dhe formulat te `docs/DISCREPANTE.md` i qendrës).** 8 largësitë (NGC 1132, IC 310, 3C 48, Abell 370, CL 0024+1654, SDSS J1004+4112, IC 4296, Abell 1689) tani ndjekin një konvencion të vetëm në të dy aplikacionet: d = lb = lookback(z), në Mly, ΛCDM i sheshtë Planck 2018 (H₀ = 67.4, Ωm = 0.315), me z të konfirmuar nga të paktën 2 burime; 2D miratoi vlerat e 1D (330, 270, 4150, 4200, 4400, 10050, 180, 2330). Zhvendosja drejt të kuqes e Andromedës (M31) është −0.001 në të dyja (M31 është e zhvendosur drejt të kaltrës, −301 km/s). Etiketa "Perseus (BCG IC 310)" u bë "IC 310 (Perseus)": IC 310 nuk është galaktika më e ndritshme e grumbullit (ajo është NGC 1275, hyrje më vete).

## Versionet reale dhe mospërputhjet (2.1.0)

- **Etiketat e kartave** ("v2.1.0 · 112", "v6.2.0 · 112", "v2.1.0 · 118") nuk janë më çelësa përkthimi të vjetruar: numrat vijnë nga një konstante e vetme (`UO_APPS`), e kontrolluar nga `tests/versions.test.mjs` kundrejt `application-version` në depot 1D/2D/3D dhe kundrejt numrit real të hyrjeve.
- **Kopja e katalogut** në qendër krahasohet me 1D (fushat `n, ra, dec, d, t, z, lb`): identike.
- **Mospërputhjet 1D ↔ 2D** (8 largësi dhe shenja e z të Andromedës) tani janë në një tabelë të gjeneruar, `docs/DISCREPANTE.md` (`node tools/compare-catalogs.mjs <1D> <2D> --md docs/DISCREPANTE.md`). **Asnjë vlerë nuk u zgjodh:** NED/SIMBAD nuk ishin të arritshëm gjatë sesionit. Tabela tregon edhe një kontroll të brendshëm aritmetik (vlerat 1D përputhen me kohën e kthimit prapa të llogaritur nga z i vetë katalogut; ato 2D jo), që **nuk është burim**.
- **Bashkimi i katalogëve në një skedar të përbashkët: nuk u bë**; do të kishte kërkuar zgjedhjen e njërës nga vlerat në konflikt.

## Historiku / Ditari i ndryshimeve

### 2.1.2 — 2026-10-28
- Kopja e qendrës ndjek 1D (7 largësi, NGC 1277, "Abell 2744 (Pandora)"); `docs/DISCREPANTE.md` u rigjenerua; `tests/catalog-consistency.test.mjs` u zgjerua (burime, hyrje të pandryshuara, auditim z > 0.01); kartat shfaqin 1D 2.1.2 / 2D 6.2.2 / 3D 2.1.1.


### 2.1.1 — 2026-10-28
- Korrigjime të katalogut: kopja e qendrës ndjek 1D (etiketa "IC 310 (Perseus)"); 8 largësitë dhe shenja e z të Andromedës u zgjidhën me burime te `docs/DISCREPANTE.md` (gjeneratori `tools/compare-catalogs.mjs`); test i ri `tests/catalog-consistency.test.mjs`; kartat shfaqin 1D 2.1.1 / 2D 6.2.1 / 3D 2.1.1.


### 2.1.0 — 2026-10-27
- Etiketa me versionin real, testi i versioneve, `docs/DISCREPANTE.md`.


### 2.0.0 — 2026-10-26
- Eksplorues i unifikuar 1D·2D·3D me përzgjedhje sinkrone dhe krahasim të dy modeleve (Planck ↔ SH0ES), edhe në kalkulator.

### 1.2.8 — 2026-10-23
- `prefers-reduced-motion` tani respektohet edhe nga animacionet JavaScript (mjegullnajë, vezullimi i yjeve, grimcat e klikimit, efekti i shtypjes, animi i kartës, ndjekja e kursorit, numëruesi); më parë zvogëloheshin vetëm animacionet CSS.
- Kalkulatori kozmik: pranohen vetëm dhjetorë të thjeshtë (`0x10`, `1e1`, `0b11` nuk lexohen më si numra).
- Në ekranet me prekje (`pointer: coarse`) lidhjet, përzgjedhësi i gjuhës, çipet dhe skedat kanë një objektiv prekjeje 44 px.

### 1.2.7 — 2026-10-23
- fff-kit 1.2.0: gjuha tani ruhet nën `universul-observabil.lang`; çelësi i vjetër `uo_lang` migrohet automatikisht gjatë nisjes (edhe pas importimit të një kopjeje të vjetër .fff.json). Teksti i versionit në fund tani ndjek versionin në çdo gjuhë.

### 1.2.5 — 2026-10-22
- fff-kit 1.1.4: objektiva prekjeje dhe madhësia minimale e tekstit; objektivat e prekjes/teksti u rregulluan

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking.

### 1.2.3 — 2026-10-22
- Celular: teksti është të paktën 12 px dhe butonat e fushat kanë objektiva prekjeje më të mëdha në ekranet e ngushta.

- 1.2.2 — 2026-10-22: Korrigjim përkthimi: përshkrimi (dhe emri) në panelin e transparencës tani ndjekin gjuhën e ndërfaqes.
- 1.2.1 — 2026-10-22: titulli i faqes tani ndjek gjuhën e ndërfaqes (<title> përditësohet kur ndryshon gjuha).

- 1.1.0 — 2026-10-14: Kopjeruajtja dhe etiketimi i të dhënave (fff-kit).

- 1.0.0 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion
- Round 7: kalkulatori kozmologjik tani jep edhe faktorin e shkallës, largësinë e shkëlqimit dhe largësinë e diametrit këndor (RO/EN); madhësia e skedarit u zvogëlua nga ~616 KB në ~461 KB duke hequr 8 deklarata @font-face të papërdorura (Barlow 300/500/300 italic dhe JetBrains Mono 300), e verifikuar me krahasim pamjesh ekrani dhe numërim të shkronjave të llogaritura; pa humbje përmbajtjeje.
- U shtua kalkulatori kozmologjik offline; u hoq tejkalimi horizontal 2 px (vija ndarëse); etiketat dekorative lundruese në kokë tani janë përmbajtje e gjeneruar (nuk shkaktojnë më luhatje kontrasti në axe-core); CSP: `script-src` bazuar në një hash SHA-256, pa `'unsafe-inline'`.
- Numri i galaktikave tani është i qëndrueshëm: 1D dhe 2D = 112, 3D dhe katalogu i përgjithshëm = 118 (më parë tabela thoshte "115+" dhe koka 118).
- U shtua një shënim i dukshëm që faqja është vetëm për paraqitje dhe që nisja e versioneve kërkon internet.
- Përmbajtja kryesore është në `<main>`, elementet dekorative fshihen nga lexuesit e ekranit, tabela krahasuese dhe skedat nuk e tejkalojnë më ekranin në 360 px, dhe kontrasti i etiketave të zbehta u rrit; axe-core: 0 shkelje në 1280 dhe 360 px.
- Rekordi MoM-z14 (z = 14.44) mbetet i formuluar "që nga data e katalogut (maj 2026)"; në kërkimin e 11.10.2026 nuk gjetëm konfirmim spektroskopik të mëvonshëm që e tejkalon, por formulimi me datë u ruajt qëllimisht. Burimet e kontrolluara më 11.10.2026: arXiv 2505.11263 (Naidu et al.).

## Licenca

MIT — shihni skedarin LICENSE

## Auditimi

Auditimi: 2026-10-10; raundi 3: 2026-10-11 — pohimet e prishshme ("rekordi JWST 2026") u riformuluan "që nga data e katalogut (maj 2026)" me burimin; u hoq referenca te "Zenodo DOI" nga përshkrimi i 3D (aplikacioni 3D nuk ka DOI).

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Fundi i faqes lidh edhe me Centrul StrING.

## Përmbledhje

Një faqe hyrëse me një skedar të vetëm për serinë "Universi i Vëzhgueshëm", që paraqet dhe krahason versionet e saj 1D, 2D dhe 3D (bosht radial, hartë e sheshtë, pamje WebGL në hapësirë reale) me lidhje nisjeje dhe kopje në GitHub, në 8 gjuhë, plus një kalkulator të vogël kozmologjik offline (zhvendosja drejt të kuqes në kohë kthimi prapa dhe largësi bashkëlëvizëse). Ruan vetëm zgjedhjen e gjuhës lokalisht dhe nuk bën kërkesa automatike rrjeti; lidhjet e nisjes dhe të kopjeve hapin faqe të jashtme.

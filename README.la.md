# Universum Observabile — 1D · 2D · 3D

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.2.3 · **Ultima renovatio:** 22 Novembris 2026

**Status:** stabilis · **Sine retiaculo:** plenum (unum fasciculum; tres applicationes ex nexibus incipiuntur)

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Pagina introitus, quae tres versiones (1D, 2D, 3D) visualizationis Universi observabilis exhibet et comparat.

**In directo:** https://chiuta.github.io/Universul-Observabil/

![Imago tabulae](screenshot.en.png)

## Quid sit

Hic fasciculus HTML est pagina centralis seriei "Universum Observabile": ipsas visualizationes non continet (solum parvum calculatorem cosmologicum sine retiaculo habet), sed eas exhibet, comparat, ad eas nectit. Tres versiones, ut in pagina describuntur:

- 1D (v2.1.9, "Axis Radialis"): 112 galaxiae in uno axe, cum quattuor modis axis (tempus retrospectivum, distantia comobilis, rubrum displacementum z, factor scalae); circiter 160 KB.
- 2D (v6.2.8, "Tabula Plana"): 12 horizontes cosmici, zoom accommodativus, nexus perpetuus cum statu, quaestio cum tabula principum; circiter 550 KB.
- 3D (v2.2.9, "Spatium Verum"): coordinatae verae RA/Dec, cosmologia ΛCDM, selector H₀ (Planck 67.4 contra SH0ES 73.0), WebGL cum Three.js r128; circiter 1 MB.

Pagina catalogum mense Maio 2026 renovatum et MoM-z14 (z = 14.44, spectroscopice confirmatum per JWST; Naidu et al. 2025) ut recordum distantiae **ad diem catalogi (Maius 2026)** citat; non spondemus id postea recordum manere. Numeri supra positi sunt ii quos pagina declarat, hic non comprobati.

## Proprietates

- "Quam longe, quam diu abhinc?": calculator cosmologicus sine retiaculo (z inter 0 et 20, H₀ = 67.4 Planck vel 73.0 SH0ES), qui tempus retrospectivum, distantiam comobilem, aetatem Universi tempore emissionis, factorem scalae a = 1/(1+z), distantiam luminositatis D_L = (1+z)·D_C et distantiam diametri angularis D_A = D_C/(1+z) praebet (D_L et D_A ex definitionibus sequuntur; ad z = 1: D_L = 22.19 Gly, D_A = 5.55 Gly); exemplar ΛCDM planum cum Ωm = 0.315, radiatione neglecta (valores indicativi; cum integratione independenti comprobati, e.g. z = 1 → 7.95 Gyr et 3.40 Gpc ad H₀ = 67.4).
- Exhibitio trium versionum, cum globulis "Incipe" et nexibus ad exemplaria in GitHub ("GitHub mirror").
- Tabula comparativa per categorias (visualizatio, cosmologia, UX et exportatio, technica) pro 1D / 2D / 3D.
- Selector linguae (RO, EN, FR, IT, ES, PT, DE, HU) in angulo paginae.
- Nexus ad Buy Me a Coffee.

- **Explorator unificatus 1D · 2D · 3D** (v2.0): catalogus 112 obiectorum ex applicatione 1D in paginam insertus est; elige galaxiam in quavis trium visionum (axis retrospectivus, tabula RA/distantia, nubes 3D rotans cum RA/Dec veris) vel ex indice, et in duabus aliis illustratur, cum eodem calculatore cosmologico ac in sectione Calculator. Charta duo exemplaria (Planck 2018, H₀ = 67.4 contra SH0ES, H₀ = 73.0) comparat et differentias ostendit; calculator modum comparationis cum eadem tabula habet. Nexus ad 1D et 2D galaxiam electam portant; 3D sine electione aperitur (applicatio 3D nondum nexum ad galaxiam habet). Nexus perpetuus `#x=<number>`.

## Manuale usoris

1. Lege exhibitionem et tabulam comparativam ut versionem eligas.
2. Preme "🔭 Incipe 3D (commendatum)", "🌐 Versio 2D" vel "📡 Versio 1D"; quaeque in nova tabella apud alexio.tf aperitur.
3. Vel utere nexibus "GITHUB MIRRORS" 1D / 2D / 3D ad exemplaria apud chiuta.github.io.
4. Linguam muta globulo EN / RO.

## Secretum et rete

- In `localStorage` sola lingua electa servatur (`universul-observabil.lang`).
- Pagina nullas petitiones retis automaticas facit (nullum `fetch`, nulla scripta vel stili externi). Nexus, cum premuntur, ducunt ad alexio.tf, chiuta.github.io, Buy Me a Coffee et sitos sociorum in pede paginae ostensos (inter quos centrulstring.ro).
- Versiones incipiendae applicationes separatae sunt cum suis consiliis; hic non analysantur.

## Usus localis / sine retiaculo

Deprome `index.html` et in navigatro aperi: pagina sine interrete monstratur, sed globuli incipiendi et exemplaria nexum requirunt, quia ad paginas in interrete hospitatas ducunt.

## Magnitudines catalogorum per seriem (2.0.1)

- **Numeri.** Centrum: 112 inscriptiones (exemplar catalogi 1D, idem). 1D: 112. 2D: 112 (111 galaxiae + horizon CMB; quidam textus 111 dicunt). 3D: 118 ("plus quam 115" in descriptionibus). Numeri differunt quia catalogi separati sunt, non propter errorem numerationis.
- **Non unificatum.** 3D catalogum suum habet in alia structura (RA in horis, alia nomina et scripturae), itaque nomina eius cum 1D/2D tantum ex parte congruunt. Coniunctio in unum fasciculum communem facta non est: quaeque applicatio unus fasciculus sine retiaculo est sine gradu aedificandi communi, et coniunctio data in tribus applicationibus mutaret sine via ea hic comprobandi. Auctori significatum.
- **Discordia 1D ↔ 2D (soluta die 2026-10-28; fontes et formulae in `docs/DISCREPANTE.md` centri).** Octo distantiae (NGC 1132, IC 310, 3C 48, Abell 370, CL 0024+1654, SDSS J1004+4112, IC 4296, Abell 1689) nunc unam conventionem in utraque applicatione sequuntur: d = lb = lookback(z), in Mly, ΛCDM planum Planck 2018 (H₀ = 67.4, Ωm = 0.315), cum z a duobus saltem fontibus confirmato; 2D valores 1D recepit (330, 270, 4150, 4200, 4400, 10050, 180, 2330). Rubrum displacementum Andromedae (M31) est −0.001 in utraque (M31 ad caeruleum movetur, −301 km/s). Titulus "Perseus (BCG IC 310)" factus est "IC 310 (Perseus)": IC 310 non est galaxia clarissima acervi (ea est NGC 1275, inscriptio separata).

## Versiones verae et discrepantiae (2.1.0)

- **Tituli chartarum** ("v2.1.0 · 112", "v6.2.0 · 112", "v2.1.0 · 118") non iam claves translationis obsoletae sunt: numeri ex una constanti (`UO_APPS`) veniunt, per `tests/versions.test.mjs` contra `application-version` in repositoriis 1D/2D/3D et contra numeros veros inscriptionum comprobata.
- **Exemplar catalogi** in centro cum 1D comparatum est (campi `n, ra, dec, d, t, z, lb`): idem.
- **Discrepantiae 1D ↔ 2D** (8 distantiae et signum z Andromedae) nunc in tabula generata sunt, `docs/DISCREPANTE.md` (`node tools/compare-catalogs.mjs <1D> <2D> --md docs/DISCREPANTE.md`). **Nullus valor electus est:** NED/SIMBAD in sessione attingi non poterant. Tabula etiam comprobationem arithmeticam internam ostendit (valores 1D cum tempore retrospectivo ex z proprio catalogi computato congruunt; valores 2D non), quae **fons non est**.
- **Coniunctio catalogorum in unum fasciculum communem: non facta**; requireret unum ex valoribus discordantibus eligere.

## Historia / Index mutationum

### 2.1.2 — 2026-10-28
- Exemplar centri 1D sequitur (7 distantiae, NGC 1277, "Abell 2744 (Pandora)"); `docs/DISCREPANTE.md` regeneratum; `tests/catalog-consistency.test.mjs` auctum (fontes, inscriptiones immutatae, recensio z > 0.01); chartae 1D 2.1.2 / 2D 6.2.2 / 3D 2.1.1 ostendunt.


### 2.1.1 — 2026-10-28
- Correctiones catalogi: exemplar centri 1D sequitur (titulus "IC 310 (Perseus)"); 8 distantiae et signum z Andromedae cum fontibus in `docs/DISCREPANTE.md` solutae sunt (generator `tools/compare-catalogs.mjs`); nova probatio `tests/catalog-consistency.test.mjs`; chartae 1D 2.1.1 / 2D 6.2.1 / 3D 2.1.1 ostendunt.


### 2.1.0 — 2026-10-27
- Tituli cum versione vera, probatio versionum, `docs/DISCREPANTE.md`.


### 2.0.0 — 2026-10-26
- Explorator unificatus 1D·2D·3D cum electione synchrona et comparatione duorum exemplarium (Planck ↔ SH0ES), etiam in calculatore.

### 1.2.8 — 2026-10-23
- `prefers-reduced-motion` nunc etiam ab animationibus JavaScript observatur (nebula, micatio stellarum, particulae clicci, effectus scribendi, inclinatio chartae, secutio cursoris, numerator); antea solae animationes CSS minuebantur.
- Calculator cosmicus: solae decimales simplices accipiuntur (`0x10`, `1e1`, `0b11` non iam ut numeri leguntur).
- In tabulis tactilibus (`pointer: coarse`) nexus, selector linguae, chipae et tabellae scopum tactus 44 px habent.

### 1.2.7 — 2026-10-23
- fff-kit 1.2.0: lingua nunc sub `universul-observabil.lang` servatur; clavis vetus `uo_lang` in initio sponte migratur (etiam post importationem veteris exempli .fff.json). Textus versionis in pede paginae nunc versionem in omni lingua sequitur.

### 1.2.5 — 2026-10-22
- fff-kit 1.1.4: scopi tactus et magnitudo textus minima; scopi tactus/textus correcti

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, tutela contra clickjacking.

### 1.2.3 — 2026-10-22
- Mobile: textus saltem 12 px est, et globuli et campi in tabulis angustis scopos tactus maiores habent.

- 1.2.2 — 2026-10-22: Correctio translationis: descriptio (et nomen) in tabula perspicuitatis nunc linguam interfaciei sequuntur.
- 1.2.1 — 2026-10-22: titulus paginae nunc linguam interfaciei sequitur (<title> mutata lingua renovatur).

- 1.1.0 — 2026-10-14: Exemplar tutum et notatio datorum (fff-kit).

- 1.0.0 — 2026-10-12: versio et dies ultimae renovationis in applicatione ostenduntur
- Round 7: calculator cosmologicus nunc etiam factorem scalae, distantiam luminositatis et distantiam diametri angularis praebet (RO/EN); magnitudo fasciculi a ~616 KB ad ~461 KB reducta est octo declarationibus @font-face non usitatis remotis (Barlow 300/500/300 italic et JetBrains Mono 300), comparatione imaginum tabulae et enumeratione litterarum computatarum comprobata; sine iactura contentus.
- Additus est calculator cosmologicus sine retiaculo; remotum est excessus horizontalis 2 px (linea separans); tituli decorativi natantes in capite nunc contentus generatus sunt (non iam fluctuationes contrastus in axe-core efficiunt); CSP: `script-src` in SHA-256 haso fundatum, sine `'unsafe-inline'`.
- Numerus galaxiarum nunc constans est: 1D et 2D = 112, 3D et catalogus totus = 118 (antea tabula "115+" et caput 118 dicebat).
- Addita est nota visibilis paginam solum ad exhibendum esse et versiones incipere interrete egere.
- Contentus principalis in `<main>` est, elementa decorativa a lectoribus tabulae celantur, tabula comparativa et tabellae tabulam in 360 px non iam excedunt, et contrastus titulorum obscuratorum auctus est; axe-core: 0 violationes in 1280 et 360 px.
- Recordum MoM-z14 (z = 14.44) formulatum manet "ad diem catalogi (Maius 2026)"; in investigatione diei 11.10.2026 nullam confirmationem spectroscopicam posteriorem quae id superet invenimus, sed formula cum die consulto servata est. Fontes die 11.10.2026 comprobati: arXiv 2505.11263 (Naidu et al.).

## Licentia

MIT — vide fasciculum LICENSE

## Recensio

Recensio: 2026-10-10; circuitus 3: 2026-10-11 — adfirmationes caducae ("recordum JWST 2026") reformulatae sunt "ad diem catalogi (Maius 2026)" cum fonte; remota est relatio ad "Zenodo DOI" ex descriptione 3D (applicatio 3D DOI non habet).

## Auctor

Alexio — Alexandru-Ionuț Chiuță, nexus: alexio@trom.tf. Pes paginae etiam ad Centrul StrING nectit.

## Summarium

Pagina introitus in uno fasciculo pro serie "Universum Observabile", quae versiones eius 1D, 2D et 3D (axis radialis, tabula plana, visio WebGL in spatio vero) cum nexibus incipiendi et exemplaribus GitHub exhibet et comparat, in 8 linguis, praeterea parvum calculatorem cosmologicum sine retiaculo (rubrum displacementum ad tempus retrospectivum et distantiam comobilem). Localiter solam electionem linguae servat et nullas petitiones retis automaticas facit; nexus incipiendi et exemplarium paginas externas aperiunt.

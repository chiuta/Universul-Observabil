# Observebla Universo — 1D · 2D · 3D

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.2.3 · **Laste ĝisdatigita:** 22 novembro 2026

**Stato:** stabila · **Senrete:** kompleta (unu sola dosiero; la tri aplikaĵoj estas lanĉataj per la ligiloj)

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Alirpaĝo, kiu prezentas kaj komparas la tri versiojn (1D, 2D, 3D) de la bildigo de la observebla Universo.

**Rete:** https://chiuta.github.io/Universul-Observabil/

![Ekranbildo](screenshot.en.png)

## Kio ĝi estas

Tiu ĉi HTML-dosiero estas la centra paĝo de la serio "Observebla Universo": ĝi ne enhavas la bildigojn mem (ĝi havas nur malgrandan senretan kosmologian kalkulilon), sed prezentas ilin, komparas ilin kaj ligas al ili. La tri versioj, kiel priskribitaj en la paĝo:

- 1D (v2.1.9, "Radiusa Akso"): 112 galaksioj sur unu sola akso, kun kvar aksaj reĝimoj (reveno-tempo, kunmova distanco, ruĝenŝoviĝo z, skala faktoro); ĉirkaŭ 160 KB.
- 2D (v6.2.8, "Plata Mapo"): 12 kosmaj horizontoj, adapta zomado, konstanta ligilo kun stato, kvizo kun poentartabelo; ĉirkaŭ 550 KB.
- 3D (v2.2.9, "Reala Spaco"): realaj koordinatoj RA/Dec, ΛCDM-kosmologio, elektilo de H₀ (Planck 67.4 kontraŭ SH0ES 73.0), WebGL kun Three.js r128; ĉirkaŭ 1 MB.

La paĝo citas katalogon ĝisdatigitan en majo 2026 kaj MoM-z14 (z = 14.44, spektroskopie konfirmita per JWST; Naidu et al. 2025) kiel la distancan rekordon **laŭ la dato de la katalogo (majo 2026)**; ni ne garantias, ke ĝi restas la rekordo poste. La supraj nombroj estas tiuj deklaritaj de la paĝo, ne kontrolitaj ĉi tie.

## Funkcioj

- "Kiom malproksime, kiom antaŭ longe?": senreta kosmologia kalkulilo (z inter 0 kaj 20, H₀ = 67.4 Planck aŭ 73.0 SH0ES), kiu donas la revenan tempon, la kunmovan distancon, la aĝon de la Universo dum la elsendo, la skalan faktoron a = 1/(1+z), la lumecan distancon D_L = (1+z)·D_C kaj la angulan diametran distancon D_A = D_C/(1+z) (D_L kaj D_A sekvas el la difinoj; ĉe z = 1: D_L = 22.19 Gly, D_A = 5.55 Gly); plata ΛCDM-modelo kun Ωm = 0.315, radiado neglektita (indikaj valoroj; kontrolitaj per sendependa integralado, ekz. z = 1 → 7.95 Gyr kaj 3.40 Gpc ĉe H₀ = 67.4).
- Prezento de la tri versioj, kun butonoj "Lanĉi" kaj ligiloj al la kopioj en GitHub ("GitHub mirror").
- Kompara tabelo laŭ kategorioj (bildigo, kosmologio, UX kaj eksportado, teknika) por 1D / 2D / 3D.
- Lingvoelektilo (RO, EN, FR, IT, ES, PT, DE, HU) en la angulo de la paĝo.
- Ligiloj al Buy Me a Coffee.

- **Unuigita esploranto 1D · 2D · 3D** (v2.0): la katalogo de 112 objektoj el la aplikaĵo 1D estas enkonstruita en la paĝon; elektu galaksion en iu ajn el la tri vidoj (reveno-akso, mapo RA/distanco, rotacianta 3D-nubo kun realaj RA/Dec) aŭ el la listo kaj ĝi estas elstarigita en la aliaj du, kun la sama kosmologia kalkulilo kiel en la sekcio Kalkulilo. La karto komparas du modelojn (Planck 2018, H₀ = 67.4 kontraŭ SH0ES, H₀ = 73.0) kaj montras la diferencojn; la kalkulilo havas komparan reĝimon kun la sama tabelo. La ligiloj al 1D kaj 2D portas la elektitan galaksion; 3D malfermiĝas sen elekto (la aplikaĵo 3D ankoraŭ ne havas ligilon al galaksio). Konstanta ligilo `#x=<number>`.

## Uzogvido

1. Legu la prezenton kaj la komparan tabelon por elekti version.
2. Premu "🔭 Lanĉi 3D (rekomendita)", "🌐 Versio 2D" aŭ "📡 Versio 1D"; ĉiu malfermiĝas en nova langeto ĉe alexio.tf.
3. Alternative, uzu la ligilojn "GITHUB MIRRORS" 1D / 2D / 3D al la kopioj ĉe chiuta.github.io.
4. Ŝanĝu la lingvon per la butono EN / RO.

## Privateco kaj reto

- En `localStorage` estas konservita nur la elektita lingvo (`universul-observabil.lang`).
- La paĝo faras neniujn aŭtomatajn retajn petojn (neniu `fetch`, neniuj eksteraj skriptoj aŭ stiloj). La ligiloj kondukas, post alklako, al alexio.tf, chiuta.github.io, Buy Me a Coffee kaj la partneraj retejoj montritaj en la piedlinio (inkluzive de centrulstring.ro).
- La lanĉitaj versioj estas apartaj aplikaĵoj kun siaj propraj politikoj; ili ne estas analizitaj ĉi tie.

## Loka funkciado / senrete

Elŝutu `index.html` kaj malfermu ĝin en retumilo: la paĝo montriĝas sen interreto, sed la lanĉaj butonoj kaj la kopioj postulas konekton, ĉar ili montras al paĝoj gastigitaj interrete.

## Grandoj de la katalogoj tra la serio (2.0.1)

- **Nombroj.** Centro: 112 eroj (kopio de la katalogo 1D, identa). 1D: 112. 2D: 112 (111 galaksioj + la CMB-horizonto; kelkaj tekstoj diras 111). 3D: 118 ("pli ol 115" en la priskriboj). La nombroj malsamas ĉar la katalogoj estas apartaj, ne pro nombra eraro.
- **Ne unuigita.** 3D havas propran katalogon kun alia strukturo (RA en horoj, aliaj nomoj kaj skribmanieroj), do ĝiaj nomoj nur parte kongruas kun 1D/2D. Kunfando en unu komunan dosieron ne estis farita: ĉiu aplikaĵo estas unu senreta dosiero sen komuna konstrupaŝo, kaj kunfando ŝanĝus datumojn en tri aplikaĵoj sen maniero validigi ilin ĉi tie. Signalita al la aŭtoro.
- **Konflikto 1D ↔ 2D (solvita la 2026-10-28; fontoj kaj formuloj en `docs/DISCREPANTE.md` de la centro).** La 8 distancoj (NGC 1132, IC 310, 3C 48, Abell 370, CL 0024+1654, SDSS J1004+4112, IC 4296, Abell 1689) nun sekvas unu konvencion en ambaŭ aplikaĵoj: d = lb = lookback(z), en Mly, plata ΛCDM Planck 2018 (H₀ = 67.4, Ωm = 0.315), kun z konfirmita de almenaŭ 2 fontoj; 2D adoptis la valorojn de 1D (330, 270, 4150, 4200, 4400, 10050, 180, 2330). La ruĝenŝoviĝo de Andromedo (M31) estas −0.001 en ambaŭ (M31 estas ŝovita al blua, −301 km/s). La etikedo "Perseus (BCG IC 310)" fariĝis "IC 310 (Perseus)": IC 310 ne estas la plej hela galaksio de la amaso (tio estas NGC 1275, aparta ero).

## Realaj versioj kaj malkongruoj (2.1.0)

- **La etikedoj de la kartoj** ("v2.1.0 · 112", "v6.2.0 · 112", "v2.1.0 · 118") ne plu estas malfreŝaj tradukŝlosiloj: la nombroj venas de unu konstanto (`UO_APPS`), kontrolita de `tests/versions.test.mjs` kontraŭ `application-version` en la deponejoj 1D/2D/3D kaj kontraŭ la realaj nombroj de eroj.
- **La kopio de la katalogo** en la centro estas komparita kun 1D (kampoj `n, ra, dec, d, t, z, lb`): identa.
- **La malkongruoj 1D ↔ 2D** (8 distancoj kaj la signo de z de Andromedo) nun estas en generita tabelo, `docs/DISCREPANTE.md` (`node tools/compare-catalogs.mjs <1D> <2D> --md docs/DISCREPANTE.md`). **Neniu valoro estis elektita:** NED/SIMBAD ne estis atingeblaj en la seanco. La tabelo montras ankaŭ internan aritmetikan kontrolon (la valoroj de 1D kongruas kun la reveno-tempo kalkulita el la propra z de la katalogo; tiuj de 2D ne), kiu **ne estas fonto**.
- **Kunfando de la katalogoj en unu komunan dosieron: ne farita**; ĝi postulus elekti unu el la konfliktantaj valoroj.

## Historio / Ŝanĝprotokolo

### 2.1.2 — 2026-10-28
- La kopio de la centro sekvas 1D (7 distancoj, NGC 1277, "Abell 2744 (Pandora)"); `docs/DISCREPANTE.md` regenerita; `tests/catalog-consistency.test.mjs` etendita (fontoj, neŝanĝitaj eroj, kontrolo z > 0.01); la kartoj montras 1D 2.1.2 / 2D 6.2.2 / 3D 2.1.1.


### 2.1.1 — 2026-10-28
- Korektoj de la katalogo: la kopio de la centro sekvas 1D (etikedo "IC 310 (Perseus)"); la 8 distancoj kaj la signo de z de Andromedo estas solvitaj kun fontoj en `docs/DISCREPANTE.md` (generilo `tools/compare-catalogs.mjs`); nova testo `tests/catalog-consistency.test.mjs`; la kartoj montras 1D 2.1.1 / 2D 6.2.1 / 3D 2.1.1.


### 2.1.0 — 2026-10-27
- Etikedoj kun la reala versio, versia testo, `docs/DISCREPANTE.md`.


### 2.0.0 — 2026-10-26
- Unuigita esploranto 1D·2D·3D kun sinkrona elekto kaj komparo de du modeloj (Planck ↔ SH0ES), ankaŭ en la kalkulilo.

### 1.2.8 — 2026-10-23
- `prefers-reduced-motion` nun estas respektata ankaŭ de la animacioj en JavaScript (nebulozo, steltremeto, klakpartikloj, tajpefekto, klino de karto, sekvo de kursoro, nombrilo); antaŭe nur la CSS-animacioj estis reduktitaj.
- Kosma kalkulilo: nur simplaj decimalaj nombroj estas akceptataj (`0x10`, `1e1`, `0b11` ne plu estas legataj kiel nombroj).
- Sur tuŝekranoj (`pointer: coarse`) ligiloj, lingvoelektilo, ĉipoj kaj langetoj havas tuŝcelon de 44 px.

### 1.2.7 — 2026-10-23
- fff-kit 1.2.0: la lingvo nun estas konservata sub `universul-observabil.lang`; la malnova ŝlosilo `uo_lang` estas aŭtomate migrata ĉe la ekfunkcio (ankaŭ post importo de malnova rezervkopio .fff.json). La versia teksto en la piedlinio nun sekvas la version en ĉiu lingvo.

### 1.2.5 — 2026-10-22
- fff-kit 1.1.4: tuŝceloj kaj minimuma grando de teksto; tuŝceloj/teksto korektitaj

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking.

### 1.2.3 — 2026-10-22
- Poŝtelefono: la teksto estas almenaŭ 12 px kaj butonoj kaj kampoj havas pli grandajn tuŝcelojn sur mallarĝaj ekranoj.

- 1.2.2 — 2026-10-22: Tradukkorekto: la priskribo (kaj nomo) en la travidebla panelo nun sekvas la interfacan lingvon.
- 1.2.1 — 2026-10-22: la paĝtitolo nun sekvas la interfacan lingvon (<title> ĝisdatiĝas je lingvoŝanĝo).

- 1.1.0 — 2026-10-14: Sekurkopio kaj etikedado de datumoj (fff-kit).

- 1.0.0 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo
- Round 7: la kosmologia kalkulilo nun donas ankaŭ la skalan faktoron, la lumecan distancon kaj la angulan diametran distancon (RO/EN); la dosiergrando estis reduktita de ~616 KB al ~461 KB per forigo de 8 neuzataj deklaroj @font-face (Barlow 300/500/300 italic kaj JetBrains Mono 300), kontrolite per komparo de ekranbildoj kaj enumerado de la kalkulitaj tiparoj; sen perdo de enhavo.
- Aldonita la senreta kosmologia kalkulilo; forigita la horizontala superfluo de 2 px (la disiga linio); la ornamaj flosantaj etikedoj en la kapo nun estas generita enhavo (ili ne plu kaŭzas kontrastajn fluktuojn en axe-core); CSP: `script-src` bazita sur SHA-256-haketo, sen `'unsafe-inline'`.
- La nombro de galaksioj nun estas konsekvenca: 1D kaj 2D = 112, 3D kaj la tuta katalogo = 118 (antaŭe la tabelo diris "115+" kaj la kapo 118).
- Aldonita videbla noto, ke la paĝo estas nur por prezento kaj ke lanĉo de la versioj postulas interreton.
- La ĉefa enhavo estas en `<main>`, la ornamaj elementoj estas kaŝitaj for de ekranlegiloj, la kompara tabelo kaj la langetoj ne plu superfluas la ekranon ĉe 360 px, kaj la kontrasto de la malintensigitaj etikedoj estis pliigita; axe-core: 0 malobservoj ĉe 1280 kaj 360 px.
- La rekordo MoM-z14 (z = 14.44) restas formulita "laŭ la dato de la katalogo (majo 2026)"; en la serĉo de 11.10.2026 ni trovis neniun pli postan spektroskopan konfirmon, kiu superas ĝin, sed la datita formulo estis intence konservita. Fontoj kontrolitaj la 11.10.2026: arXiv 2505.11263 (Naidu et al.).

## Licenco

MIT — vidu la dosieron LICENSE

## Revizio

Revizio: 2026-10-10; ronda 3: 2026-10-11 — pereeblaj asertoj ("JWST-rekordo 2026") reformulitaj "laŭ la dato de la katalogo (majo 2026)" kun la fonto; forigita la referenco al "Zenodo DOI" el la priskribo de 3D (la aplikaĵo 3D ne havas DOI).

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf. La piedlinio de la paĝo ligas ankaŭ al Centrul StrING.

## Resumo

Unudosiera alirpaĝo por la serio "Observebla Universo", kiu prezentas kaj komparas ĝiajn versiojn 1D, 2D kaj 3D (radiusa akso, plata mapo, WebGL-vido en reala spaco) kun lanĉaj ligiloj kaj GitHub-kopioj, en 8 lingvoj, plus malgrandan senretan kosmologian kalkulilon (ruĝenŝoviĝo al reveno-tempo kaj kunmova distanco). Ĝi konservas loke nur la lingvoelekton kaj faras neniujn aŭtomatajn retajn petojn; la lanĉaj kaj kopiaj ligiloj malfermas eksterajn paĝojn.

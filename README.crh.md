# Közetilebilgen Kâinat — 1D · 2D · 3D

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Nusha:** 2.2.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** sabit · **Oflayn:** tam (bir dosye; üç ilova bağlantılardan açıla)

Arayüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Közetilebilgen Kâinat körsetmesiniñ üç nushasını (1D, 2D, 3D) tanıtqan ve qıyaslağan baş saife.

**Canlı:** https://chiuta.github.io/Universul-Observabil/

![Ekran körünişi](screenshot.en.png)

## Bu ne

Bu HTML dosyesi "Közetilebilgen Kâinat" serianıñ merkez saifesidir: körsetmelerniñ ozlerini ihtiva etmey (sadece kiçkene oflayn kosmologiya hesaplağıcı bar), olarnı tanıta, qıyaslay ve olarğa bağlantı bere. Saifede tasvirlengeni kibi üç nusha:

- 1D (v2.1.9, "Radial Ok"): bir oqta 112 galaktika, dört ok rejimi ile (kerige baqış vaqıtı, birlikte areketlengen, qızılğa qaymaq z, ölçek çarpanı); taqriben 160 KB.
- 2D (v6.2.8, "Yassı Harita"): 12 kosmik ufuq, adaptiv yaqınlaştırma, vaziyetli daimiy bağlantı, liderler cedveli ile viktorina; taqriben 550 KB.
- 3D (v2.2.9, "Aqiqiy Fezaya"): aqiqiy RA/Dec koordinatları, ΛCDM kosmologiyası, H₀ saylağıcı (Planck 67,4 ve SH0ES 73,0), Three.js r128 ile WebGL; taqriben 1 MB.

Saife may 2026'de yañartılğan katalogını ve mesafe rekordı olaraq **katalog tarihi boyunca (may 2026)** MoM-z14'nı (z = 14,44, JWST ile spektroskopik olaraq tasdiqlengen; Naidu ve digerleri, 2025) körsete; keyin rekord olaraq qalacağına kefillik bermeymiz. Yuqarıdaki raqamlar saifeniñ beyan etkenleridir, bu yerde tekşerilmegen.

## İmkânlar

- "Ne qadar uzaq, ne vaqıt evel?": kerige baqış vaqıtını, birlikte areketlengen mesafeni, nur saçılğan anda Kâinatnıñ yaşını, ölçek çarpanını a = 1/(1+z), parlaqlıq mesafesini D_L = (1+z)·D_C ve açısal çap mesafesini D_A = D_C/(1+z) bergen oflayn kosmologiya hesaplağıcı (z 0 ile 20 arasında, H₀ = 67,4 Planck yaki 73,0 SH0ES) (D_L ve D_A tarifnen çıqa; z = 1 olğanda: D_L = 22,19 mlrd. yarıq yılı, D_A = 5,55 mlrd. yarıq yılı); Ωm = 0,315 ile yassı ΛCDM modeli, şua etilüv ğayrı esaplı sayılğan (işaret içün qıymetler; bağımsız integratsiya ile tekşerilgen, meselâ H₀ = 67,4 olğanda z = 1 → 7,95 mlrd. yıl ve 3,40 Gpk).
- Üç nushanıñ tanıtması, "Launch" tuğmeleri ve GitHub nusxalarına bağlantılar ("GitHub mirror") ile.
- 1D / 2D / 3D içün kategoriyalar boyunca (körsetme, kosmologiya, UX ve ihraç, teknik) qıyaslav cedveli.
- Saifeniñ köşesinde til saylağıcı (RO, EN, FR, IT, ES, PT, DE, HU).
- Buy Me a Coffee bağlantıları.

- **Birleşken 1D · 2D · 3D közetici** (v2.0): 1D ilovasındaki 112 cisimli katalog saifege kirsetilgen; üç körünişniñ er birinde (kerige baqış oqı, RA/mesafe haritası, aqiqiy RA/Dec ile aylanğan 3D bulut) yaki cedveldeñ bir galaktika saylañız, o digerlerinde ayırıla; Hesaplağıc bölümindeki ayni kosmologiya hesaplağıcı ile. Kartoçka eki modelni (Planck 2018, H₀ = 67,4 ve SH0ES, H₀ = 73,0) qıyaslay ve farqlarnı köstere; hesaplağıcta ayni cedvelli qıyaslav rejimi bar. 1D ve 2D bağlantıları saylanğan galaktikanı alıp bara; 3D saylavsız açıla (3D ilovasında galaktika bağlantısı tâki yoq). Daimiy bağlantı `#x=<sayı>`.

## Qullanıcı qılavuzı

1. Nusha saylamaq içün tanıtmanı ve qıyaslav cedvelini oquñız.
2. "🔭 Launch 3D (recommended)", "🌐 2D version" yaki "📡 1D version" tuğmesine basıñız; er biri alexio.tf üzerinde yañı sekmede açıla.
3. Yaki chiuta.github.io üzerindeki nusxalarğa "GITHUB MIRRORS" 1D / 2D / 3D bağlantılarını qullanıñız.
4. Tilni EN / RO tuğmesi ile deñiştiriñiz.

## Mahremiylik ve ağ

- `localStorage`'de sadece saylanğan til (`universul-observabil.lang`) saqlana.
- Saife eç bir avtomatik ağ talabını yapmay (`fetch` yoq, tış skriptler yaki stiller yoq). Bağlantılar, basılğanda, alexio.tf, chiuta.github.io, Buy Me a Coffee ve alt malümatta körsetilgen şerik saytlarğa (centrulstring.ro da dahil) alıp bara.
- Açılğan nushalar öz siyasetleri olğan ayrı ilovalardır; bu yerde tahlil etilmegenler.

## Yerlide / oflayn çalıştırmaq

`index.html` dosyesini yükleñiz ve brauzerde açıñız: saife internetsiz körsetile, amma açuv tuğmeleri ve ayna nusxalar bağlantı talap ete, çünki olar onlayn yerleştirilgen saifelerge işaret ete.

## Seriya boyunca katalog ölçüleri (2.0.1)

- **Sayılar.** Merkez: 112 yazı (1D katalogınıñ ayni nusxası). 1D: 112. 2D: 112 (111 galaktika + CMB ufuğı; bazı metinlerde 111 yazıla). 3D: 118 (tasvirlerde "115'ten çoq"). Sayılar katalogları ayrı olğanı içün ayrıla, sayuv yañlışlığı içün degil.
- **Birleştirilmegen.** 3D'niñ başqa yapıda öz katalogı bar (RA saatlerde, başqa adlar ve yazılışlar), onıñ içün adları 1D/2D ile sadece qısmen kele. Bir ortaq dosyege birleştirüv yapılmadı: er ilova ortaq qurmaq adımı olmağan bir oflayn dosyedir ve birleştirüv üç ilovadaki malümatnı bu yerde tekşermek imkânı olmadan deñiştirir edi. Müellifke belgilengen.
- **1D ↔ 2D qarşılığı (2026-10-28 tarihinde çezilgen; menbalar ve formulalar merkeziñ `docs/DISCREPANTE.md` dosyesinde).** 8 mesafe (NGC 1132, IC 310, 3C 48, Abell 370, CL 0024+1654, SDSS J1004+4112, IC 4296, Abell 1689) endi eki ilovada da bir qaideni tuta: d = lb = lookback(z), Mly ile, yassı ΛCDM Planck 2018 (H₀ = 67,4, Ωm = 0,315), z eñ az 2 menba ile tasdiqlengen; 2D 1D qıymetlerini qabul etti (330, 270, 4150, 4200, 4400, 10050, 180, 2330). Andromedanıñ (M31) qızılğa qaymağı ikisinde de −0,001'dir (M31 kökke qaymış, −301 km/san.). "Perseus (BCG IC 310)" yarlığı "IC 310 (Perseus)" oldı: IC 310 topluqnıñ eñ parlaq galaktikası degil (o NGC 1275'tir, ayrı yazı).

## Aqiqiy nushalar ve farqlar (2.1.0)

- **Kartoçka yarlıqları** ("v2.1.0 · 112", "v6.2.0 · 112", "v2.1.0 · 118") endi eskirgen tercime açarları degil: sayılar bir sabitten (`UO_APPS`) ala, onı `tests/versions.test.mjs` 1D/2D/3D depolarındaki `application-version` ile ve aqiqiy yazı sayıları ile tekşere.
- Merkezdeki **katalog nusxası** 1D ile qıyaslandı (`n, ra, dec, d, t, z, lb` sahaları): ayni.
- **1D ↔ 2D farqları** (8 mesafe ve Andromeda z işareti) endi yaratılğan cedvelde, `docs/DISCREPANTE.md` dosyesinde (`node tools/compare-catalogs.mjs <1D> <2D> --md docs/DISCREPANTE.md`). **Eç bir qıymet saylanmadı:** NED/SIMBAD seansta erişilmez edi. Cedvel ayrıca içki aritmetik tekşerüvni de köstere (1D qıymetleri katalogınıñ öz z'inden esaplanğan kerige baqış ile kele; 2D'ler kelmey), bu **menba degil**.
- **Kataloglarnı bir ortaq dosyege birleştirüv: yapılmadı**; qarşı qıymetlerden birini saylamaq kerek olur edi.

## Tarih / Deñişiklikler jurnalı

### 2.1.2 — 2026-10-28
- Merkez nusxası 1D'ni ardınca bara (7 mesafe, NGC 1277, "Abell 2744 (Pandora)"); `docs/DISCREPANTE.md` yañıdan yaratıldı; `tests/catalog-consistency.test.mjs` kenişletildi (menbalar, deñişmegen yazılar, z > 0,01 denetimi); kartoçkalar 1D 2.1.2 / 2D 6.2.2 / 3D 2.1.1 köstere.


### 2.1.1 — 2026-10-28
- Katalog tüzetmeleri: merkez nusxası 1D'ni ardınca bara (yarlıq "IC 310 (Perseus)"); 8 mesafe ve Andromeda z işareti `docs/DISCREPANTE.md` içinde menbalarnen çezildi (yaratıcı `tools/compare-catalogs.mjs`); yañı sınav `tests/catalog-consistency.test.mjs`; kartoçkalar 1D 2.1.1 / 2D 6.2.1 / 3D 2.1.1 köstere.


### 2.1.0 — 2026-10-27
- Aqiqiy nushalı yarlıqlar, nusha sınavı, `docs/DISCREPANTE.md`.


### 2.0.0 — 2026-10-26
- Eşzamanlı saylavlı ve eki modelni qıyaslavlı (Planck ↔ SH0ES) birleşken 1D·2D·3D közetici; hesaplağıcta da.

### 1.2.8 — 2026-10-23
- `prefers-reduced-motion` endi JavaScript animatsiyalarında da inobatqa ala (tumanlıq, yıldız alanınıñ parıldavı, basuv zerreleri, yazuv effekti, kartoçka eğilişi, imleç ardınca barmaq, sayğıç); evelce sadece CSS animatsiyaları azaltıla edi.
- Kosmik hesaplağıç: sadece añlatqan onluq sayılar qabul etile (`0x10`, `1e1`, `0b11` endi sayı olaraq oqulmay).
- Tuş ekranlarında (`pointer: coarse`) bağlantılar, til saylağıcı, çiplar ve sekmeler 44 px tuş nişanına malik.

### 1.2.7 — 2026-10-23
- fff-kit 1.2.0: til endi `universul-observabil.lang` açarı altında saqlana; eski `uo_lang` açarı başlanğıçta avtomatik köçürile (eski .fff.json yedek nusxası ithal etilgeninden soñ da). Alt malümattaki nusha metni endi er tilde nushanı ardınca bara.

### 1.2.5 — 2026-10-22
- fff-kit 1.1.4: tuş nişanları ve eñ küçük metin ölçüsi; tuş nişanları/metin tüzetildi

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 tekrarlav, clickjacking'ten qorçalav.

### 1.2.3 — 2026-10-22
- Mobil: metin eñ az 12 px'tir ve tar ekranlarda tuğmeler ile sahalar büyük tuş nişanlarına malik.

- 1.2.2 — 2026-10-22: Tercime tüzetmesi: şeffaflıq panelindeki tasvir (ve ad) endi arayüz tilini ardınca bara.
- 1.2.1 — 2026-10-22: saife serlevası endi arayüz tilini ardınca bara (til deñişkende <title> yañartıla).

- 1.1.0 — 2026-10-14: Yedekleme ve malümatnı yarlıqlav (fff-kit).

- 1.0.0 — 2026-10-12: nusha ve soñki yañartma tarihi ilovada körsetile
- 7-nci devir: kosmologiya hesaplağıcı endi ölçek çarpanını, parlaqlıq mesafesini ve açısal çap mesafesini de bere (RO/EN); dosye ölçisi qullanılmağan 8 @font-face beyanını (Barlow 300/500/300 italic ve JetBrains Mono 300) çıqarıp ~616 KB'tan ~461 KB'a tüşürildi, ekran körünişlerini qıyaslav ve esaplanğan şriftlerniñ sayımı ile tekşerildi; mündericeniñ yoğalması yoq.
- Oflayn kosmologiya hesaplağıcı qoşuldı; 2 px'lik yatay taşuv (ayırıcı çızıq) çıqarıldı; başlıqtaki bezek yüzüvçi yarlıqlar endi yaratılğan mündericedir (axe-core'da kontrast deñişmelerine sebep olmaylar); CSP: `script-src` SHA-256 hash'ine dayana, `'unsafe-inline'` yoq.
- Galaktikalar sayısı endi tutarlı: 1D ve 2D = 112, 3D ve umumiy katalog = 118 (evelce cedvelde "115+", serlevada 118 yazıla edi).
- Saifeniñ sadece tanıtma içün olğanı ve nushalarnı açmaq içün internet kerek olğanı aqqında körünüvli not qoşuldı.
- Baş münderice `<main>` içindedir, bezek unsurları ekran oquğıcılardan yaşırıldı, qıyaslav cedveli ve sekmeler 360 px'te endi ekrandan taşmay ve solğun yarlıqlarnıñ kontrastı artırıldı; axe-core: 1280 ve 360 px'te 0 bozuv.
- MoM-z14 rekordı (z = 14,44) "katalog tarihi boyunca (may 2026)" şeklinde qala; 11.10.2026 tarihli qıdırmada onı aşqan soñraki spektroskopik tasdiqlav tapılmadı, amma tarihli ifade bilip-bilip saqlandı. 11.10.2026'de tekşerilgen menbalar: arXiv 2505.11263 (Naidu ve digerleri).

## Lisenziya

MIT — LICENSE dosyesine baqıñız

## Denetim

Denetim: 2026-10-10; 3-nci devir: 2026-10-11 — tez eskirgen davalar ("JWST rekordı 2026") menbası ile "katalog tarihi boyunca (may 2026)" olaraq tekrar yazıldı; 3D tasvirinden "Zenodo DOI" işaretlemesi çıqarıldı (3D ilovasında DOI yoq).

## Müellif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: alexio@trom.tf. Saifeniñ alt malümatı ayrıca Centrul StrING'ge bağlantı bere.

## Hulâsa

"Közetilebilgen Kâinat" serianıñ bir dosyeli baş saifesi; 1D, 2D ve 3D nushalarını (radial ok, yassı harita, aqiqiy feza WebGL körünişi) açuv bağlantıları ve GitHub ayna nusxaları ile 8 tilde tanıta ve qıyaslay, ayrıca kiçkene oflayn kosmologiya hesaplağıcı bar (qızılğa qaymaqtan kerige baqış vaqıtına ve birlikte areketlengen mesafege). Yerlide sadece til saylavını saqlay ve eç bir avtomatik ağ talabını yapmay; açuv ve ayna bağlantıları tış saifelerni aça.

# Gözlemlenebilir Evren — 1D · 2D · 3D

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı · **Çevrimdışı:** tam (tek dosya; üç uygulama bağlantılardan başlatılır)

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Gözlemlenebilir Evren görselleştirmesinin üç sürümünü (1D, 2D, 3D) tanıtan ve karşılaştıran açılış sayfası.

**Canlı:** https://chiuta.github.io/Universul-Observabil/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

Bu HTML dosyası "Gözlemlenebilir Evren" serisinin merkez sayfasıdır: görselleştirmelerin kendisini içermez (yalnızca küçük bir çevrimdışı kozmoloji hesaplayıcısı vardır), onları tanıtır, karşılaştırır ve onlara bağlantı verir. Sayfada tanımlandığı şekliyle üç sürüm:

- 1D (v2.1.9, "Radyal Eksen"): tek bir eksen üzerinde 112 gökada, dört eksen kipiyle (geriye bakış süresi, birlikte hareketli, kırmızıya kayma z, ölçek çarpanı); yaklaşık 160 KB.
- 2D (v6.2.8, "Düz Harita"): 12 kozmik ufuk, uyarlanabilir yakınlaştırma, durumu içeren kalıcı bağlantı, liderlik tablolu sınav; yaklaşık 550 KB.
- 3D (v2.2.9, "Gerçek Uzay"): gerçek RA/Dec koordinatları, ΛCDM kozmolojisi, H₀ seçici (Planck 67,4 ve SH0ES 73,0), Three.js r128 ile WebGL; yaklaşık 1 MB.

Sayfa, Mayıs 2026'da güncellenen bir kataloğu ve mesafe rekoru olarak **katalog tarihi itibarıyla (Mayıs 2026)** MoM-z14'ü (z = 14,44, JWST ile spektroskopik olarak doğrulandı; Naidu ve diğerleri, 2025) anar; sonrasında rekor olarak kalacağını garanti etmiyoruz. Yukarıdaki rakamlar sayfanın beyan ettiği rakamlardır, burada doğrulanmamıştır.

## Özellikler

- "Ne kadar uzak, ne kadar önce?": geriye bakış süresini, birlikte hareketli mesafeyi, yayılma anındaki Evren yaşını, ölçek çarpanını a = 1/(1+z), parlaklık mesafesini D_L = (1+z)·D_C ve açısal çap mesafesini D_A = D_C/(1+z) veren çevrimdışı bir kozmoloji hesaplayıcısı (z 0 ile 20 arasında, H₀ = 67,4 Planck veya 73,0 SH0ES) (D_L ve D_A tanımlardan çıkar; z = 1'de: D_L = 22,19 milyar ışık yılı, D_A = 5,55 milyar ışık yılı); Ωm = 0,315 ile düz ΛCDM modeli, ışınım ihmal edilmiştir (gösterge niteliğinde değerler; bağımsız bir integrasyonla kontrol edildi, örn. H₀ = 67,4'te z = 1 → 7,95 milyar yıl ve 3,40 Gpc).
- Üç sürümün tanıtımı; "Launch" düğmeleri ve GitHub kopyalarına bağlantılar ("GitHub mirror").
- 1D / 2D / 3D için kategorilere göre (görselleştirme, kozmoloji, UX ve dışa aktarma, teknik) karşılaştırma tablosu.
- Sayfanın köşesinde dil seçici (RO, EN, FR, IT, ES, PT, DE, HU).
- Buy Me a Coffee bağlantıları.

- **Birleşik 1D · 2D · 3D gezgini** (v2.0): 1D uygulamasındaki 112 nesnelik katalog sayfaya gömülüdür; üç görünümden herhangi birinde (geriye bakış ekseni, RA/mesafe haritası, gerçek RA/Dec'li dönen 3B bulut) ya da listeden bir gökada seçin, diğer ikisinde vurgulanır; Hesaplayıcı bölümündeki aynı kozmoloji hesaplayıcısı kullanılır. Kart iki modeli (Planck 2018, H₀ = 67,4 ve SH0ES, H₀ = 73,0) karşılaştırır ve farkları gösterir; hesaplayıcıda aynı tabloyla bir karşılaştırma kipi vardır. 1D ve 2D bağlantıları seçilen gökadayı taşır; 3D seçimsiz açılır (3D uygulamasında henüz gökada bağlantısı yoktur). Kalıcı bağlantı `#x=<sayı>`.

## Kullanım kılavuzu

1. Bir sürüm seçmek için tanıtımı ve karşılaştırma tablosunu okuyun.
2. "🔭 Launch 3D (recommended)", "🌐 2D version" veya "📡 1D version" düğmesine basın; her biri alexio.tf üzerinde yeni bir sekmede açılır.
3. Alternatif olarak chiuta.github.io üzerindeki kopyalara giden "GITHUB MIRRORS" 1D / 2D / 3D bağlantılarını kullanın.
4. Dili EN / RO düğmesiyle değiştirin.

## Gizlilik ve ağ

- `localStorage` içinde yalnızca seçilen dil (`universul-observabil.lang`) saklanır.
- Sayfa hiçbir otomatik ağ isteği yapmaz (`fetch` yok, harici betik veya stil yok). Bağlantılar, tıklandığında alexio.tf, chiuta.github.io, Buy Me a Coffee ve alt bilgide gösterilen ortak sitelere (centrulstring.ro dahil) götürür.
- Başlatılan sürümler kendi politikalarına sahip ayrı uygulamalardır; burada incelenmemiştir.

## Yerel olarak / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın: sayfa internetsiz görüntülenir, ancak başlatma düğmeleri ve yansılar çevrimiçi barındırılan sayfalara işaret ettiğinden bağlantı gerektirir.

## Seri genelinde katalog boyutları (2.0.1)

- **Sayılar.** Merkez: 112 kayıt (1D kataloğunun aynı kopyası). 1D: 112. 2D: 112 (111 gökada + CMB ufku; bazı metinlerde 111 yazar). 3D: 118 (açıklamalarda "115'ten fazla"). Sayılar, bir sayım hatasından değil, katalogların ayrı olmasından dolayı farklıdır.
- **Birleştirilmemiş.** 3D'nin farklı bir yapıda kendi kataloğu vardır (RA saat cinsinden, başka adlar ve yazımlar), bu nedenle adları 1D/2D ile yalnızca kısmen örtüşür. Tek bir ortak dosyada birleştirme yapılmadı: her uygulama ortak bir derleme adımı olmayan tek bir çevrimdışı dosyadır ve birleştirme, üç uygulamadaki verileri burada doğrulama imkânı olmadan değiştirirdi. Yazara bildirilmek üzere işaretlendi.
- **1D ↔ 2D çelişkisi (2026-10-28'de çözüldü; kaynaklar ve formüller merkezin `docs/DISCREPANTE.md` dosyasında).** 8 mesafe (NGC 1132, IC 310, 3C 48, Abell 370, CL 0024+1654, SDSS J1004+4112, IC 4296, Abell 1689) artık iki uygulamada da tek bir kurala uyar: d = lb = lookback(z), Mly cinsinden, düz ΛCDM Planck 2018 (H₀ = 67,4, Ωm = 0,315), z en az 2 kaynakla doğrulanmış; 2D, 1D değerlerini benimsedi (330, 270, 4150, 4200, 4400, 10050, 180, 2330). Andromeda'nın (M31) kırmızıya kayması ikisinde de −0,001'dir (M31 maviye kaymıştır, −301 km/s). "Perseus (BCG IC 310)" etiketi "IC 310 (Perseus)" oldu: IC 310 kümenin en parlak gökadası değildir (o, ayrı bir kayıt olan NGC 1275'tir).

## Gerçek sürümler ve tutarsızlıklar (2.1.0)

- **Kart etiketleri** ("v2.1.0 · 112", "v6.2.0 · 112", "v2.1.0 · 118") artık eskimiş çeviri anahtarları değildir: sayılar tek bir sabitten (`UO_APPS`) gelir ve `tests/versions.test.mjs` tarafından 1D/2D/3D depolarındaki `application-version` ile ve gerçek kayıt sayılarıyla karşılaştırılarak denetlenir.
- Merkezdeki **katalog kopyası** 1D ile karşılaştırıldı (`n, ra, dec, d, t, z, lb` alanları): aynıdır.
- **1D ↔ 2D tutarsızlıkları** (8 mesafe ve Andromeda'nın z işareti) artık üretilmiş bir tabloda, `docs/DISCREPANTE.md` içindedir (`node tools/compare-catalogs.mjs <1D> <2D> --md docs/DISCREPANTE.md`). **Hiçbir değer seçilmedi:** NED/SIMBAD oturumda erişilebilir değildi. Tablo ayrıca dahili bir aritmetik denetim gösterir (1D değerleri kataloğun kendi z değerinden hesaplanan geriye bakış süresiyle uyuşur; 2D değerleri uyuşmaz), bu **bir kaynak değildir**.
- **Katalogların tek bir ortak dosyada birleştirilmesi: yapılmadı**; çelişen değerlerden birini seçmeyi gerektirirdi.

## Geçmiş / Değişiklik günlüğü

### 2.1.2 — 2026-10-28
- Merkez kopyası 1D'yi izler (7 mesafe, NGC 1277, "Abell 2744 (Pandora)"); `docs/DISCREPANTE.md` yeniden üretildi; `tests/catalog-consistency.test.mjs` genişletildi (kaynaklar, değişmeyen kayıtlar, z > 0,01 denetimi); kartlar 1D 2.1.2 / 2D 6.2.2 / 3D 2.1.1 gösterir.


### 2.1.1 — 2026-10-28
- Katalog düzeltmeleri: merkez kopyası 1D'yi izler (etiket "IC 310 (Perseus)"); 8 mesafe ve Andromeda'nın z işareti `docs/DISCREPANTE.md` içinde kaynaklarla çözüldü (üreteç `tools/compare-catalogs.mjs`); yeni test `tests/catalog-consistency.test.mjs`; kartlar 1D 2.1.1 / 2D 6.2.1 / 3D 2.1.1 gösterir.


### 2.1.0 — 2026-10-27
- Gerçek sürümlü etiketler, sürüm testi, `docs/DISCREPANTE.md`.


### 2.0.0 — 2026-10-26
- Eşzamanlı seçimli ve iki modelli karşılaştırmalı (Planck ↔ SH0ES) birleşik 1D·2D·3D gezgini; hesaplayıcıda da.

### 1.2.8 — 2026-10-23
- `prefers-reduced-motion` artık JavaScript animasyonlarında da dikkate alınır (bulutsu, yıldız alanı pırıltısı, tıklama parçacıkları, yazma efekti, kart eğilmesi, imleç takibi, sayaç); önceden yalnızca CSS animasyonları azaltılıyordu.
- Kozmik hesaplayıcı: yalnızca düz ondalık sayılar kabul edilir (`0x10`, `1e1`, `0b11` artık sayı olarak okunmaz).
- Dokunmatik ekranlarda (`pointer: coarse`) bağlantılar, dil seçici, çipler ve sekmeler 44 px dokunma hedefine sahiptir.

### 1.2.7 — 2026-10-23
- fff-kit 1.2.0: dil artık `universul-observabil.lang` anahtarı altında saklanır; eski `uo_lang` anahtarı başlangıçta otomatik olarak taşınır (eski bir .fff.json yedeği içe aktarıldıktan sonra da). Alt bilgideki sürüm metni artık her dilde sürümü izler.

### 1.2.5 — 2026-10-22
- fff-kit 1.1.4: dokunma hedefleri ve en küçük metin boyutu; dokunma hedefleri/metin düzeltildi

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 yineleme, tıklama hırsızlığına (clickjacking) karşı koruma.

### 1.2.3 — 2026-10-22
- Mobil: metin en az 12 px'tir ve dar ekranlarda düğmeler ile alanlar daha büyük dokunma hedeflerine sahiptir.

- 1.2.2 — 2026-10-22: Çeviri düzeltmesi: şeffaflık panelindeki açıklama (ve ad) artık arayüz dilini izler.
- 1.2.1 — 2026-10-22: sayfa başlığı artık arayüz dilini izler (dil değişince <title> güncellenir).

- 1.1.0 — 2026-10-14: Yedekleme ve veri etiketleme (fff-kit).

- 1.0.0 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösterilir
- Tur 7: kozmoloji hesaplayıcısı artık ölçek çarpanını, parlaklık mesafesini ve açısal çap mesafesini de verir (RO/EN); kullanılmayan 8 @font-face bildirimi (Barlow 300/500/300 italic ve JetBrains Mono 300) kaldırılarak dosya boyutu ~616 KB'tan ~461 KB'a düşürüldü; ekran görüntüsü karşılaştırması ve hesaplanan yazı tiplerinin dökümüyle doğrulandı; içerik kaybı yok.
- Çevrimdışı kozmoloji hesaplayıcısı eklendi; 2 px'lik yatay taşma (ayırıcı çizgi) kaldırıldı; başlıktaki süs amaçlı yüzen etiketler artık üretilmiş içeriktir (axe-core'da kontrast dalgalanmalarına yol açmaz); CSP: `script-src` SHA-256 karmasına dayanır, `'unsafe-inline'` yok.
- Gökada sayısı artık tutarlı: 1D ve 2D = 112, 3D ve toplam katalog = 118 (önceden tabloda "115+", başlıkta 118 yazıyordu).
- Sayfanın yalnızca tanıtım amaçlı olduğu ve sürümleri başlatmak için internet gerektiği belirten görünür bir not eklendi.
- Ana içerik `<main>` içindedir, süs öğeleri ekran okuyuculardan gizlenmiştir, karşılaştırma tablosu ve sekmeler 360 px'te artık ekrandan taşmaz ve soluk etiketlerin kontrastı artırıldı; axe-core: 1280 ve 360 px'te 0 ihlal.
- MoM-z14 rekoru (z = 14,44) "katalog tarihi itibarıyla (Mayıs 2026)" ifadesiyle kalır; 11.10.2026 tarihli aramada onu aşan daha sonraki bir spektroskopik doğrulama bulunmadı, ancak tarihli ifade bilerek korundu. 11.10.2026'da kontrol edilen kaynaklar: arXiv 2505.11263 (Naidu ve diğerleri).

## Lisans

MIT — LICENSE dosyasına bakın

## Denetim

Denetim: 2026-10-10; tur 3: 2026-10-11 — çabuk eskiyen iddialar ("JWST rekoru 2026") kaynağıyla birlikte "katalog tarihi itibarıyla (Mayıs 2026)" olarak yeniden ifade edildi; 3D açıklamasından "Zenodo DOI" göndermesi kaldırıldı (3D uygulamasının DOI'si yoktur).

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf. Sayfa alt bilgisi ayrıca Centrul StrING'e bağlantı verir.

## Özet

"Gözlemlenebilir Evren" serisi için tek dosyalık bir açılış sayfası; 1D, 2D ve 3D sürümlerini (radyal eksen, düz harita, gerçek uzay WebGL görünümü) başlatma bağlantıları ve GitHub yansılarıyla 8 dilde tanıtır ve karşılaştırır; ayrıca küçük bir çevrimdışı kozmoloji hesaplayıcısı içerir (kırmızıya kaymadan geriye bakış süresine ve birlikte hareketli mesafeye). Yerel olarak yalnızca dil seçimini saklar ve hiçbir otomatik ağ isteği yapmaz; başlatma ve yansı bağlantıları harici sayfaları açar.

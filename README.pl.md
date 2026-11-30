# Obserwowalny Wszechświat — 1D · 2D · 3D

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.2.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** stabilna · **Offline:** pełny (jeden plik; trzy aplikacje uruchamia się z odnośników)

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Strona startowa, która przedstawia i porównuje trzy wersje (1D, 2D, 3D) wizualizacji obserwowalnego Wszechświata.

**Na żywo:** https://chiuta.github.io/Universul-Observabil/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Ten plik HTML jest stroną centralną serii „Obserwowalny Wszechświat”: nie zawiera samych wizualizacji (ma tylko mały kalkulator kosmologiczny offline), lecz je przedstawia, porównuje i odsyła do nich. Trzy wersje, tak jak opisuje je strona:

- 1D (v2.1.9, „Oś radialna”): 112 galaktyk na jednej osi, z czterema trybami osi (czas wsteczny, odległość współporuszająca się, przesunięcie ku czerwieni z, czynnik skali); ok. 160 KB.
- 2D (v6.2.8, „Płaska mapa”): 12 horyzontów kosmicznych, adaptacyjne powiększanie, trwały odnośnik ze stanem, quiz z tablicą wyników; ok. 550 KB.
- 3D (v2.2.9, „Przestrzeń rzeczywista”): rzeczywiste współrzędne RA/Dec, kosmologia ΛCDM, wybór H₀ (Planck 67.4 vs. SH0ES 73.0), WebGL z Three.js r128; ok. 1 MB.

Strona przywołuje katalog zaktualizowany w maju 2026 oraz MoM-z14 (z = 14.44, potwierdzony spektroskopowo za pomocą JWST; Naidu et al. 2025) jako rekord odległości **na dzień sporządzenia katalogu (maj 2026)**; nie gwarantujemy, że pozostaje on rekordem później. Powyższe dane są tymi, które deklaruje strona, i nie zostały tu zweryfikowane.

## Funkcje

- „Jak daleko, jak dawno?”: kalkulator kosmologiczny offline (z od 0 do 20, H₀ = 67.4 Planck lub 73.0 SH0ES), który podaje czas wsteczny, odległość współporuszającą się, wiek Wszechświata w chwili emisji, czynnik skali a = 1/(1+z), odległość jasnościową D_L = (1+z)·D_C oraz odległość z średnicy kątowej D_A = D_C/(1+z) (D_L i D_A wynikają z definicji; dla z = 1: D_L = 22.19 Gly, D_A = 5.55 Gly); płaski model ΛCDM z Ωm = 0.315, promieniowanie pominięte (wartości orientacyjne; sprawdzone niezależnym całkowaniem, np. z = 1 → 7.95 Gyr i 3.40 Gpc dla H₀ = 67.4).
- Prezentacja trzech wersji, z przyciskami „Uruchom” i odnośnikami do kopii na GitHubie („GitHub mirror”).
- Tabela porównawcza według kategorii (wizualizacja, kosmologia, UX i eksport, techniczne) dla 1D / 2D / 3D.
- Wybór języka (RO, EN, FR, IT, ES, PT, DE, HU) w rogu strony.
- Odnośniki do Buy Me a Coffee.

- **Ujednolicony eksplorator 1D · 2D · 3D** (v2.0): katalog 112 obiektów z aplikacji 1D jest wbudowany w stronę; wybierz galaktykę w dowolnym z trzech widoków (oś czasu wstecznego, mapa RA/odległość, obracająca się chmura 3D z rzeczywistymi RA/Dec) lub z listy, a zostanie ona podświetlona w dwóch pozostałych, z tym samym kalkulatorem kosmologicznym co w sekcji Kalkulator. Karta porównuje dwa modele (Planck 2018, H₀ = 67.4 vs. SH0ES, H₀ = 73.0) i pokazuje różnice; kalkulator ma tryb porównania z taką samą tabelą. Odnośniki do 1D i 2D przenoszą wybraną galaktykę; 3D otwiera się bez wyboru (aplikacja 3D nie ma jeszcze odnośnika do galaktyki). Trwały odnośnik `#x=<number>`.

## Instrukcja użytkownika

1. Przeczytaj prezentację i tabelę porównawczą, aby wybrać wersję.
2. Naciśnij „🔭 Launch 3D (recommended)”, „🌐 2D version” lub „📡 1D version”; każda otwiera się w nowej karcie na alexio.tf.
3. Ewentualnie użyj odnośników „GITHUB MIRRORS” 1D / 2D / 3D do kopii na chiuta.github.io.
4. Zmień język przyciskiem EN / RO.

## Prywatność i sieć

- W `localStorage` zapisywany jest tylko wybrany język (`universul-observabil.lang`).
- Strona nie wykonuje automatycznych żądań sieciowych (brak `fetch`, brak zewnętrznych skryptów i stylów). Po kliknięciu odnośniki prowadzą do alexio.tf, chiuta.github.io, Buy Me a Coffee oraz stron partnerów widocznych w stopce (w tym centrulstring.ro).
- Uruchamiane wersje to osobne aplikacje z własnymi zasadami; nie są tu analizowane.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce: strona wyświetla się bez internetu, ale przyciski uruchamiania i lustra wymagają połączenia, ponieważ wskazują strony hostowane online.

## Rozmiary katalogów w całej serii (2.0.1)

- **Liczby.** Hub: 112 wpisów (kopia katalogu 1D, identyczna). 1D: 112. 2D: 112 (111 galaktyk + horyzont CMB; niektóre teksty podają 111). 3D: 118 („ponad 115” w opisach). Liczby się różnią, ponieważ katalogi są osobne, a nie z powodu błędu w liczeniu.
- **Nieujednolicone.** 3D ma własny katalog o innej strukturze (RA w godzinach, inne nazwy i pisownie), więc jego nazwy tylko częściowo pokrywają się z 1D/2D. Scalenie w jeden wspólny plik nie zostało wykonane: każda aplikacja to pojedynczy plik offline bez wspólnego kroku budowania, a scalenie zmieniłoby dane w trzech aplikacjach bez możliwości ich tu zweryfikowania. Zgłoszone autorowi.
- **Konflikt 1D ↔ 2D (rozwiązany 2026-10-28; źródła i wzory w `docs/DISCREPANTE.md` hubu).** Wszystkie 8 odległości (NGC 1132, IC 310, 3C 48, Abell 370, CL 0024+1654, SDSS J1004+4112, IC 4296, Abell 1689) w obu aplikacjach stosuje teraz jedną konwencję: d = lb = lookback(z), w Mly, płaski ΛCDM Planck 2018 (H₀ = 67.4, Ωm = 0.315), z z potwierdzonym przez co najmniej 2 źródła; 2D przejęła wartości z 1D (330, 270, 4150, 4200, 4400, 10050, 180, 2330). Przesunięcie ku czerwieni Andromedy (M31) wynosi −0.001 w obu (M31 jest przesunięta ku niebieskiemu, −301 km/s). Etykieta „Perseus (BCG IC 310)” zmieniła się na „IC 310 (Perseus)”: IC 310 nie jest najjaśniejszą galaktyką gromady (jest nią NGC 1275, osobny wpis).

## Rzeczywiste wersje i rozbieżności (2.1.0)

- **Etykiety kart** („v2.1.0 · 112”, „v6.2.0 · 112”, „v2.1.0 · 118”) nie są już przestarzałymi kluczami tłumaczeń: liczby pochodzą z jednej stałej (`UO_APPS`), sprawdzanej przez `tests/versions.test.mjs` względem `application-version` w repozytoriach 1D/2D/3D oraz względem rzeczywistej liczby wpisów.
- **Kopia katalogu** w hubie została porównana z 1D (pola `n, ra, dec, d, t, z, lb`): identyczna.
- **Rozbieżności 1D ↔ 2D** (8 odległości i znak z Andromedy) są teraz w generowanej tabeli `docs/DISCREPANTE.md` (`node tools/compare-catalogs.mjs <1D> <2D> --md docs/DISCREPANTE.md`). **Nie wybrano żadnej wartości:** NED/SIMBAD były niedostępne w trakcie sesji. Tabela pokazuje także wewnętrzną kontrolę arytmetyczną (wartości 1D zgadzają się z czasem wstecznym obliczonym z własnego z katalogu; wartości 2D nie), która **nie jest źródłem**.
- **Scalenie katalogów w jeden wspólny plik: niewykonane**; wymagałoby wybrania jednej ze sprzecznych wartości.

## Historia / Dziennik zmian

### 2.1.2 — 2026-10-28
- Kopia w hubie podąża za 1D (7 odległości, NGC 1277, „Abell 2744 (Pandora)”); `docs/DISCREPANTE.md` wygenerowano ponownie; `tests/catalog-consistency.test.mjs` rozszerzono (źródła, niezmienione wpisy, audyt z > 0.01); karty pokazują 1D 2.1.2 / 2D 6.2.2 / 3D 2.1.1.


### 2.1.1 — 2026-10-28
- Poprawki katalogu: kopia w hubie podąża za 1D (etykieta „IC 310 (Perseus)”); 8 odległości i znak z Andromedy rozwiązano ze źródłami w `docs/DISCREPANTE.md` (generator `tools/compare-catalogs.mjs`); nowy test `tests/catalog-consistency.test.mjs`; karty pokazują 1D 2.1.1 / 2D 6.2.1 / 3D 2.1.1.


### 2.1.0 — 2026-10-27
- Etykiety z rzeczywistą wersją, test wersji, `docs/DISCREPANTE.md`.


### 2.0.0 — 2026-10-26
- Ujednolicony eksplorator 1D·2D·3D z synchronicznym wyborem i porównaniem dwóch modeli (Planck ↔ SH0ES), także w kalkulatorze.

### 1.2.8 — 2026-10-23
- `prefers-reduced-motion` jest teraz respektowane również przez animacje JavaScript (mgławica, migotanie pola gwiazd, cząsteczki po kliknięciu, efekt pisania, pochylanie kart, śledzenie kursora, licznik); wcześniej ograniczane były tylko animacje CSS.
- Kalkulator kosmiczny: akceptowane są tylko zwykłe liczby dziesiętne (`0x10`, `1e1`, `0b11` nie są już odczytywane jako liczby).
- Na ekranach dotykowych (`pointer: coarse`) odnośniki, wybór języka, chipy i karty mają cel dotyku 44 px.

### 1.2.7 — 2026-10-23
- fff-kit 1.2.0: język jest teraz zapisywany pod `universul-observabil.lang`; stary klucz `uo_lang` jest automatycznie migrowany przy uruchomieniu (także po zaimportowaniu starej kopii zapasowej .fff.json). Tekst wersji w stopce podąża teraz za wersją we wszystkich językach.

### 1.2.5 — 2026-10-22
- fff-kit 1.1.4: cele dotyku i minimalny rozmiar tekstu; poprawiono cele dotyku/tekst

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 z 600 000 iteracji, ochrona przed clickjackingiem.

### 1.2.3 — 2026-10-22
- Urządzenia mobilne: tekst ma co najmniej 12 px, a przyciski i pola mają większe cele dotyku na wąskich ekranach.

- 1.2.2 — 2026-10-22: Poprawka tłumaczenia: opis (i nazwa) w panelu przejrzystości podążają teraz za językiem interfejsu.
- 1.2.1 — 2026-10-22: tytuł strony podąża teraz za językiem interfejsu (<title> aktualizuje się przy zmianie języka).

- 1.1.0 — 2026-10-14: Kopia zapasowa i oznaczanie danych (fff-kit).

- 1.0.0 — 2026-10-12: wersja i data ostatniej aktualizacji są pokazywane w aplikacji
- Runda 7: kalkulator kosmologiczny podaje teraz także czynnik skali, odległość jasnościową i odległość z średnicy kątowej (RO/EN); rozmiar pliku zmniejszono z ~616 KB do ~461 KB przez usunięcie 8 nieużywanych deklaracji @font-face (Barlow 300/500/300 italic i JetBrains Mono 300), co zweryfikowano porównaniem zrzutów ekranu i wyliczeniem obliczonych czcionek; bez utraty zawartości.
- Dodano kalkulator kosmologiczny offline; usunięto 2-pikselowe przepełnienie poziome (linia separatora); dekoracyjne pływające etykiety w nagłówku są teraz treścią generowaną (nie powodują już wahań kontrastu w axe-core); CSP: `script-src` oparty na skrócie SHA-256, bez `'unsafe-inline'`.
- Liczba galaktyk jest teraz spójna: 1D i 2D = 112, 3D i cały katalog = 118 (wcześniej tabela podawała „115+”, a nagłówek 118).
- Dodano widoczną uwagę, że strona służy wyłącznie prezentacji i że uruchamianie wersji wymaga internetu.
- Główna treść znajduje się w `<main>`, elementy dekoracyjne są ukryte przed czytnikami ekranu, tabela porównawcza i karty nie wychodzą już poza ekran przy 360 px, a kontrast przygaszonych etykiet zwiększono; axe-core: 0 naruszeń przy 1280 i 360 px.
- Rekord MoM-z14 (z = 14.44) pozostaje sformułowany jako „na dzień sporządzenia katalogu (maj 2026)”; w wyszukiwaniu z 11.10.2026 nie znaleziono późniejszego potwierdzenia spektroskopowego, które by go przewyższało, lecz datowane sformułowanie zachowano celowo. Źródła sprawdzone 11.10.2026: arXiv 2505.11263 (Naidu et al.).

## Licencja

MIT — zob. plik LICENSE

## Audyt

Audyt: 2026-10-10; runda 3: 2026-10-11 — szybko dezaktualizujące się twierdzenia („rekord JWST 2026”) przeformułowano na „na dzień sporządzenia katalogu (maj 2026)” ze źródłem; usunięto odniesienie do „Zenodo DOI” z opisu 3D (aplikacja 3D nie ma DOI).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Stopka strony odsyła także do Centrul StrING.

## Podsumowanie

Jednoplikowa strona startowa serii „Obserwowalny Wszechświat”, przedstawiająca i porównująca jej wersje 1D, 2D i 3D (oś radialna, płaska mapa, widok przestrzeni rzeczywistej w WebGL) z odnośnikami uruchamiającymi i lustrami na GitHubie, w 8 językach, oraz mały kalkulator kosmologiczny offline (przesunięcie ku czerwieni na czas wsteczny i odległość współporuszającą się). Lokalnie zapisuje tylko wybór języka i nie wykonuje automatycznych żądań sieciowych; odnośniki uruchamiające i lustra otwierają strony zewnętrzne.

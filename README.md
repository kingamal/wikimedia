# Sezonowy rytm polskiej Wikipedii

Interaktywny dashboard pokazujący oglądalność polskiej Wikipedii w latach 2016–2026.
Praca przygotowana na **#BI_NGO 2026**, wolontariat analityczny na 25-lecie polskiej Wikipedii,
we współpracy ze Stowarzyszeniem Wikimedia Polska.

## Co zawiera

- **Sezonowość**: średnia oglądalność w poszczególnych miesiącach (2016–2025); kolorem wyróżnione miesiące powyżej średniej rocznej
- **Udział urządzeń**: dziesięcioletni trend: desktop, mobile web i aplikacja mobilna jako procent całego ruchu
- **Weryfikacja tezy o AI**: trend na tle dat wdrożenia ChatGPT i AI Overviews w Polsce
- **Trend długookresowy**: 130 miesięcy, od stycznia 2016 do października 2026
- **Porównanie z kontekstem**: ruch Wikipedii zestawiony z liczbą mieszkańców
  i internautów w Polsce, w skali indeksowej 2016 = 100
- **Mapa ciepła**: miesiąc × rok, ze skalą i oznaczeniem braku danych
- **Obserwacje**: komentarz do każdego wykresu

## Jak uruchomić

Dashboard korzysta z lokalnych fontów i logotypów, więc trzeba go serwować przez HTTP
(otwarcie `index.html` podwójnym kliknięciem zablokuje wczytanie fontów przez politykę CORS).

**Opcja 1: serwer Pythona** (najprościej):

```bash
python -m http.server 8000
```

Następnie otwórz <http://127.0.0.1:8000/>.

**Opcja 2: Live Server w VS Code**

1. Zainstaluj rozszerzenie „Live Server"
2. Kliknij prawym przyciskiem na `index.html` → „Open with Live Server"

## Struktura plików

```
wikipedia-seasonal/
├── index.html                              # Dashboard (dane wbudowane w plik)
├── data.json                               # Dane źródłowe + metadane metodologiczne
├── assets/
│   ├── js/
│   │   └── chart.umd.min.js                # Chart.js 4.4.1, MIT
│   ├── logos/
│   │   ├── wikipedia.svg                   # CC BY-SA 3.0
│   │   └── wikimedia-polska.svg            # CC BY 4.0
│   └── fonts/
│       ├── montserrat-latin-ext.woff2      # SIL OFL 1.1
│       └── source-serif-4-latin-ext.woff2  # SIL OFL 1.1
├── LICENSE                                 # CC BY 4.0, pełny tekst licencji
└── README.md
```

## Kluczowe obserwacje

- **Styczeń jest najsilniejszy** (281 mln wyświetleń średnio), **lipiec najsłabszy** (210 mln), różnica wynosi 34%
- **Rytm roku szkolnego i akademickiego** powtarza się co roku: wrzesień zostaje na poziomie wakacji,
  skok (+12%) przychodzi w październiku wraz z początkiem roku akademickiego, szczyt w styczniu
  przed zimową sesją, spadki w lutym (ferie, przerwa międzysemestralna) i w czerwcu
- **Przesunięcie na mobile**: udział desktopu spadł z 63,6% (2016) do 32,2% (2024) i 32,5% (2025).
  Mobile web wyprzedził desktop w 2018 roku
- **Aplikacja mobilna pozostaje marginalna**: około 1% ruchu przez całe dziesięciolecie
- **Ruch ogółem maleje**: 3,06 mld wyświetleń w 2016 wobec 2,44 mld w 2025 (−20,2%)
- **2020 jako anomalia**: kwiecień i maj (po ok. 323 mln) wybijają się ponad zwykły rytm. Sezonowość pękła w czasie lockdownu
- **AI nie rozpoczęła spadku, ale zbiega się z jego przyspieszeniem**: trend opada od marca 2021,
  najszybciej jesienią 2022 (−13% w skali roku). Rok przed uruchomieniem AI Overviews w Polsce
  (25 marca 2025) trend stracił 3,7%, rok po nim 9,8%. Część tego spadku może wynikać ze zmiany
  wykrywania botów przez Wikimedia w 2025 roku
- **Demografia nie tłumaczy spadku**: ludności Polski ubywa (−4%), ale internautów przybyło (+16%).
  Mimo to liczba wyświetleń przypadających na jednego internautę spadła o **31,2%**,
  ze 110 do 76 rocznie. Wikipedia traci nie dlatego, że jest nas mniej, tylko dlatego,
  że każdy sięga po nią rzadziej

## Identyfikacja wizualna

Dashboard stosuje system wizualny Wikimedia zgodnie z wytycznymi projektu:

- **Kolory**: paleta [Core](https://meta.wikimedia.org/wiki/Brand/colours) (biel, czernie 25/50/75)
  jako struktura oraz Legacy w wariantach AAA jako akcenty:
  niebieski `#0C57A8`, zielony `#246342`, czerwony `#970302`.
  Skala mapy ciepła zbudowana z Legacy Blue; wszystkie kombinacje tekst/tło mają kontrast co najmniej 4,5:1.
- **Typografia**: [Montserrat](https://meta.wikimedia.org/wiki/Brand/Typography) (nagłówki)
  i Source Serif 4 (tekst), wagi Regular i Bold, hostowane lokalnie z podzbiorem latin-ext
- **Logotypy**: Wikipedii i Wikimedia Polska w nagłówku

## Źródła danych

- **Zbiór**: miesięczna liczba wyświetleń stron pl.wikipedia.org w podziale na desktop, mobile web i aplikację mobilną
- **Pochodzenie**: Wikimedia Analytics, [Wikimedia Analytics API](https://doc.wikimedia.org/generated-data-platform/aqs/analytics-api/),
  pobrane bezpośrednio z API. Pierwsza wersja dashboardu korzystała ze zbioru z repozytorium
  [BI_NGO 2026: Wikimedia Polska](https://github.com/bi-ngo-wolontariat/BI_NGO-2026-Wikimedia-Polska),
  którego wartości odpowiadały kategorii `all-agents` (z botami i pełzaczami), dlatego dane zastąpiono
- **Zakres**: od stycznia 2016 do października 2026 (130 miesięcy)
- **Filtr ruchu**: `agent=user`, czyli wyłącznie ruch ludzi, bez kategorii `spider` i `automated`.
  Dane pobrano z [Pageviews API](https://wikimedia.org/api/rest_v1/metrics/pageviews/aggregate/pl.wikipedia.org/all-access/user/monthly/2016010100/2026103100)
  3 listopada 2026 roku. Kategorię `automated` Wikimedia wyodrębnia od kwietnia 2020 roku,
  więc wcześniej część ruchu automatycznego mogła być liczona jako ruch ludzi. W 2025 roku Wikimedia
  [poprawiła wykrywanie botów](https://diff.wikimedia.org/2025/10/17/new-user-trends-on-wikipedia/)
  i przeliczyła dane za marzec–sierpień 2025
- **Uwaga metodologiczna**: rok 2026 jest niepełny (dane do października), dlatego został wyłączony
  z obliczeń średnich sezonowych i z wykresu udziału urządzeń. Średnie miesięczne liczą się
  z dziesięciu pełnych lat 2016–2025 (pole `years_count` w `data.json`). Wykres trendu
  długookresowego i mapa ciepła pokazują komplet 130 miesięcy; w mapie ciepła brakujące
  miesiące 2026 oznaczono jako „brak danych"

## Dane zewnętrzne

Karta porównawcza korzysta z dwóch wskaźników Banku Światowego dla Polski,
pobranych przez API 22 września 2026 roku:

- [`SP.POP.TOTL`](https://data.worldbank.org/indicator/SP.POP.TOTL?locations=PL): liczba ludności
- [`IT.NET.USER.ZS`](https://data.worldbank.org/indicator/IT.NET.USER.ZS?locations=PL): odsetek osób korzystających z internetu

Daty wdrożeń narzędzi AI (premiera ChatGPT 30 listopada 2022, uruchomienie AI Overviews
w Polsce 25 marca 2025) pochodzą z komunikatów Google i doniesień branżowych.

Odsetek internautów za 2025 rok nie był jeszcze opublikowany, dlatego przyjęto
wartość z 2024 roku (88,6%). To założenie ostrożne: gdyby penetracja nadal rosła,
spadek liczby wyświetleń na internautę okazałby się jeszcze głębszy.
Wszystkie wartości pochodne zapisano w `data.json` w bloku `context`,
a opis źródeł w `meta.external_sources`.

## Technologie

HTML5, CSS3, Chart.js 4.4.1 (hostowany lokalnie, licencja MIT), Vanilla JavaScript.
Dashboard jest responsywny i nie wymaga połączenia z zewnętrznymi serwerami.

## Licencja

Autor: **Kinga Maleszewska**, 2026. Praca udostępniona na licencji
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pl) (pełny tekst w pliku `LICENSE`).

Licencja obejmuje wizualizację: kod, układ, teksty i opracowanie wykresów.
Nie obejmuje danych (źródła i ich licencje opisano w sekcji „Źródła danych”)
ani logotypów, fontów i biblioteki Chart.js, udostępnianych na licencjach
wskazanych w sekcji „Struktura plików”.

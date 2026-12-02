# NBP Lakehouse ETL

Kompletny potok przetwarzania danych (ETL) zbudowany w **PySpark** oraz **Delta Lake** zgodnie z architekturą **Medallion (Bronze / Silver / Gold)**. Projekt pobiera historyczne kursy walut oraz ceny złota z publicznego REST API Narodowego Banku Polskiego (NBP), zapisuje je w dedykowanej bazie danych `nbp_lakehouse`, dba o jakość danych przy użyciu idempotentnego zapisu `MERGE` oraz buduje szeroką tabelę analityczną do porównań rynkowych.

## Architektura

Wszystkie tabele są zarządzane w lokalnym magazynie Delta Lake w ramach bazy danych `nbp_lakehouse`:

1. **Warstwa Bronze (`bronze_nbp_raw`)**:
   - Pobiera dzienne kursy średnie z Tabeli A (`EUR`, `USD`, `CHF`, `GBP`) oraz ceny złota (`XAU`) z ostatnich 365 dni (253 dni sesyjne, 1 265 rekordów) z API NBP.
   - Implementuje automatyczny podział zapytań o Tabelę A na 90-dniowe paczki (*date chunking*), aby obejść limit 93 dni narzucony przez API NBP. Ceny złota (`/api/cenyzlota/`) pobierane są pojedynczym zapytaniem dla całego zakresu 365 dni.
   - Zapisuje spłaszczone surowe rekordy w formacie Delta Lake wraz z kolumną `ingestion_date`.

2. **Warstwa Silver (`silver_nbp_rates`)**:
   - Standaryzuje typy danych (`DATE`, `DECIMAL(10, 4)`), klasyfikuje aktywa (`CURRENCY` vs `COMMODITY`), odrzuca wartości puste lub niedodatnie oraz deduplikuje rekordy po kluczu `(asset_code, effective_date)`.
   - Zapewnia idempotentność dzięki operacji **Delta Lake `MERGE` (Upsert)** po kluczu złożonym `(asset_code, effective_date)`, co aktualizuje ewentualne korekty kursów i zapobiega powstawaniu duplikatów przy ponownym uruchomieniu potoku.

3. **Warstwa Gold (`gold_daily_market_rates`)**:
   - Obraca znormalizowane dane (operacja `pivot`) do szerokiej tabeli analitycznej (`effective_date | EUR | USD | CHF | GBP | XAU`) gotowej pod narzędzia BI oraz analizę korelacji.
   - Wylicza podstawowe statystyki opisowe (`count`, `mean`, `stddev`, `min`, `max`) dla wszystkich 253 dni sesyjnych.

## Kluczowe obserwacje rynkowe (stan na 02.12.2026, okres 365 dni)

- **Złoto (`XAU`):** Wykazało największą amplitudę wahań cenowych – od **464,88 PLN** do **624,92 PLN** za gram (średnia: **528,58 PLN**, odchylenie standardowe: **33,87 PLN**).
- **Euro (`EUR`):** Pozostało najbardziej stabilną główną walutą względem złotego (średnia: **4,2911 PLN**, odchylenie standardowe: **0,0682 PLN**, zakres: **4,2009 – 4,4809 PLN**).
- **Dolar amerykański (`USD`) i funt szterling (`GBP`):** Cechowały się wyższą zmiennością niż EUR i CHF – USD notowano w przedziale **3,5045 – 4,1031 PLN** (odch. std.: **0,1333**), a GBP między **4,7912 – 5,3613 PLN** (odch. std.: **0,1455**).

## Technologie

- **Język:** Python
- **Silnik przetwarzania:** Apache Spark 4.1 (PySpark)
- **Format składowania:** Delta Lake 4.4 (transakcje ACID, `MERGE`, time travel)
- **Środowisko uruchomieniowe:** OpenJDK 21 (pobierane i konfigurowane automatycznie przez `install-jdk`)
- **Klient HTTP:** `requests`


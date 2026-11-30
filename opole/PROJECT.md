# Opole — metody, wyniki i kontrola

To szczegółowy opis [ćwiczenia GeoPandas i Rasterio](README.md). Dane wejściowe, wykonane notatniki, wyniki i screeny są dostępne w repozytorium.

## Dane i przebieg

| Część | Wejście | Operacje | Zapisane wyniki |
|---|---|---|---|
| [GeoPandas](lab_geopandas.ipynb) | Surowy CSV, 29 dzielnic, 19 szkół | Czyszczenie pomiarów, EPSG:4326 → EPSG:2180, `sjoin`, bufory 500 m | [`pm25.gpkg`](wyniki/pm25.gpkg), [`pm25_districts.geojson`](wyniki/pm25_districts.geojson) |
| [Rasterio](lab_rasterio.ipynb) | Sentinel-2 L2A: B04 i B08 | Reprojekcja obu pasm do wspólnej siatki, NDVI, klasy i statystyki strefowe | [`ndvi.tif`](wyniki/ndvi.tif), [`ndvi_districts.gpkg`](wyniki/ndvi_districts.gpkg), [`ndvi_districts.csv`](wyniki/ndvi_districts.csv) |
| [Kontrola](analiza_dostarczonych_wynikow.ipynb) | Cztery pliki przesłane wcześniej | Niezależny odczyt PM2.5 i NDVI | [Tabela kontrolna](ndvi_districts_from_supplied.csv) |

Pięć plików do pełnego przebiegu jest w [`dane/`](dane/). Granice, szkoły i pasma pochodzą z [publicznego repozytorium autora ćwiczenia](https://github.com/ksmykala/geopandas_and_rasterio_public/tree/5fa7e03cc0bfcc7bba552f122e14e5e074464f24). CSV czujników wygenerowano dołączonym tam `sample_data.py` (wersja danych 5, ziarno 2026). [Szczegółowe pochodzenie](dane/README.md).

## Wyniki

| Kontrola | Wartość |
|---|---:|
| Wiersze CSV: wejście → po duplikatach → po brakach → poprawne pomiary | 145 → 140 → 134 → 130 |
| Naprawione zamiany `lat`/`lon` | 3 |
| Dzielnice bez czujnika | 3 z 29 |
| Szkoły z czujnikiem w odległości do 500 m | 11 z 19 |
| Udział powierzchni miasta w buforach 500 m | 9,5% |
| Raster NDVI | 1348 × 1736 pikseli; EPSG:2180; 10 m |
| Ważne piksele / średnie NDVI | 2 115 847 / 0,553 |
| Piksele z NDVI ≥ 0,5 | 61,7% ważnego obszaru sceny |

Wśród dzielnic z co najmniej trzema czujnikami najwyższe średnie PM2.5 mają **Stare Miasto (29,6 µg/m³)**, **Śródmieście (26,8 µg/m³)** i **Zaodrze (22,5 µg/m³)**. Przy pokryciu sceną NDVI wynoszącym co najmniej 50% najwyższe średnie mają **Grudzice (0,717)**, **Nadodrze (0,661)** i **Malina (0,539)**. [Pełne statystyki dzielnic](wyniki/ndvi_districts.csv).

## Weryfikacja screenów i wyników

Wszystkie trzy notatniki zostały uruchomione bez błędów, a ich wyniki komórek zapisano. [Cztery screeny](screenshots/README.md) pokazują komórki wykonanych notatników: czyszczenie, bufory, obliczenie NDVI i statystyki strefowe. Kadry wykonano z eksportu HTML notatników, więc widoczny kod i tabele odpowiadają zapisanym wynikom.

Porównanie nowego wyniku z plikami przesłanymi wcześniej:

| Plik | Sprawdzenie |
|---|---|
| Czujniki w GeoPackage | 130 wspólnych identyfikatorów, identyczne PM2.5; maksymalna różnica współrzędnych < 10⁻⁹ m |
| Raster NDVI | Ten sam CRS, rozmiar i maska; maksymalna różnica wartości około 1,2 × 10⁻⁷ |

Statystyki dzielnic liczą piksele, których środki leżą w poligonach. Pokrycie na granicach jest przybliżone. Scena obejmuje również teren poza miastem; średniej całej sceny nie należy utożsamiać ze średnią dla Opola. Zbieżność wysokiego PM2.5 i niższego NDVI w centrum nie dowodzi zależności przyczynowej. `dostarczone/ndvi (1).tif` to osobny raster syntetyczny w EPSG:32633.

## Źródła i atrybucja

Granice dzielnic i szkoły: © OpenStreetMap contributors, ODbL. Pasma Sentinel-2: Copernicus. Odczyty PM2.5: syntetyczne dane autora ćwiczenia. Szczegóły i linki do plików: [`dane/README.md`](dane/README.md).

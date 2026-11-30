# GeoPandas i Rasterio — analiza Opola

Rozwiązanie ćwiczeń z [GeoPandas](https://po-spatial-data-2.streamlit.app/geopandas_page) i [Rasterio](https://po-spatial-data-2.streamlit.app/rasterio_page). Projekt łączy odczyty PM2.5 z granicami dzielnic, wyznacza strefy wokół szkół i analizuje NDVI ze sceny Sentinel-2 opisanej w materiale jako 6 października 2026 r.

## Materiały na branchu

| Plik | Zawartość |
|---|---|
| `lab_geopandas.ipynb` | Wykonana część A: czyszczenie CSV, GeoDataFrame, CRS, złączenie przestrzenne, bufory, eksport |
| `lab_rasterio.ipynb` | Wykonana część B: metadane GeoTIFF, piksel i współrzędne, reprojekcja, NDVI, klasy, statystyki strefowe, eksport |
| `analiza_dostarczonych_wynikow.ipynb` | Wykonana analiza czterech dostarczonych plików z zapisanymi wynikami komórek |
| `dane/` | Pięć plików wejściowych z publicznego repozytorium autora ćwiczenia; syntetyczny CSV wygenerowany jego skryptem |
| `wyniki/` | Obliczone GeoPackage, GeoJSON, GeoTIFF i tabele CSV |
| `dostarczone/` | Cztery przesłane pliki wynikowe: GeoPackage, GeoJSON i dwa rastry NDVI |
| `wyniki_z_dostarczonych_plikow.md` | Liczby i wnioski policzone z przesłanych plików |
| `ndvi_districts_from_supplied.csv` | Średnie NDVI dla dzielnic i przybliżony udział obszaru pokryty sceną |
| `ndvi_opole_preview.png` i `figures/` | Mapa NDVI Opola oraz wykresy PM2.5 i klas NDVI |
| `screenshots/` | Cztery zrzuty obu wykonanych notatników: czyszczenie, szkoły, NDVI i statystyki dzielnic |
| `computed_summary.json` | Wyniki w formie maszynowej |

## Wyniki pełnego przebiegu

- CSV zawierał **145** wierszy. Po usunięciu 5 duplikatów, 6 rekordów bez współrzędnych i 4 odczytów z kodem błędu pozostało **130 czujników**; naprawiono 3 zamiany `lat`/`lon`.
- Warstwa zawiera **29 dzielnic** i **19 szkół**. Bufory 500 m wokół szkół pokrywają około **9,5%** obszaru miasta; **11 szkół** ma przynajmniej jeden czujnik w tym promieniu.
- Pasma B04/B08 przeliczono do wspólnej siatki 10 m w EPSG:2180. Obliczony raster NDVI ma **2 115 847** ważnych pikseli i średnią **0,553**.

## Porównanie z wcześniej dostarczonymi wynikami

- GeoPackage zawiera **29 dzielnic** i **130 wyczyszczonych czujników**. Trzy dzielnice nie mają czujnika.
- Przy co najmniej trzech czujnikach najwyższe średnie PM2.5 to Stare Miasto **29,6 µg/m³**, Śródmieście **26,8 µg/m³** i Zaodrze **22,5 µg/m³**.
- Raster Opola ma **1348 × 1736** pikseli w **EPSG:2180**, po **10 × 10 m**. Średnie NDVI z **2 115 847** ważnych pikseli wynosi **0,553**.
- **61,7%** ważnych pikseli całej sceny ma NDVI co najmniej 0,5. Scena obejmuje także teren poza Opolem.
- Wśród dzielnic pokrytych sceną co najmniej w 50% najwyższe średnie NDVI mają Grudzice (**0,717**), Nadodrze (**0,661**) i Malina (**0,539**).
- Stare Miasto ma średnie NDVI **0,362**. Zbieżność niskiego NDVI z wysokim PM2.5 nie dowodzi zależności przyczynowej.

![NDVI Opola z granicami dzielnic](ndvi_opole_preview.png)

![Średnie PM2.5 w dzielnicach](figures/pm25_top.svg)

![Udział klas NDVI](figures/ndvi_classes.svg)

## Zrzuty wykonanego zadania

Poniższe obrazy pokazują kod i rzeczywiste wyniki komórek [`lab_geopandas.ipynb`](lab_geopandas.ipynb) i [`lab_rasterio.ipynb`](lab_rasterio.ipynb), uruchomionych na plikach w `dane/`. Zapisano je z widoku notatników w przeglądarce.

![GeoPandas — czyszczenie CSV](screenshots/01_geopandas_czyszczenie.png)

![GeoPandas — szkoły i bufory](screenshots/02_geopandas_szkoly.png)

![Rasterio — obliczenie i mapa NDVI](screenshots/03_rasterio_ndvi.png)

![Rasterio — statystyki dzielnic](screenshots/04_rasterio_dzielnice.png)

## Część A — GeoPandas

1. Odczyt surowego CSV i kontrola jakości: duplikaty, braki, zamienione `lat`/`lon`, kod błędu `-999`.
2. Utworzenie punktów w EPSG:4326. Do pomiarów odległości i powierzchni reprojekcja do EPSG:2180.
3. Złączenie czujników z dzielnicami przez `sjoin(predicate="within")`; średnie PM2.5 liczone dla dzielnic.
4. Bufory 500 m wokół szkół; czujniki w buforach i udział powierzchni miasta pokrytej buforami.
5. Eksport do GeoPackage i GeoJSON.

Punkty kontrolne **sprawdzone przez uruchomienie notatnika**: 145 → 140 → 134 → 130 wierszy, trzy naprawione zamiany współrzędnych, 19 szkół, około 9,5% miasta w zasięgu buforów 500 m.

## Część B — Rasterio

1. Odczyt metadanych pasm Sentinel-2 B04 (Red) i B08 (NIR), pikseli oraz transformacji afinicznej.
2. Sprowadzenie obu pasm do tej samej siatki 10 m w EPSG:2180; dla ciągłych wartości odbicia interpolacja biliniowa.
3. Obliczenie `NDVI = (B08 − B04) / (B08 + B04)` z maskowaniem `nodata` i dzielenia przez zero.
4. Klasy `<0`, `0–0,2`, `0,2–0,5`, `≥0,5`; powierzchnia z liczby pikseli × 100 m².
5. Średnie NDVI w dzielnicach z `rasterio.mask`; wnioski tylko dla dzielnic o wystarczającym pokryciu sceną.
6. Zapis GeoTIFF `float32` z CRS, transformacją i `nodata=NaN`.

`dostarczone/ndvi.tif` to wynik dla Opola. `dostarczone/ndvi (1).tif` ma 500 × 400 pikseli w EPSG:32633 i jest **osobnym** rastrem; nie używamy go do statystyk Opola.

## Uruchomienie

Pliki do pełnego przebiegu są już w [`dane/`](dane/). W Pythonie 3.11 lub nowszym, z katalogu `opole/`:

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Uruchom kolejno `lab_geopandas.ipynb` i `lab_rasterio.ipynb`. Wyniki powstaną w `wyniki/`. `analiza_dostarczonych_wynikow.ipynb` analizuje niezależnie wcześniejsze pliki w `dostarczone/`.

## Zakres weryfikacji i pochodzenie danych

Wszystkie trzy notatniki zostały uruchomione, a ich wyniki komórek zapisano. Czujniki z nowego `wyniki/pm25.gpkg` i wcześniej dostarczonego GeoPackage mają te same identyfikatory i wartości PM2.5 (maksymalna różnica współrzędnych poniżej 10⁻⁹ m). Nowy raster i wcześniej dostarczony `ndvi.tif` mają ten sam CRS, wymiary i maskę; maksymalna różnica wartości NDVI wynosi około 1,2 × 10⁻⁷, a transformacji około 6 × 10⁻¹¹ w jednostkach CRS. Statystyki strefowe liczą piksele, których środki leżą w poligonach; pokrycie na granicach jest przybliżone.

Granice dzielnic, szkoły i pasma B04/B08 pobrano z [publicznego repozytorium autora ćwiczenia](https://github.com/ksmykala/geopandas_and_rasterio_public/tree/5fa7e03cc0bfcc7bba552f122e14e5e074464f24). CSV wygenerowano z jego `sample_data.py` (wersja danych 5, ziarno 2026). Granice i szkoły pochodzą z OpenStreetMap (© OpenStreetMap contributors, ODbL), odczyty PM2.5 są syntetyczne, a pasma B04/B08 pochodzą z Copernicus. Szczegóły pochodzenia: [`dane/README.md`](dane/README.md).

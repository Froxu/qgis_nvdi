# GeoPandas i Rasterio — analiza Opola

Rozwiązanie ćwiczeń z [GeoPandas](https://po-spatial-data-2.streamlit.app/geopandas_page) i [Rasterio](https://po-spatial-data-2.streamlit.app/rasterio_page). Projekt łączy odczyty PM2.5 z granicami dzielnic, wyznacza strefy wokół szkół i analizuje NDVI ze sceny Sentinel-2 opisanej w materiale jako 6 października 2026 r.

## Materiały na branchu

| Plik | Zawartość |
|---|---|
| `lab_geopandas.ipynb` | Część A: czyszczenie CSV, GeoDataFrame, CRS, złączenie przestrzenne, bufory, eksport |
| `lab_rasterio.ipynb` | Część B: metadane GeoTIFF, piksel i współrzędne, reprojekcja, NDVI, klasy, statystyki strefowe, eksport |
| `analiza_dostarczonych_wynikow.ipynb` | Wykonana analiza czterech dostarczonych plików z zapisanymi wynikami komórek |
| `dostarczone/` | Cztery przesłane pliki wynikowe: GeoPackage, GeoJSON i dwa rastry NDVI |
| `wyniki_z_dostarczonych_plikow.md` | Liczby i wnioski policzone z przesłanych plików |
| `ndvi_districts_from_supplied.csv` | Średnie NDVI dla dzielnic i przybliżony udział obszaru pokryty sceną |
| `ndvi_opole_preview.png` i `figures/` | Mapa NDVI Opola oraz wykresy PM2.5 i klas NDVI |
| `screenshots/` | Trzy zrzuty wykonanego notatnika: PM2.5, klasy i mapa NDVI, statystyki dzielnic |
| `computed_summary.json` | Wyniki w formie maszynowej |

## Wyniki z dostępnych danych

- GeoPackage zawiera **29 dzielnic** i **130 wyczyszczonych czujników**. Trzy dzielnice nie mają czujnika.
- Przy co najmniej trzech czujnikach najwyższe średnie PM2.5 to Stare Miasto **29,6 µg/m³**, Śródmieście **26,8 µg/m³** i Zaodrze **22,5 µg/m³**.
- Raster Opola ma **1348 × 1736** pikseli w **EPSG:2180**, po **10 × 10 m**. Średnie NDVI z **2 115 847** ważnych pikseli wynosi **0,553**.
- **61,7%** ważnych pikseli całej sceny ma NDVI co najmniej 0,5. Scena obejmuje także teren poza Opolem.
- Wśród dzielnic pokrytych sceną co najmniej w 50% najwyższe średnie NDVI mają Grudzice (**0,717**), Nadodrze (**0,661**) i Malina (**0,539**).
- Stare Miasto ma średnie NDVI **0,362**. Zbieżność niskiego NDVI z wysokim PM2.5 nie dowodzi zależności przyczynowej.

![NDVI Opola z granicami dzielnic](ndvi_opole_preview.png)

![Średnie PM2.5 w dzielnicach](figures/pm25_top.svg)

![Udział klas NDVI](figures/ndvi_classes.svg)

## Zrzuty wykonanego notatnika

Poniższe obrazy pokazują kod i rzeczywiste wyniki komórek [`analiza_dostarczonych_wynikow.ipynb`](analiza_dostarczonych_wynikow.ipynb), uruchomionych na plikach w `dostarczone/`. Zapisano je z widoku notatnika w przeglądarce.

![GeoPandas — dzielnice i czujniki PM2.5](screenshots/01_pm25_notatnik.png)

![Rasterio — klasy i mapa NDVI](screenshots/02_ndvi_notatnik.png)

![Rasterio — statystyki dzielnic](screenshots/03_dzielnice_notatnik.png)

## Część A — GeoPandas

1. Odczyt surowego CSV i kontrola jakości: duplikaty, braki, zamienione `lat`/`lon`, kod błędu `-999`.
2. Utworzenie punktów w EPSG:4326. Do pomiarów odległości i powierzchni reprojekcja do EPSG:2180.
3. Złączenie czujników z dzielnicami przez `sjoin(predicate="within")`; średnie PM2.5 liczone dla dzielnic.
4. Bufory 500 m wokół szkół; czujniki w buforach i udział powierzchni miasta pokrytej buforami.
5. Eksport do GeoPackage i GeoJSON.

Punkty kontrolne z instrukcji dla **surowych danych**, których nie było w przesłanych plikach: 145 → 140 → 134 → 130 wierszy, trzy naprawione zamiany współrzędnych, 19 szkół, około 9,5% miasta w zasięgu buforów 500 m. Są to wartości z instrukcji, nie wyniki ponownego uruchomienia tej części.

## Część B — Rasterio

1. Odczyt metadanych pasm Sentinel-2 B04 (Red) i B08 (NIR), pikseli oraz transformacji afinicznej.
2. Sprowadzenie obu pasm do tej samej siatki 10 m w EPSG:2180; dla ciągłych wartości odbicia interpolacja biliniowa.
3. Obliczenie `NDVI = (B08 − B04) / (B08 + B04)` z maskowaniem `nodata` i dzielenia przez zero.
4. Klasy `<0`, `0–0,2`, `0,2–0,5`, `≥0,5`; powierzchnia z liczby pikseli × 100 m².
5. Średnie NDVI w dzielnicach z `rasterio.mask`; wnioski tylko dla dzielnic o wystarczającym pokryciu sceną.
6. Zapis GeoTIFF `float32` z CRS, transformacją i `nodata=NaN`.

`dostarczone/ndvi.tif` to wynik dla Opola. `dostarczone/ndvi (1).tif` ma 500 × 400 pikseli w EPSG:32633 i jest **osobnym** rastrem; nie używamy go do statystyk Opola.

## Uruchomienie

Pełny przebieg wymaga plików wymienionych w [`dane/README.md`](dane/README.md). W Pythonie 3.11 lub nowszym, z katalogu `opole/`:

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Uruchom kolejno `lab_geopandas.ipynb` i `lab_rasterio.ipynb`. Wyniki powstaną w `wyniki/`. `analiza_dostarczonych_wynikow.ipynb` działa już na plikach w `dostarczone/`.

## Zakres weryfikacji i pochodzenie danych

Trzy notatniki przeszły kontrolę składni. `analiza_dostarczonych_wynikow.ipynb` została uruchomiona z GeoPandas, Rasterio, Pandas i Matplotlib na dostarczonych plikach; wyniki komórek są zapisane w notatniku. Statystyki w raporcie zgadzają się z jego wynikami po zaokrągleniu. Pełnego przebiegu dwóch notatników laboratoryjnych nie uruchomiono, bo brak surowego CSV, warstwy szkół i pasm B04/B08. `ndvi_districts_from_supplied.csv` wyliczono na podstawie pikseli, których środki leżą w poligonach; pokrycie na granicach jest przybliżone.

Według materiału ćwiczenia granice dzielnic i szkoły pochodzą z OpenStreetMap (© OpenStreetMap contributors, ODbL), odczyty PM2.5 są syntetyczne, a pasma B04/B08 pochodzą z Copernicus Browser. W repo znajdują się **wyniki**, nie oryginalne pasma. Nie należy przedstawiać ich jako ponownie obliczonych z danych źródłowych.

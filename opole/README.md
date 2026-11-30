# GeoPandas i Rasterio — Opole

Pełne rozwiązanie ćwiczeń na danych Opola. Pliki źródłowe są w [`dane/`](dane/), wykonane notatniki w tym katalogu, a obliczone pliki w [`wyniki/`](wyniki/). Szczegóły metod i weryfikacji: [PROJECT.md](PROJECT.md).

## Wzór

`NDVI = (B08 − B04) / (B08 + B04)`, gdzie B08 to bliska podczerwień (NIR), a B04 to światło czerwone (RED).

## Co zrobiłem

1. Pobrałem granice dzielnic, szkoły oraz pasma B04/B08 z [publicznego repozytorium autora ćwiczenia](https://github.com/ksmykala/geopandas_and_rasterio_public/tree/5fa7e03cc0bfcc7bba552f122e14e5e074464f24). Surowy CSV czujników wygenerowałem jego skryptem `sample_data.py` z ustalonym ziarnem.
2. W [GeoPandas](lab_geopandas.ipynb) oczyściłem CSV, zbudowałem punkty, przypisałem je do dzielnic i policzyłem bufory 500 m wokół szkół.
3. W [Rasterio](lab_rasterio.ipynb) odczytałem oba pasma, przeliczyłem je do siatki 10 m w EPSG:2180, obliczyłem NDVI, klasy powierzchni i średnie w dzielnicach.
4. Zapisałem GeoPackage, GeoJSON, GeoTIFF i CSV do [`wyniki/`](wyniki/). Oba notatniki mają zapisane wyniki wykonania.
5. Porównałem obliczone pliki z wcześniej przesłanymi wynikami w [`dostarczone/`](dostarczone/).

## Wynik

Ze **145** wierszy CSV po usunięciu duplikatów, braków i błędnych pomiarów pozostało **130 czujników**. Analiza obejmuje **29 dzielnic** i **19 szkół**. Bufory 500 m pokrywają około **9,5%** obszaru miasta.

Raster NDVI ma piksel **10 × 10 m** i **2 115 847** ważnych pikseli. Jego średnie NDVI wynosi **0,553**. Wśród dzielnic pokrytych sceną co najmniej w połowie najwyższe średnie mają Grudzice (**0,717**), Nadodrze (**0,661**) i Malina (**0,539**). Tabela wszystkich dzielnic: [`wyniki/ndvi_districts.csv`](wyniki/ndvi_districts.csv).

![Mapa NDVI Opola z granicami dzielnic](ndvi_opole_preview.png)

## Zrzuty ekranu

Poniższe obrazy pochodzą z widoku **wykonanych notatników** i pokazują nasz kod oraz jego rzeczywiste wyniki: czyszczenie danych, szkoły i bufory, obliczenie NDVI, statystyki dzielnic.

![GeoPandas — czyszczenie CSV](screenshots/01_geopandas_czyszczenie.png)

![GeoPandas — szkoły i bufory](screenshots/02_geopandas_szkoly.png)

![Rasterio — obliczenie i mapa NDVI](screenshots/03_rasterio_ndvi.png)

![Rasterio — średnie NDVI w dzielnicach](screenshots/04_rasterio_dzielnice.png)

## Pliki

- [`dane/`](dane/) — pięć plików wejściowych i ich pochodzenie;
- [`lab_geopandas.ipynb`](lab_geopandas.ipynb), [`lab_rasterio.ipynb`](lab_rasterio.ipynb) — pełny przebieg z zapisanymi wynikami;
- [`wyniki/`](wyniki/) — GeoPackage, GeoJSON, GeoTIFF i CSV obliczone z plików wejściowych;
- [`dostarczone/`](dostarczone/) — pliki wynikowe wcześniej przesłane do porównania;
- [`analiza_dostarczonych_wynikow.ipynb`](analiza_dostarczonych_wynikow.ipynb) — niezależna analiza wcześniej przesłanych wyników;
- [`screenshots/`](screenshots/) — zrzuty czterech etapów z obu notatników.

## Uruchomienie

Z katalogu `opole/`:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Uruchom kolejno `lab_geopandas.ipynb` i `lab_rasterio.ipynb`. Opis danych oraz źródeł jest w [`dane/README.md`](dane/README.md). `dostarczone/ndvi (1).tif` to osobny raster syntetyczny, którego nie należy mieszać ze sceną Opola.

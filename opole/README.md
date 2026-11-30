# GeoPandas i Rasterio — Opole

Analiza odczytów PM2.5 i wskaźnika NDVI dla Opola. Kod jest w notatnikach Jupyter, a wyniki pochodzą z czterech dostarczonych plików w [`dostarczone/`](dostarczone/). Szczegółowy opis: [PROJECT.md](PROJECT.md).

## Wzór

`NDVI = (B08 − B04) / (B08 + B04)`, gdzie B08 to bliska podczerwień (NIR), a B04 to światło czerwone (RED).

## Co zrobiłem

1. Odczytałem GeoPackage z dzielnicami i czujnikami PM2.5 w GeoPandas.
2. Sprawdziłem liczbę obiektów, układ współrzędnych i średnie PM2.5 w dzielnicach.
3. Odczytałem dostarczony raster NDVI w Rasterio, sprawdziłem siatkę 10 m i policzyłem powierzchnię czterech klas NDVI.
4. Wyciąłem raster granicami dzielnic i policzyłem ich średnie NDVI oraz przybliżone pokrycie sceną.
5. Zapisałem wyniki w tabeli CSV, a wykonany kod i jego wyniki w [`analiza_dostarczonych_wynikow.ipynb`](analiza_dostarczonych_wynikow.ipynb).

## Wynik

W GeoPackage jest **29 dzielnic** i **130 czujników**. Najwyższe średnie PM2.5 przy co najmniej trzech czujnikach mają Stare Miasto (29,6 µg/m³), Śródmieście (26,8 µg/m³) i Zaodrze (22,5 µg/m³). Średnie NDVI całego ważnego obszaru sceny wynosi **0,553**. Szczegóły liczbowe są w [raporcie](wyniki_z_dostarczonych_plikow.md) i [tabeli dzielnic](ndvi_districts_from_supplied.csv).

![Mapa NDVI Opola z granicami dzielnic](ndvi_opole_preview.png)

## Zrzuty ekranu

To zrzuty **wykonanego notatnika z naszym kodem i wynikami**, zapisane z jego widoku w przeglądarce. Pokazują odpowiednio warstwy PM2.5, klasy NDVI z mapą oraz statystyki dzielnic.

![GeoPandas — dzielnice i czujniki](screenshots/01_pm25_notatnik.png)

![Rasterio — klasy i mapa NDVI](screenshots/02_ndvi_notatnik.png)

![Rasterio — średnie NDVI w dzielnicach](screenshots/03_dzielnice_notatnik.png)

## Pliki

- [`analiza_dostarczonych_wynikow.ipynb`](analiza_dostarczonych_wynikow.ipynb) — wykonana analiza na dostarczonych wynikach;
- [`lab_geopandas.ipynb`](lab_geopandas.ipynb) i [`lab_rasterio.ipynb`](lab_rasterio.ipynb) — pełny przebieg ćwiczeń po dodaniu danych źródłowych;
- [`dostarczone/`](dostarczone/) — dwa pliki PM2.5 i dwa rastry NDVI;
- [`ndvi_opole_preview.png`](ndvi_opole_preview.png), [`ndvi_districts_from_supplied.csv`](ndvi_districts_from_supplied.csv) — mapa i tabela;
- [`screenshots/`](screenshots/) — zrzuty kodu i jego wyników.

## Uruchomienie

Z katalogu `opole/` zainstaluj pakiety z [`requirements.txt`](requirements.txt), a następnie otwórz notatnik w JupyterLab. Pełne ćwiczenia wymagają plików wymienionych w [`dane/README.md`](dane/README.md). Dostarczony `ndvi.tif` jest już obliczonym NDVI, a `ndvi (1).tif` to osobny raster o innej siatce. Surowych pasm B04/B08, CSV czujników i warstwy szkół nie było w przesłanych materiałach, więc wcześniejsze etapy pozostają w notatnikach jako kod do uruchomienia po ich dodaniu.

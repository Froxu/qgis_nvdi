# Wyniki pełnego przebiegu

Te pliki powstały po uruchomieniu `lab_geopandas.ipynb` i `lab_rasterio.ipynb` na danych z `../dane/`:

- `pm25.gpkg` — warstwy `districts` i `sensors`;
- `pm25_districts.geojson` — dzielnice ze statystykami PM2.5;
- `ndvi.tif` — obliczony raster NDVI w EPSG:2180, piksel 10 m;
- `ndvi_districts.gpkg` — poligony dzielnic ze statystykami NDVI;
- `ndvi_districts.csv` — statystyki NDVI dla wszystkich dzielnic, także tych poza sceną;
- `ndvi_districts_from_supplied.csv` — wynik niezależnej analizy wcześniejszych plików przesłanych przez użytkownika.

Przy interpretacji tabeli `ndvi_districts.csv` filtruj `coverage >= 0.5`. Wysoka średnia oparta na bardzo małym fragmencie dzielnicy nie opisuje całej dzielnicy.

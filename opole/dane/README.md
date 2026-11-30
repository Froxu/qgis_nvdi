# Dane źródłowe

Pięć plików potrzebnych do uruchomienia obu notatników jest w tym katalogu.

| Plik | Pochodzenie |
|---|---|
| `opole_districts.geojson` | [Repozytorium autora ćwiczenia — opole/](https://github.com/ksmykala/geopandas_and_rasterio_public/tree/5fa7e03cc0bfcc7bba552f122e14e5e074464f24/opole), granice z OpenStreetMap |
| `opole_schools.geojson` | To samo repozytorium, szkoły podstawowe z OpenStreetMap |
| `S2_L2A_2026-10-06_B04.tiff` | [Repozytorium autora — sentinel2/](https://github.com/ksmykala/geopandas_and_rasterio_public/tree/5fa7e03cc0bfcc7bba552f122e14e5e074464f24/sentinel2), pasmo czerwone Sentinel-2 L2A |
| `S2_L2A_2026-10-06_B08.tiff` | To samo repozytorium, pasmo bliskiej podczerwieni Sentinel-2 L2A |
| `pm25_sensors.csv` | Wygenerowany lokalnie przez [sample_data.py](https://github.com/ksmykala/geopandas_and_rasterio_public/blob/5fa7e03cc0bfcc7bba552f122e14e5e074464f24/sample_data.py) autora, `DATA_VERSION = "5"`, ziarno losowe `2026` |

Odczyty PM2.5 są syntetyczne i celowo zawierają błędy do ćwiczenia. Granice i szkoły: © OpenStreetMap contributors, ODbL. Dane Sentinel-2: Copernicus. Pliki pozyskano z publicznego repozytorium autora w rewizji `5fa7e03`.

# Opole — PM2.5 i NDVI

Pełne ćwiczenie [GeoPandas](https://po-spatial-data-2.streamlit.app/geopandas_page) i [Rasterio](https://po-spatial-data-2.streamlit.app/rasterio_page), wykonane na plikach źródłowych autora. Notatniki [części A](lab_geopandas.ipynb) i [części B](lab_rasterio.ipynb) mają zapisane wyniki, a dane i wyeksportowane warstwy znajdują się w repozytorium.

| Punkt kontrolny | Wynik |
|---|---:|
| Czujniki PM2.5 po czyszczeniu CSV | **145 → 130** |
| Dzielnice / szkoły podstawowe | **29 / 19** |
| Powierzchnia miasta w buforach 500 m od szkół | **9,5%** |
| Średnie NDVI ważnych pikseli sceny | **0,553** |

## Co zostało zrobione

| Etap | Kod | Wynik |
|---|---|---|
| **A · GeoPandas** | [Czyszczenie CSV, CRS, złączenie przestrzenne i bufory](lab_geopandas.ipynb) | [`pm25.gpkg`](wyniki/pm25.gpkg), [`pm25_districts.geojson`](wyniki/pm25_districts.geojson) |
| **B · Rasterio** | [B04/B08 → wspólna siatka → NDVI → statystyki strefowe](lab_rasterio.ipynb) | [`ndvi.tif`](wyniki/ndvi.tif), [`ndvi_districts.csv`](wyniki/ndvi_districts.csv) |
| **Kontrola** | [Analiza wcześniej przesłanych plików](analiza_dostarczonych_wynikow.ipynb) | [Raport porównawczy](PROJECT.md) |

Wzór: **NDVI = (B08 − B04) / (B08 + B04)**. Pasmo B08 to bliska podczerwień, a B04 to czerwień. Raster wynikowy ma piksel 10 × 10 m w EPSG:2180 i 2 115 847 ważnych pikseli.

<a href="ndvi_opole_preview.png"><img src="ndvi_opole_preview.png" alt="Mapa NDVI Opola z granicami dzielnic" width="620"></a>

## Wyniki w dzielnicach

| Dzielnica | Średnie PM2.5 [µg/m³] | Średnie NDVI |
|---|---:|---:|
| Stare Miasto | 29,6 | 0,362 |
| Śródmieście | 26,8 | 0,370 |
| Grudzice | 15,0 | 0,717 |
| Nadodrze | 22,4 | 0,661 |

Średnie NDVI interpretujemy dla dzielnic pokrytych sceną w co najmniej 50%. Wśród nich najwyższe wartości mają Grudzice, Nadodrze i Malina. Pełne tabele są w [`wyniki/`](wyniki/), a metodologia i porównanie z plikami przesłanymi wcześniej w [raporcie](PROJECT.md).

## Screeny z naszego zadania

Zrzuty przedstawiają **kod i wyniki rzeczywiście wykonanych komórek**. Powstały z przeglądarkowego widoku eksportu obu notatników Jupyter; nie są zrzutami strony instruktażowej. Kliknij miniaturę, aby otworzyć pełny obraz.

<table>
  <tr><th>GeoPandas · czyszczenie CSV</th><th>GeoPandas · szkoły i bufory</th></tr>
  <tr>
    <td><a href="screenshots/01_geopandas_czyszczenie.png"><img src="screenshots/01_geopandas_czyszczenie.png" alt="145 wierszy do 130 czujników" width="480"></a></td>
    <td><a href="screenshots/02_geopandas_szkoly.png"><img src="screenshots/02_geopandas_szkoly.png" alt="Mapa szkół i buforów 500 m" width="480"></a></td>
  </tr>
  <tr><th>Rasterio · obliczenie NDVI</th><th>Rasterio · statystyki dzielnic</th></tr>
  <tr>
    <td><a href="screenshots/03_rasterio_ndvi.png"><img src="screenshots/03_rasterio_ndvi.png" alt="Kod wzoru NDVI i mapa" width="480"></a></td>
    <td><a href="screenshots/04_rasterio_dzielnice.png"><img src="screenshots/04_rasterio_dzielnice.png" alt="Średnie NDVI dla dzielnic pokrytych sceną" width="480"></a></td>
  </tr>
</table>

[Co dokładnie pokazuje każdy zrzut](screenshots/README.md)

## Uruchomienie

Pliki wejściowe są w [`dane/`](dane/), a opis ich pochodzenia w [`dane/README.md`](dane/README.md). Z katalogu `opole/`:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Uruchom kolejno `lab_geopandas.ipynb` i `lab_rasterio.ipynb`. Wyniki zapiszą się w [`wyniki/`](wyniki/). Osobny `dostarczone/ndvi (1).tif` jest rastrem syntetycznym o innej siatce i nie jest częścią analizy Opola.

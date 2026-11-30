# Rozwiązanie ćwiczeń GeoPandas i Rasterio

Szczegółowy opis metod, wyników i obrazów: [PROJECT.md](PROJECT.md).

Zrzuty naszego lokalnego widoku: [podsumowanie](screenshots/nasz_widok_podsumowanie.jpg) i [tabele wyników](screenshots/nasz_widok_wyniki.jpg). Widok można otworzyć lokalnie z pliku [podglad.html](podglad.html).

Dwa notatniki zawierają kod i objaśnienia do części A i B. Trzeci notatnik, `analiza_dostarczonych_wynikow.ipynb`, działa na czterech przesłanych plikach w `dostarczone/`. Wyniki pełnego procesu zostaną wyliczone po dodaniu oryginalnych plików wejściowych; wartości kontrolne w notatnikach pochodzą z instrukcji.

## Dane wejściowe

Utwórz katalog `dane` obok notatników i umieść w nim:

- `pm25_sensors.csv`
- `opole_districts.geojson`
- `opole_schools.geojson`
- `S2_L2A_2026-10-06_B04.tiff`
- `S2_L2A_2026-10-06_B08.tiff`

## Uruchomienie

W Pythonie 3.11 lub nowszym, z tego katalogu:

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Uruchom `lab_geopandas.ipynb`, potem `lab_rasterio.ipynb`, używając `Run All`.
Wyniki powstaną w `wyniki/`: `pm25.gpkg`, `pm25_districts.geojson`,
`ndvi.tif`, `ndvi_districts.gpkg` i `ndvi_districts.csv`.

`analiza_dostarczonych_wynikow.ipynb` możesz uruchomić już na plikach w `dostarczone/`. Wygeneruje aktualną tabelę NDVI dzielnic w `wyniki/ndvi_districts_from_supplied.csv`. Policzone teraz wyniki opisano w `wyniki_z_dostarczonych_plikow.md`; mapa poglądowa jest w `ndvi_opole_preview.png`.

Źródła ćwiczeń: [GeoPandas](https://po-spatial-data-2.streamlit.app/geopandas_page), [Rasterio](https://po-spatial-data-2.streamlit.app/rasterio_page).

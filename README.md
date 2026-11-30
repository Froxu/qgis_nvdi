# Analizy przestrzenne: Wrocław i Opole

Dwa ćwiczenia z obrazami Sentinel-2. Projekt Wrocławia pokazuje NDVI w QGIS, a [projekt Opola](opole/README.md) łączy GeoPandas, Rasterio, odczyty PM2.5 i statystyki dzielnic.

| | Wrocław | Opole |
|---|---|---|
| Narzędzia | QGIS, Raster Calculator | Python, GeoPandas, Rasterio, Jupyter |
| Dane | Sentinel-2 L2A, 23.10.2026 | Sentinel-2 L2A, 6.10.2026; dzielnice, szkoły i syntetyczne czujniki PM2.5 |
| Otwórz | [Projekt QGIS](projekt.qgz) · [mapa NDVI](ndvi.png) | [Opis i screeny](opole/README.md) · [wyniki](opole/wyniki/) |

## Wrocław — NDVI w QGIS

Wskaźnik obliczono według wzoru **NDVI = (NIR − RED) / (NIR + RED)**. Pasmo `B08` to NIR, a `B04` to RED. W kalkulatorze rastra QGIS:

```text
("NIR@1" - "RED@1") / ("NIR@1" + "RED@1")
```

1. Wczytano pasma B04 i B08 ze sceny Sentinel-2 L2A oraz podkład satelitarny.
2. Obliczono NDVI i ustawiono paletę `RdYlGn` na skali od −1 do 1.
3. Zapisano [raster `ndvi.tif`](ndvi.tif), [mapę](ndvi.png) i [projekt QGIS](projekt.qgz).

<a href="ndvi.png"><img src="ndvi.png" alt="Wrocław: barwy naturalne i poprawny NDVI" width="900"></a>

**Korekta na tej gałęzi:** w starszym projekcie nazwy warstw `NIR` i `RED` wskazywały odwrotne pliki B04/B08. Poprawiono źródła w `projekt.qgz` i przeliczono raster. Dawny wynik miał średnią −0,411, poprawny ma **+0,411**. [Zrzut wzoru](screenshots/wzór.png), [ustawień stylu](screenshots/styl.png) i [pobierania danych](screenshots/copernicus.png) dokumentuje wcześniejsze kroki w QGIS; aktualny wynik jest na mapie powyżej.

## Opole — pełne ćwiczenie GeoPandas i Rasterio

W [katalogu `opole/`](opole/README.md) są pliki wejściowe, wykonane notatniki, obliczony GeoTIFF i GeoPackage, tabele oraz **cztery zrzuty naszego kodu i wyników**. CSV został oczyszczony ze 145 do 130 pomiarów. Analiza obejmuje 29 dzielnic i 19 szkół; średnie NDVI ważnych pikseli wynosi 0,553.

[Przejdź do opisu, wyników i galerii screenów →](opole/README.md)

## Zawartość repozytorium

| Ścieżka | Zawartość |
|---|---|
| [`Browser_images/`](Browser_images/) | Pasma i zobrazowania dla Wrocławia |
| [`projekt.qgz`](projekt.qgz), [`ndvi.tif`](ndvi.tif), [`ndvi.png`](ndvi.png) | Poprawiony projekt i wynik Wrocławia |
| [`opole/`](opole/README.md) | Pełna analiza Opola, dane, wyniki i screeny |
| [`projekt2.qgz`](projekt2.qgz) | Starszy eksperyment QGIS dla Opola; zawiera odwołania do zewnętrznego TIFF-a i warstw tymczasowych |

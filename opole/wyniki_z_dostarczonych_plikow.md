# Wyniki z dostarczonych plików

Analiza dotyczy plików `pm25_districts.gpkg`, `pm25_districts.geojson` i `ndvi.tif` przesłanych przez użytkownika. `ndvi (1).tif` ma inną siatkę (500 × 400, EPSG:32633) i jest osobnym rastrem; nie łączyłem go z dzielnicami Opola.

## PM2.5 — Opole

GeoPackage zawiera **29 dzielnic** i **130 wyczyszczonych czujników**. Trzy dzielnice nie mają czujnika. Najwyższe średnie wśród dzielnic z co najmniej trzema czujnikami:

| Dzielnica | Średnie PM2.5 [µg/m³] | Czujniki |
|---|---:|---:|
| Stare Miasto | 29,6 | 3 |
| Śródmieście | 26,8 | 7 |
| Zaodrze | 22,5 | 6 |

## NDVI — scena satelitarna

Raster `ndvi.tif` ma **1348 × 1736 pikseli**, CRS **EPSG:2180** i piksel **10 × 10 m**. Ważnych jest **2 115 847** pikseli; średnie NDVI wynosi **0,553** (zakres -0,636 do 0,931). Klasy obejmują *całą scenę*, także teren poza granicami Opola.

| Zakres NDVI | Piksele | Powierzchnia [ha] | Udział ważnych pikseli |
|---|---:|---:|---:|
| < 0 | 17 876 | 178,76 | 0,8% |
| 0–0,2 | 247 865 | 2 478,65 | 11,7% |
| 0,2–0,5 | 544 724 | 5 447,24 | 25,7% |
| ≥ 0,5 | 1 305 382 | 13 053,82 | 61,7% |

Najwyższe średnie NDVI w dzielnicach pokrytych sceną w co najmniej 50%:

| Dzielnica | Średnie NDVI | Przybliżone pokrycie sceną |
|---|---:|---:|
| Grudzice | 0,717 | 100,0% |
| Nadodrze | 0,661 | 100,0% |
| Malina | 0,539 | 100,0% |

Stare Miasto ma średnie NDVI **0,362**. Względnie niski NDVI w tej dzielnicy współwystępuje z najwyższą średnią PM2.5 w dostarczonym zbiorze; sama ta obserwacja nie dowodzi związku przyczynowego. Pokrycie Zaodrza to tylko około **40%**, więc jego średnia NDVI nie opisuje całej dzielnicy.

![Podgląd NDVI Opola z granicami dzielnic](ndvi_opole_preview.png)

Kolory: czerwony = niski NDVI, żółty = pośredni, zielony = wysoki; jasne pola = brak danych. Ciemne linie oznaczają granice dzielnic. Mapa została ponownie wyrenderowana z rastra obliczonego w pełnym przebiegu.

## Zakres odtworzenia

Ta tabela dotyczy plików wynikowych przesłanych wcześniej przez użytkownika. Pliki potrzebne do pełnego procesu pobrano później do [`dane/`](dane/), a obliczone ponownie wyniki zapisano w [`wyniki/`](wyniki/). Oba pełne notatniki zostały uruchomione; `analiza_dostarczonych_wynikow.ipynb` pozostaje niezależnym sprawdzeniem czterech wcześniejszych plików.

Statystyki strefowe policzono na pikselach, których środki znajdują się w poligonach. Udział pokrycia jest przybliżony na granicach poligonów.

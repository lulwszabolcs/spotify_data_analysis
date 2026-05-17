# Spotify & YouTube Adatelemzés

A projekt egy Spotify és YouTube adatokat tartalmazó adathalmaz tisztítását, elemzését és vizualizációját mutatja be. A projekt célja az adatok előkészítése, statisztikai elemzése és látványos grafikonokon keresztüli bemutatása.

## A projekt tartalma

A feladat során az alábbi műveleteket végezzük el:

### 1. Adattisztítás és Előkészítés
- **Hiányzó adatok kezelése:** A zenei tulajdonságok (Loudness, Acousticness, stb.) hiányzó értékeit az adott előadó többi számának átlaga alapján töltjük fel.
- **Típuskonverzió:** A numerikus értékeket (pl. Views, Likes, Stream) egész számmá, a logikai értékeket (Licensed, official_video) pedig boolean típussá alakítjuk.
- **Szűrés:** Eltávolítjuk a felesleges oszlopokat (`Url_spotify`, `Uri`) és a hibás adatokat tartalmazó sorokat.

### 2. Adatelemzés
- Meghatározzuk a YouTube videóval rendelkező zeneszámok arányát.
- Megkeressük a 10 "legtáncolhatóbb" (legmagasabb átlagos `Danceability`) előadót.
- Összehasonlítjuk a legtöbbet streamelt és a legtöbbet nézett előadókat.

### 3. Vizualizáció
- **Összehasonlító diagram:** A top 10 streamelt előadó Spotify és YouTube nézettségének összevetése duplatengelyes oszlopdiagramon.
- **Korrelációs mátrix:** A zenei jellemzők és a népszerűség közötti összefüggések vizsgálata hőtérképen.
- **Előadók összehasonlítása:** J. Cole, Kendrick Lamar és Drake teljesítményének összehasonlítása egyedi kördiagramokon keresztül.

## Fájlszerkezet

- `bead.ipynb`: A forráskódot és a vizualizációkat tartalmazó Jupyter notebook.
- `spotify_yt_cleaned.csv`: A tisztított, elemzett adathalmaz.
- `pybead2.pdf`: Az eredeti projektfeladat leírása.
- `README.md`: Ez a dokumentációs fájl.

## Telepítés és Futtatás

A projekt futtatásához Python környezetre és az alábbi könyvtárakra van szükség:

```bash
pip install pandas numpy matplotlib seaborn
```

A notebook megnyitásához:

```bash
jupyter notebook bead.ipynb
```

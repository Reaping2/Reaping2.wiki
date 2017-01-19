# Miről szól
Az alábbiakban lépésről lépésre megtudhatod az alapjait annak, hogyan adj hozzá új content-et a játékhoz. A grafikusok már most imádják, pedig még el sem olvasták. Te is szeretni fogod. YES YOU! Részletes leírást később készítek arról, hogy konkrétan milyen komponenseket és paramétereket állíthatsz még be. Itt tényleg bevezető jelleggel, hogy gyorsan tudj kipróbálni valami újat. Ugorjunk hát neki!

# Esetek
Vegyünk sorra néhány egyszerű előforduló esetet!

## Háttér hozzáadása
### Megrajzol
Szeretnél füvet rajzolni, mert van aki ilyet RAJZOL.
![](https://github.com/HalalUr/Reaping2/blob/master/run/data/sprites/tutorial/blue_grass200/blue_grass200.png?raw=true)
Hopsz kék lett maradhat? Igen mert senki nem mondta, hogy zöld füvet kell rajzolni. Müvészet!
- Bemásolod a helyére! data/sprites/..
- Ez legyen most a data/sprites/tutorial/blue_grass200 mappa
- A neve pedig blue_grass200.png, mert ez a konvenció!
(200x200-as kép, úgyhogy blue_grass200 a neve. Szorgalmas voltam, és eleve jó mappába raktam szép névvel. Erre bátorítalak téged, is mert akkor nem kell újabb 16 órát azzal töltenem, hogy rendbe rakjam a data mappát.)
Kép megvan, most mi jön?

### Sprite-ot csinál
Következő lépés, hogy egy leíró fájlt készítesz hozzá!

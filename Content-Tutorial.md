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
Következő lépés, hogy egy leíró fájlt készítesz hozzá! Ugyanabba a mappába:
- Készítesz egy blue_grass200_s.json fájlt, aminek a tartalma:
    [
        {
            "texture_path":"blue_grass200.png",
            "actor_visuals":
            [{
                "animations" : 
                [{
                    "w" : 200,
                    "h" : 200,
                    "name" : "body_idle",
                    "phases":[{"x":0,"y":0}],
                    "scale" : 1.0
                }], "name" : "blue_grass200"
            }]
        }
    ]

Emlékeztetőül, erről egy bővebb leírás található: [Data mappa](https://github.com/Reaping2/Reaping2/wiki/Data-mappa) Most csak a minimális technikai részletekre szorítkoznék.
- "texture_path" legyen a blue_grass200.png neve.
- "animations" roppant egyszerű lesz, mert csak egy animációs fázis van, és buta is a fű mert csak úgy áll egy helyben és nem csinál semmit. Ezért:
 - "w" legyen a szélessége pixelben azaz 200.
 - "h" legyen a magassága pixelben azaz 200.
 - "name" az animáció neve, ami bizony "body_idle" mert így fogja felismerni a recognizer később
 - "phases" egy fázis van, és az a bal felső sarokra mutat ami [{"x":0,"y":0}] így fejezhető ki.
 - "scale" a fű látható része és az a rész amihez ütközni lehet megegyezik - mivel nem lehet vele ütközni - ezért ez 1.0. (erről bővebben később, nem baj, ha nem érted, nem tudok úgyse fogalmazni rendesen!)
- "name" ez pedig legyen blue_grass200, későbbiekben ezzel lehet erre a sprite-ra hivatkozni. Ez lesz az ID-ja.


# content nevezéktan
## sprites
Az alábbi néhány kategória leírja, hogy mit hogyan nevezzünk el, és mikor mit használjunk a sprites-ban.
Jelenleg a sprites/rogue mappa rendezve van.
### png
- új png-k kerüljenek a **sprites**-ba, (_textures obsolete ne haszáld_)
- minden kisbetűvel pl. backgrounds, creeps
- alulvonással elválasztva a szóhatárok pl. dragon\_stone
- png neve tartalmazhatja a méretet pl. grass200
- ha többféle méret is van belőle akkor mindegyik tartalmazza pl. mud100, mud50
- méretet közvetlen a név mellé és nem elválasztva alulvonással pl. **grass200.png <- ok** (_grass\_200.png_ <- nem ok)

### json
- neve megegyezik a png nevével végén egy **"\_s"** pl. bush50_s.json
- egy json azonos mappán belül leírhat több png-t is. a neve ekkor legyen általános pl. wood_block50_s.json (wood_block50_left.png és wood_block50_right.png)

### mappák
- minden önálló egység kerüljön mappába/almappába. pl. sprites/rogue/walls/ore/ore_wall50/ és sprites/rogue/walls/ore/ore_wall100/

## actors
Az actors mappa nevezéktana. actors/rogue rendezve van jelenleg.

### actor leíró
- elnevezési szabályok mint a sprites-nál, a végén **"\_a"** pl. grass200_a.json

### actor recognizer
- elnevezési szabályok mint a sprites-nál, a végén **"\_r"** pl. grass200_r.json

### editor target
- elnevezési szabályok mint a sprites-nál, a végén **"\_t"** pl. grass200_t.json

### mappák
- ha van értelme kövesse a sprites mappa szerkezetét pl. falak, hátterek, egyszerű tárgyak
- minden önálló egység legyen külön mappában/almappában pl. actors/rogue/foregrounds/tree/

# content mi micsoda
## sprites
Ide kerül be a nyers content png formájában. Minden png-hez egy json leíró fájl, ami megmondja az engine-nek, hogy hogyan értelmezze a kapott képet.
Egy png tartalmazhat több sprite-ot, több animációs fázist is.

    [
        {
            "texture_path":"waypoint_off.png",
            "actor_visuals":
            [{
                "animations" : 
                [{
                    "w" : 200,
                    "h" : 200,
                    "name" : "body_idle",
                    "phases":[{"x":0,"y":0}],
                    "scale" : 2.5,
                    "secs_to_end" : 0.55
                }], "name" : "end"
            }]
        }
    ]

ahol:
### texture_path
a leírni kívánt png

### actor_visuals
minden további információ

### animations
itt kell meghatározni pl. a kép/animációs kocka méreteit, hány kocka van
- "w" - szélesség
- "h" - magasság
- "name" - animáció neve - később a recognizerek és rendererek ezeket rajzolják ki
- "phases" - egy vagy több animációs képkocka bal felső sarka
- "scale" - az actor ütközési méretéhez viszonyított szorzó. (egy pók lábai nem ütköznek csak a teste. a teste 50x50 míg az egész kép 100x100 akkor ez a szorzó x2)
- "secs_to_end" - az összes képkocka lejátszásának hossza másodpercben

### name
egyedi azonosító, amivel később tudunk erre a sprite-ra hivatkozni.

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
- többesszámot csak gyűjtőmappákban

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

## special
- a borderek speciális nevezéktannal rendelkeznek. minden entitásnak - általában falak - lehet speciálisan külső és/vagy belső bordere.
- külső borderekre
    - _top_outer_border.png
    - _right_outer_border.png
    - _bottom_outer_border.png
    - _left_outer_border.png
- külső sarokpontok
    - _topright_outer_border.png    
    - _bottomright_outer_border.png
    - _bottomleft_outer_border.png
    - _topleft_outer_border.png
- belső borderek _outer_ kulcsszó nélkül pl. wall_top_border.png
- ha egy elemből több variácót szeretnél engine támogatással, akkor az első neve maradjon a szokásos, a többi mögé még egy \_1 \_2 satöbbi kerülhet pl. wall_left_border.png, wall_left_border_1.png, wall_left_border_2.png (3 különböző variáció)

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

## actors
Az actorsba kerül minden fizikai dolog leírásra a játékban. Egy lény, egy tárgy, háttér bármi amit látunk, él vagy mozog. Egy mappán belül háromféle leíró json file lehet.
### actor leíró
Az actor leíró _a.json végű. Ez írja le, hogy egy entitás hogyan viselkedik, mik a tulajdonságai. Eszik-e vagy isszák.

    [
        {
            "name":"rogue_grass200",
            "components":
            [
                {"name":"position_component"},
                {"name":"renderable_component",
                    "set":[{"layer":"background", "receive_blood": 1, "receive_shadow": 1}]
                },
                {"name":"collision_component",
                    "set":[{"class":"no_collision", "radius":200}]
                }
            ]
        }
    ]

 - "name" - egyedi azonosító az actorhoz. A vele megegyező nevű sprite-okkal köti össze az actort.
 - "components" - attól függően fog viselkedni egy aktor, hogy milyen komponensek kerülnek bele. (bővebben a komponensekről később)
 
### actor recognizer leíró
 A _r.json végű fájlok. Recognizer-ek és rendererek egy aktorhoz. Ez határozza meg, Hogy mikor melyik sprite legyen kirajolva egy aktorhoz.
 Mozgás közben a mozgás animáció, álláskor az idle. Ha meghal akkor a halál. Különböző recognizerek - ezek ismerik fel, hogy épp mit csinál egy aktor, és különböző renderer-ek  vannak.- ezek rajzolják ki.
 
     [
        {
            "name":"skull",
            "recognizers":
            [
                {"recognizer":"death",
                    "renderer":"death"},
                {"recognizer":"idle",
                    "renderer":"idle"},
                {"recognizer":"move",
                    "renderer":"move"}
            ],
            "type":"recognizer_desc"
        }
     ]
     
- "name" - egyedi azonosító az actorhoz. Ez köti össze a recognizer leírót az aktorral.
- "recognizers" - felsorolhatóak a recognizer-renderer párok
- "type" - engine-nek kell, hogy rájöjjön, hogy ez egy recognizer leíró, és ne a nevezéktanból kelljen kitalálnia

### editor target
A _t.json végű fájlok. Ha szeretnénk, hogy editorban is látszódjon az actor, fel kell venni egy ilyen file-t is. Leírása a README.txt-ben található az editor_targets mappában.

    [
        {
            "target_name": "wall_target" ,
            "name": "skull" ,
            "setters":
            {
                "cursor_id": "skull" ,
                "actor_id": "skull"
            },
            "type":"target_desc"
        }
    ]


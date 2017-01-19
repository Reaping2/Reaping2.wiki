# Miről szól
Mielőtt nekiugrasz ennek a tutorialnak erősen javasolt ennek az oldalnak az elolvasása: [Data mappa](https://github.com/Reaping2/Reaping2/wiki/Data-mappa)!

Az alábbiakban lépésről lépésre megtudhatod az alapjait annak, hogyan adj hozzá új content-et a játékhoz. A grafikusok már most imádják, pedig még el sem olvasták. Te is szeretni fogod. YES YOU! Részletes leírást később készítek arról, hogy konkrétan milyen komponenseket és paramétereket állíthatsz még be. Itt tényleg bevezető jelleggel, hogy gyorsan tudj kipróbálni valami újat. Hogy hatékonyan tudj haladni, javaslom nyisd meg a data mappádat a játék mellett, és kövesd az itt leírtakat benne! Ugorjunk hát neki!

# Easy way
A legegyszerűbb, ha átírsz valami létező dolgot ésszerűen. Felülcsapsz valamit ami már eleve ott van. Egy régi falat, vagy egy régi hátteret. 

# Level 2
De néha ennél többre vágysz. Lehet, hogy a fal 100x100-as de te egy 150x150-eset szeretnél kipróbálni! Még ekkor is felülcsaphatod, és ésszerűen átírod a sprite leírót (lásd lent) "w":150 "h":150, meg az actor leírot (lásd lent) hogy a collision_component radius legyen 150.

# Ultimate
Mert nagy király vagy. Te szeretnéd megtartani az eddigi dolgokat, és kiegészíteni a tiéddel. Ezzel segítesz a legtöbbet, mert akkor nem nekem kell beraknom majd később, hanem már te berakod a contentbe. Ez a dolog könnyebb mint gondolnád! Leírva viszont ordas nagy szopásnak néz ki. De higgy nekem, 2-3 alkalom után ez egy rutinszerű művelet lesz!

# Esetek
Vegyünk sorra néhány egyszerű előforduló esetet!

## Háttér hozzáadása (eset I.)
Ezt az esetet megtalálod a data/sprites/tutorial és a data/actors/tutorial alatt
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
Következő lépés, hogy egy leíró fájlt készítesz hozzá! Ne rémülj, meg ezt az esetek döntő többségében odacopyzod valahonnét, és azt a pár releváns adatot átírod! Ugyanabban a mappában (data/sprites/tutorial/blue_grass200) a következőt teszed:
- Készítesz egy blue_grass200_s.json (s mint sprite) fájlt, aminek a tartalma:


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

### Actort készít
Ez egy izgalmas rész, a lehetőségeid itt eléggé robbanásszerűen megnőnek, de te ezzel mit se törődj, mert itt is a copyzást javaslom. Átírni viszont jóval kevesebb részt kell majd, ha jól copyzol! Külön leírás fog szólni arról, hogy itt mily csodás dolgokra nyílik lehetőséged később. De nem most!
- készítesz egy mappát az actornak data/actors/tutorial/blue_grass200
- ebben fogsz ezentúl dolgozni. készíts egy blue_grass200_a.json fájlt. (a mint actor.)


        [
            {
                "name":"blue_grass200",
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


- "name" a sprite-od ID-je, azaz: blue_grass200. (ez valójában az actorod id-je, és a sprite id-je kell, hogy ezzel megegyezzen, de mi volt előbb a tyúk vagy a tojás?)
- "components" ide kerülhet mindenféle dolog amit az actor művelni tud. De nekünk buta aktor kell úgyhogy:
 - "name":"position_component" mert szeretnénk, hogy legyen pozíciója a térképen. Koordinátái konkrétan.
 - "name":"renderable_component" ő kell ahhoz, hogy ki legyen rajzolva a térképre.
  - "layer":"background" így ő a háttérre lesz rajzolva
  - "receive_blood": 1 - esik rá vér
  - "receive_shadow": 1 - meg árnyék
 - "name":"collision_component" ki kell fejeznünk, hogy mi módon fog ütközni a többi aktorral.
  - "class":"no_collision" hát sehogy :)
  - "radius":200 ez az "ütközési" mérete az actornak. Ez a méret van beszorozva a scale-lel a sprite-ból, és így jön ki a végén a valós méret. Erre figyelj, mert ezt át kell írnod, ha nem 200x200-as a képed!

### Recognizert állít
Majdnem ott vagyunk. A rendszer úgy működik, hogy érti, hogy aktor, meg érti hogy sprite. Látja a png-t, és ezeknek örül. De kirajzolni ennyiből még nem fogja! Roppant egyszerű oka van, azért nem, hogy az actorod tudjon különböző mozgásokat végezni. Meghalni, futni, állni, énekelni, cincogni, vagy bármi extrém perverz dolgot ügyködni, amire gondolni sem merek de Csilla vagy Hellx vagy Sin már rég megszülte éjsötét lélekbugyrában.
Ez az aktor viszont buta!
- blue_grass200_r.json kerüljön a data/actors/tutorial/blue_grass200 mappába. (r mint recognizer).

        [
            {
                "name":"blue_grass200",
                "recognizers":
                [
                    {"recognizer":"idle",
                        "renderer":"idle"}
                ],
                "type":"recognizer_desc"
            }
        ]

- "name" a szokásos. az actor ID-je.
- "recognizers" ide most egy recognizer és egy renderer páros kerül
 - "recognizer":"idle" ez a recognizer azt ismeri fel, hogy az actor éppen nem mozog. (áll egy helyben, akkor szól a hozzá tartozó renderernek, hogy rajzolja ki
 - "renderer":"idle" ha a hozzá tartozó recognizer úgy látja - és most mindig így fogja látni - ő kirajzolja a "body_idle" animációs fázist. (emlékszel, ezt állítottuk be névnek az animations részben a sprite-nál? lapozz csak vissza!)
- "type":"recognizer_desc" ez a blokk egy recognizert írt le. Technikai infó. Minden recognizer leírónál ez marad!

### Target az editornak
Tulajdonképpen erre nem lenne szükség, ha droidok lennétek, és nem emberi lények! Mert a fentiekből az engine már ki tudja rajzolni az aktort. Csak mi emberi lények bénák vagyunk, és szeretjük elhelyezni egy fain kis grafikus editorban (tm) az újonnan készített actort a pályára, és nem pedig beírni kézzel valami katyvasz json fájlba mint az állatok! Ezért készítesz egy target leírót az editornak (ez is copypaste):
- blue_grass200_t.json kerüljön a data/actors/tutorial/blue_grass200 mappába. (t mint target).

        [
            {
                "target_name": "wall_target" ,
                "name": "blue_grass200" ,
                "setters":
                {
                    "cursor_id": "blue_grass200" ,
                    "actor_id": "blue_grass200"
                },
                "type":"target_desc"
            }
        ]

 - "target_name": "wall_target" - a wall_target egy egyszerű target, azt mutatja, és azt teszi le amit kell. nagyrészt ezt fogjuk használni.
 - "name" nincs itt semmi meglepetés, ez az actor Id-je
 - "setters"
  - "cursor_id": "blue_grass200" - amikor még nem tetted le az actort az editorban, az itt megadott actor lesz az egered. Hát nekünk a blue_grass200 az egerünk, jó az!
  - "actor_id": "blue_grass200" - amikor leteszed ezt az aktort fogja letenni. Pont a blue_grass200 kell.
 - "type":"target_desc" technikai infó, ez mindig legyen itt.

## Animációs aktor hozzáadása (eset II.)
Teljesen hasonló a fentihez, úgyhogy engedd meg, hogy a mostani contentből hozzak elérési utat, és had emeljek onnét ki idetartozó részt! Ha hasonlót szeretnél hozzáadni, akkor ollózd össze nyugodtan már létezőkből te is!
### sprite és png
Tulajdonképpen csak ez más! a run/data/sprites/rogue/creeps/skull alatt találsz egy jó példát! skull_move.png:

![](https://github.com/HalalUr/Reaping2/blob/master/run/data/sprites/rogue/creeps/skull/skull_move.png?raw=true)

Ez egy hosszú animációs "csík". Nem kell egymás mellé raknod, teheted több sorba is. 2k-nál ne legyél szélesebb!
Azonban ügyelj rá, hogy minden képkocka mérete megegyezzen! skull_s.json-ből a releváns:

    [
        {
          "actor_visuals" : [
             {
                "animations" : [
                   {

...

                      "name" : "body_idle",
                      "phases" : [
                         {"x" : 0,"y" : 0},
                         {"x" : 100,"y" : 0},
                         {"x" : 200,"y" : 0},
                         {"x" : 300,"y" : 0},
                         {"x" : 400,"y" : 0},
                         {"x" : 500,"y" : 0},
                         {"x" : 600,"y" : 0},
                         {"x" : 700,"y" : 0},
                         {"x" : 800,"y" : 0},
                         {"x" : 900,"y" : 0},
                         {"x" : 1000,"y" : 0},
                         {"x" : 1100,"y" : 0},
                         {"x" : 1200,"y" : 0},
                         {"x" : 1300,"y" : 0}
                         ],
                      "scale" : 3.0,
                      "w" : 100,
                      "h" : 100,
                      "secs_to_end" : 1 
                   }
                ],
                "name" : "skull"
             }
          ],
          "texture_path" : "skull_move.png"

...

        }
       
    ]

Itt látod, hogy ez a koponya body_idle-ben is "repül" úgyhogy meg kell adni az összes animációs fázis bal felső sarkát. És egy képkocka méretét! 100x100 és az animációs fázisok egymást követik jobbra, úgyhogy 0,0 100,0 200,0 és így tovább.
Érdekesség: "scale": 3.0 -ra van állítva, mert neki az "ütközési" mérete kicsi (szárnyait nem szeretnénk hogy ütközzön) data\actors\rogue\creeps\skull\skull_a.json -ból:

            {"name":"collision_component",
                "set":[{"class":"creep", "radius":30}]
            }, 

30x30. Ezt felszorzod 3-mal, és egy olyan 90x90-es méret ki is jön. Így nagyjából a feje fog ütközni. és a sprite amit kirajzol az ütközéshez képest középpontosan fel lesz nagyítva a 30x30 háromszorosára.

Animációt bármire tehetsz gyakorlatilag. Falra ellenségre, vízre mindenre!

## Border (eset III.)
Bővebben olvashatsz arról, hogy hogyan kell szépen elnevezni a bordert:
[Data mappa](https://github.com/Reaping2/Reaping2/wiki/Data-mappa)

Border egy fancy feature, hogy ne legyen nagyon "kockás" egy pálya. Okosan az engine kirek a falak mellé kis kilógó bordert, hogy csinos legyen minden. Erre látsz egy jó példát: sprites\rogue\walls\ore\ore_wall100\

A sprite leíró eléggé adja magát. Lehet, hogy változni fog, de most minden sprite-ot egyesével meg kell itt adni. ami nem nagyon nehéz mert egy fájlon belüli átnevezéssel egy copy után megoldható!

Itt már variációkat is láthatsz borderenként és falanként is. Ezt is kezeli az engine. De ehhez az aktort is okosan kell megadnod, és a recognizer renderert is!

Tekintsd meg az alábbi mappát a data mappádban:
actors\rogue\walls\ore\ore_wall100\
az actor leírónak tartalmaznia kell egy border_component-et, ettől lesz border. Ha varianciát szeretnél a borderben akkor:

            {"name":"border_component",
                "set":[{"random_sprites":[1,1,1]}]
            }

ahol [1,1,1] adja meg, hogy melyik bordert milyen valószínűséggel rakja le 3 féle border van (rogue_ore_wall100_x_border, rogue_ore_wall100_x_border_1, rogue_ore_wall100_x_border_2) ezeknek a súlyát adhatod itt meg. mindegyikből egyforma valószínűséggel fog választani.

Ugyanezt megteheted az actor "testével" is:

            {"name":"renderable_component",
                "set":[{"layer":"buildings", "cast_shadow":1,
                    "random_sprites":[3,1,3]}]
            },

Itt látod, hogy a ore_wall100 és ore_wall100_2-őt azonosan nagy eséllyel fogja választani, és 7-ből egyszer az ore_wall100_1-et. ore_wall100_3-at pedig nem használ, hiába van hozzá png :).

Kell még egy border recognizer, és egy border renderer még, hogy szép bordert rajzoljon az engine:

        "recognizers":
        [
            {"recognizer":"idle",
                "renderer":"idle"},
            {"recognizer":"border",
                "renderer":"border"}
        ],


Ha ezt mind megértetted akkor nagyon okos vagy, én elsőre nem érteném meg, és kérdeznék! Tedd te is ezt Slack-en.

# Editor
Minden adott, már csak le kell raknod az aktort, és nézni a csodát. Ehhez először is update_data.bat-ot indítsd el. Ez lefrissíti a data.pkg fájlt a data mappa alapján. (betömöríti oda a data mappát). Erre MINDEN módosítás után szükség van. M.I.N.D.E.N. módosítás után.

- Futtasd le update_data.bat
- Indítsd el a main.exe-t és választ ki az Editor-t!
- Válaszd ki grafics_test. (ilyen szó amúgy nincs a valóságban!)

Editorban vagy.
- "m" betű a nagy menüt előhozza
- "actors" actorokkal ügyködhetsz. nyomj hát rá!
- "target" bejutsz a target választó menübe
- "mapitem" ide kerül a wall_target típusú target.
- ha mindent jól csináltál itt fogod megtalálni az actorodat! (nagy valószínűséggel nem csináltál jól mindent. ezt a json dolgot meg kell ám szokni!)
- válasd ki az actort vagy kérj segítségt slack-ken, ha elakadtál, és feladnád épp
- nyomd meg a "space" billentyűt
- rakd le az aktort párszor.
- majd "m" és "save"
- kilépsz, update_data.bat és kipróbálod

# Kipróbálod
- update_data.bat <<< nem felejtetted el.
- main.exe
- START-> READY-> Free for all-> grafics_test-> Play
- és voila!

ENNYIRE EGYSZERŰ
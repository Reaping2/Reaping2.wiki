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
- elnevezési szabályok mint a sprites-nál, a végén **"\_t"** pl. grass200_r.json

### mappák
- ha van értelme kövesse a sprites mappa szerkezetét pl. falak, hátterek, egyszerű tárgyak
- minden önálló egység legyen külön mappában/almappában pl. actors/rogue/foregrounds/tree/
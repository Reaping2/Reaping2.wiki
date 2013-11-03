Többféle méretarányt is illenék támogatni, ezt kétféleképp lehet megoldani, pure vektoros uijal, illetve régiókra bontott raszteres uijal.
(vagy méretarányonkénti raszteres megoldással persze, de az brutál sok rajzolás, úgyhogy elvetettem)

A régiókra bontott megoldás a rokonszenves, mert ott lehet a játékkal összeillő uit csinálni, és ezt elég egyszer.

A lényege:

a screent felbontjuk 9 régióra (3*3), mondjuk a 4x3 képarányhoz.

a ui engine garantálja, hogy ez egyes régiók semmilyen felbontásban sem overlapelnek egymással

az egyes régiókon  belül a képarány fix, 4x3-as

az egyes régiók mérete, és a közöttük lévő távolságok változnak dinamikusan, teljes screen méretaránytól függően. ez persze automatikus.
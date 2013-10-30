Ez változhat, és még változni is fog, csak igyekszem nagyjából összeszedni.


Minden actor elkezdhet csinálni valamilyen action-t. Ezek lehetnek többek között járás, halál, lövés, fegyver töltése, akna elhelyezése, creep spawnolása etc.

Ezeket az akciókat előre el kéne dönteni, meghatározott számúak, és c++ban implementáltak.

Ami adatfileból jön, az az ő paraméterezésük: spawnolt creature típusa, akció időtartama, hogy megszakítható-e vagy sem.

Egy actiont az actor a controller hatására kezd el, és az update metódusa lépteti ezt is: növeli az action state-et 0 és 100 között, hogy mennyivel, az az action duration v speed paraméterétől függ.

(?) Lehetne különböző effekteket triggerelni, mikor a state egy-egy százalékértéket átlép. Pl. amint 50% fölé kerül a state, mindenki veszít 3 életet. És eldob egy random kártyát. Jó, azt nem.

----

Ez eddig core szint, megjelenítésről most lesz szó.

Szóval a renderer ismeri egy-egy actorról, hogy milyen actiont hajt végre, és annak hányadik százalékánál tart. Ez alapján egy sprite-progression megfelelő elemét ki tudja választani, és azt rendereli ki.
Szóval a renderer nem foglalkozik az animálás időzítésével. Ő csak kirajzolja a scene pillanatnyi állapotát.

És lesz még egy Asset is a controller, meg az Action között. Ez fogja tudni vezérelni az Actionököt :D
Info needed on the UI:
* player hp
* actual weapon/item ids and stats
* aura ids and durations
* ammo
* current values of settings

pretty much all int32_t

what goes back:
* start scene (id,save id)
* end scene
* pause scene
* resume scene
* modify settings
* load other ui

a select few well defined functions with well defined arguments

	BL:
	Scene
	-> load, start, pause, resume, stop
	Player
	-> pos, hp, item ids, auras [id, duration], ammo
	(level, xp, xp to level)


	model előnye:
	+könnyen bővíthető, egy helyen kell az accesshez hozzányúlni
	+teljesen dinamikus meg automatikus
	+fallback egyszerű
	hátránya:
	-nincs fordítási idejű ellenőrzés, hibákat csak assertek jelzik
	-a uinak ugyanúgy ismernie kell az exportált modeleket
	-fvhívások implementálása nem triviális (argumentumok... std::vector<int> const& ? vagy mi? ha std::vector<int> az arg fixen, akkor direkt a model rendszernek írjuk a fvt, ami nem rokonszenves)

	proxy object:
	+fordítási időben ellenőriz, nem lehet rosszul hívni
	+nincs szükség fallbackre
	+a ui csak őt ismeri, a játéklogika felépítéséhez semmi köze
	+fvhívások könnyen implementálhatóak
	+adatlekérdezés egy helyre fut be, így dummy értékek megadása triviális
	hátránya:
	-kevésbé általános
	-új funkció hozzáadásához két helyen kell a kódhoz nyúlni
	-player elérése nemtriviális (player controller smartptr/singleton?)
	-kell egy string->fv mapping, hogy a ui tudjon hivatkozni rá

Hosszú távon tök8. A két opció ugyanaz, más szintaxissal.

RootModel::Get()("player")("x") meg ObjectAccessor::Get().GetPlayer().GetX(). Kicsit másutt van a string->value resolution.
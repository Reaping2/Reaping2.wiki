Declaring an actor:

[

 { "name":"wall",   "components": [ { "name":"wall_collision_component" } ] },

 { "name":"player", "components": [ { "name":"collision_component" }, 

 { "name":"health_component" } ] }, { "name":"shot" }

]

Sample map event concept:

[{ "type":"spawn_creep", "creep":

     [{ "type":"wall", "modify_component":

         [

          { "name":"position_component", "values":[{ "x":100,"y":120 }]},

          { "name":"health_component", "values":[{ "health":200 }]}

         ]

     }]

}]

Same with another syntax:

[{ "type":"spawn_creep", "creep":

     [{ "type":"wall", "modify_component":

         [

          { "position_component", [{ "x":100,"y":120 }]},

          { "health_component", [{ "health":200 }]}

         ]

     }]

}]

Hungarian from skype sry:
ugye elhagyható a key, ha nincs értelme, vagy nem opcionális, vagy jobban olvasható

ezeket úgy kell felfogni, hogy események, és azon belül paraméterezések
a lehető legáltalánosabb és leghasználhatóbb módon definiálva az eseményeket
és ugye egymásba ágyazhatósági definíciók
mittomén a spawn creep-ekből betehessél 20-at egy group-ba. Az úgy nézzen ki, hogy minden creepnél megadod a groupnevet, vagy egy group legyen még köréjük
és akkor tuggyá spaw_group-ot
és akkor a creepek pozíciója relatív a groupéhoz
ILYENEKET kell végiggondolni
repeat esetleg, valami repeat value-val
azt a valuét fölhasználni mondjuk pozícionálásnál
vagy bárhol
wave, timer, satöbbi, csak hogy az alapokról beszéjjek
azzal, hogy creep-et groupot wave-et repeatet definiálsz újrafelhasználható is lesz maga a script is, hivatkozások, id-kkel (nyugodtan lehet string) egymásra, minden fincsiság. És gondolni a jövőre, hogy ha majd egyszer olyat szeretnénk, hogy
victory conditions
egyáltalán conditions
objectives, side objectives. Reward
insta fail condition.
spawnpoints, checkpoints, esetleg teleportálós checkpoint rendszer unlockolod, ha odaérsz, és a base-ről tudsz checkpointra ugrani respawnnál
itemdrop :D random számok bevonása
# Shading
## Elso kirajzolas
Egy-egy actorhoz meg lehet adni, hogy milyen primary shaderrel keruljon kirajzolasra, erre a renderable component

    "shader_id"

propertyje alkalmas. A property a shader nevet varja, pl. a water.fs, water.vs shaderek hasznalatahoz

    "shader_id":"water"

irando az actorba.
A default shader az elsodleges rajzolashoz a sprite2 nevezetu. O rajzolja ki az effektek nelkuli vilagot, illetve kirajzolja hatterbe a bump mapet is. Ha folulcsapod, akkor legy oly jo, es gondoskodj a bump map karbantartasarol.

## Postprocessing
Ezen tul lehetoseg nyilik postprocessorok megadasara. A postprocessor shaderek listajat a renderable component

    "postprocessors"

propertyjevel lehet megadni, valahogy igy:

    "postprocessors":["water_postprocess"]

Ez pl. az adott actorok lathato reszen a water_postprocess.{fs,vs} shadert futtatja.

## Extra texturak
Volt szo arrol, hogy van egy default bump mapping a vilagra. Honnan jon a bump map? Mikor megadsz egy spriteot, akkor letrehozhatsz egy ${spritenev}_normal nevu spriteot is, az eredeti spriteod animacioival. Itt tudod megadni a hasznalando normal map texturajat. Praktikus ezeket pedig ..._normal.png-nek hivni.
Legyartani tipikusan mocsokegyszeru ezt a ..._normal.sprite-ot, veszed a ....sprite filet, atmasolod, a .png ele beirod, hogy _normal, meg az actor_visualok name propertyjei vegere is.
El is kell valahogy kesziteni persze magat a _normal.png texturat, erre a gimp-normalmap plugin priman hasznalhato, az nvidianak pedig van egy ugyanilyen tudasu pluginje pshez.

Lehetoseg van megadni, hogy az actorok melyk reszet maceralja a postprocessing effect, erre a celra vannak a ..._mask.sprite, ..._mask.png fileok. Elkeszites ugyanaz, mint a bump mapnel, csak itt kezzel praktikus megcsinalni a png-t, nem pluginnal.

Van meg egy lehetoseg multitexturazasra, actor_visualokhoz megadhato egy joint_sprite_collection property, ami egy masik actor_visual-ra mutat ( ne tevesszen meg az actor_visual nev, ez maga az actor neve ). Fel lehet fuzni igy egymas utan akarmennyi actor_visualt, pillanatnyilag csak az elsot dobjuk tovabb a videokartyanak. Ez a secondarySpriteTexture nevu samplerbe kerul, SecondaryTexCoord ( layout = 1 ) pedig a hozza tartozo uv-k.
Pillanatnyilag semmi sem hasznal ilyet, kicsit meg modosulni is fog ( automatikusan kikerul majd az osszes, nem csak az elso ).

## Peldak
Ezek nagy reszere van pelda, javaslom a blue_water50, dragon_stone* lelkes bogaraszasat, ott van bump map, postprocess mask, postprocessing.

## Todo
Mi lesz itt meg?

-postprocess masknak eleg egy GL_BYTE, most kap 32 bitet. Meh.

-bump mapnek megintcsak eleg ~16 bit, most az is 32 bitet zabal. Meh.

-a secondary, ternary etc. texturakat automatice ki kell pakolni a shadereknek elerhetore, egyelore nem volt erre szukseg. amint lesz, kikerulnek

-shadowt at fogom irni a mostani naiv approachrol tobb, pontszeru fenyforrast tamogatora. meg persze zseblampa effect is lesz, ha epp ugy kell.

# Debugolas
Latni szeretned, hogy mi is tortenik. Az neha jol jon.
Erre van a settings.json:

    graphics.shown_layer : {normal, sprite_cache, bump_map, postprocess_mask}

ertekek egyiket kell belevesni, es ettol fuggoen mas-mas dolgot fogsz latni "vegso" kepkent futtataskor.

    graphics.shown_layer_pp_id : water_postprocess

ezzel lehet megadni shown_layer=postprocess_mask eseten, hogy melyk postprocessor maskjat mutassuk.

Ki lehet kapcsolni egyes postprocessorokat:

    graphics.pp_blacklist : [ "dragon_postprocess", "warp_postprocess" ]

a postprocessorok listajanak megadasaval.
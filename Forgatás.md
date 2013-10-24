boost:
szinte pofonegyszerű!
# hianyzik az osszes build mappa
bootstrap.bat

ha az megvan:

b2 --with-filesystem --with-exception --with-system --with-thread --with-date_time


glfw:
szinte pofonegyszerű!
# cmake bin mappa nincs!
maketools/build_dependencies.bat-ban írd át a VS patht, mert lusta vagyok VS detektálást kopizni, aztán futtasd.


innen már tök jól állsz.


Reaping2:

make/ mappában futtasd a premake4 <kiválasztott compiler> [pl. vs2005] [ha nincs a pathon a premake, akkor oda kell mászni érte] parancsot, ez a kellő build sln/makefile/akármit megcsinálja a build/ mappába. onnan devenv Reaping2.sln /Build v akármi.

új file hozzáadása után futtass egy premake4-et, az észreveszi az src/ alá pakolt cpp és h fileokat, meg be is zúzza neked projba.

ezt érdemes amúgy git pull után mindig megejteni, valszeg sok meglepetéstől megkímél.
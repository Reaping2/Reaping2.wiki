Forkold a repot, aztán dolgozz abban, időnként mergelve az upstreamet. különben elég nehéz dolgod lesz :)
Ajánlott telepíteni a https://hub.github.com/ progit, mocskosul megkönnyíti az életed, mikor pull requestet akarsz küldeni.

## git cheat sheat:

**git clone <repó>**   lekapja a forrást

**git add <file>**     changeset += file

**git commit**         changeset bemegy local repoba

**git push**           commitjaid felmennek remote repoba

**git pull**           update from remote

**git reset --hard HEAD^** ha valamit nagyon elkummantottal

**git checkout -- [file]** reverteli a [file] filet/fileokat (lehet benne wildcard)

**git add remote upstream https://github.com/Reaping2/Reaping2.git** hozzáadja ezt a repot a tiedhez upstream remoteként

**hub pull-request** pull requestet küld az originedből az upstream felé
Download: https://git-scm.com/downloads
next-next-...-next

**Git CMD** -t elindítjuk.

GitHub oldalon: https://github.com/Reaping2/Reaping2

"**Code**" fület megnyitjuk.

Leágazunk: Jobb felül **Fork** -ra rákattintunk.

"**Clone or download**" gombot megnyomjuk és a linket bemásoljuk CMD-be.

**CMD**-ben következő parancsokat futtatjuk (természetesen Kvakmama lecserélve a usernevedre):

Belépünk a Reaping könyvtárba: **cd d:\Reaping2\KvakmamaReaping2\**

Lemásoljuk a Reapinget a gépünkre: **d:\Reaping2\KvakmamaReaping2>git clone https://github.com/kvakmama/Reaping2.git**

**git** paranccsal kilistázhatjuk a Git helpjét.
Belépünk a Reaping2 könyvtárba: **cd Reaping2**

Most hozzáadjuk a főrepositorit: **git remote add upstream https://github.com/Reaping2/Reaping2.git**

Git státuszát tudjuk lekérdezni: **git status** 

Mikor egy fájlt módosítunk/törlünk/mozgatunk, vagy új fájlt mentünk a repóba akkor a státusz lekérdezésekor látjuk mik a változások. Ezeket kell majd becommitolni és bepusholni a főrepóba.

### Példa új és módosult fájlokra, amiket épp módosítottam:

RUN/DATA mappában vannak a képek a játékhoz.

d:\Reaping2\KvakmamaReaping2\Reaping2>git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   run/data.pkg
        modified:   run/data/actors/end.json
        modified:   run/data/sprites/end.json
        modified:   run/settings.json
        modified:   run/update_data.bat

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        run/concrt140.dll
        run/data/textures/rogue/objects/
        run/libpng16.dll
        run/log.txt
        run/log_local.txt
        run/main.exe
        run/msvcp140.dll
        run/ogg.dll
        run/portaudio_x86.dll
        run/r2pkg.exe
        run/save/
        run/vccorlib140.dll
        run/vcruntime140.dll
        run/vorbis.dll
        run/vorbisfile.dll
        run/zlib.dll
        run/zlibd.dll

no changes added to commit (use "git add" and/or "git commit -a")

Ha a run/data könyvtárban lévő összes dolgot be akarom majd pusholni, akkor először addolnom kell a repóhoz.
**d:\Reaping2\KvakmamaReaping2\Reaping2>git add run/data**

Majd lekérdezem a git státuszát:

**d:\Reaping2\KvakmamaReaping2\Reaping2>git status**

On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        modified:   run/data/actors/end.json
        modified:   run/data/sprites/end.json
        new file:   run/data/textures/rogue/objects/waypoint.png

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

        modified:   run/data.pkg
        modified:   run/settings.json
        modified:   run/update_data.bat

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        run/concrt140.dll
        run/libpng16.dll
        run/log.txt
        run/log_local.txt
        run/main.exe
        run/msvcp140.dll
        run/ogg.dll
        run/portaudio_x86.dll
        run/r2pkg.exe
        run/save/
        run/vccorlib140.dll
        run/vcruntime140.dll
        run/vorbis.dll
        run/vorbisfile.dll
        run/zlib.dll
        run/zlibd.dll

Majd becommitolom. Ekkor mindíg írni kell egy commit messaget, amiben röviden le van írva mit tartalmaz ez a commit.

**d:\Reaping2\KvakmamaReaping2\Reaping2>git commit -m "Added waypoint"**

[master 828ede4] Added waypoint
 3 files changed, 18 insertions(+), 23 deletions(-)
 rewrite run/data/sprites/end.json (72%)
 create mode 100644 run/data/textures/rogue/objects/waypoint.png

Utolsó előtti lépés, pedig a push. Ekkor már a főrepóban is bent lesz a változtatásunk. Ilyenkor kérni fog user/password-ot.

**d:\Reaping2\KvakmamaReaping2\Reaping2>git push**

Logon failed, use ctrl+c to cancel basic credential prompt.
Username for 'https://github.com/': kvakmama
Password for 'https://kvakmama@github.com/':
Counting objects: 12, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (11/11), done.
Writing objects: 100% (12/12), 88.61 KiB | 0 bytes/s, done.
Total 12 (delta 9), reused 0 (delta 0)
remote: Resolving deltas: 100% (9/9), completed with 9 local objects.
To https://github.com/kvakmama/Reaping2.git
   55c90ae..828ede4  master -> master

Utolsó lépés:

**https://github.com/kvakmama/Reaping2** oldalon nyomunk egy "create new pull request" -et.
Ekkor kérelmet nyújtunk be, hogy a változtatásom bekerüljön a központi repóba. Review után pedig, aki review-zta bemergeli az egész változtatást.
 




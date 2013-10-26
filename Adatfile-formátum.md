Mé nem jó a tar.gz ? gz-ben seekelni szopás, mert lassú a cucc kegyetlenül (kb. elejétől elkezd deflateelni, amíg elég byteot ki nem olvasott. boá.).

Szóval ha egy fileba rakunk minden assetet, akkor durván megöljük a loading speedet, pedig a kétfileos progik rokonszenvesek.

Javasolt formátum, draft:

    Header:

    verzió

    checksum

    num files

    num fies darab entry

    Entry: filename

           start offset

           filesize

    (egész header akár gz-zve)

    gz-zett file1

    gz-zett file2


mit nyerünk ezzel? gz-vel nem kell seekelni, csak sima OsFile-ban

full directory tree megvan a package initkor

!!tudjuk támogatni a kétfileos játék koncepciót :)

mivel ez saját tömörítőt igényel, így a mentés is történhet ilyen formátumba


Na ma is tanultunk szép új dolgokat. Oké, dolgokat.

Fejlesztéshez célszerű létrehozni külön branchet, mindegy h milyen kis dologgal foglalkozol.

**git branch feature_branch_name**

**git checkout feature_branch_name**

itt fejlesztgethetsz, ahogy tetszik, tetszőleges gyakorisággal commitolgatva (azért ésszel xD)

ha hosszabb ideig fog tartani a fejlesztés, akkor időnként érdemes a master-rel syncelni:

**git checkout master**

**git pull --rebase**

**git checkout feature_branch_name**

**git rebase master**

aztán ha megvagy minden übertáp dologgal, amivel foglalkoztál:

**git checkout master**

**git pull --rebase**

**git checkout feature_branch_name**

**git rebase master**

**git checkout master**

**git merge feature_branch_name**

**git push**

feature branch törlése:

**git branch -d feature_branch_name**

```shell
# fork https://github.com/KiCad/kicad-source-mirror

git clone https://github.com/eefocus/kicad-source-mirror

git remote -v

git remote add upstream https://github.com/KiCad/kicad-source-mirror

git remote -v

git fetch upstream

git checkout master

git merge upstream/master

git push origin master
```
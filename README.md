
git init

git lfs track "*.zip"

git lfs track "*.3dm"

git lfs track "*.SLDASM"

git lfs track "*.step"

git add .gitattributes

git add --all

git commit -m "Mise en place de Git LFS pour fichiers lourds"

git branch -M main

git remote add origin https://github.com/Darkzveller/Solidworks_Base_Roulante_YEK.git

git push -u origin main

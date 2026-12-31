git init -b main
git add .
git status          # check for passwords, keys or huge files
git commit -m "Initial project files"
git remote add origin https://github.com/SatarSiAj/Project-Domefall.git
git pull --rebase origin main
git push -u origin main
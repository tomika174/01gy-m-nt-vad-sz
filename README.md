Gyémántvadász — egyszerű böngészős játék

Ez a repository tartalmazza a játék HTML fájlját (`game.html`). A játék: gyűjts 10 gyémántot, kerüld az ellenségeket, gyűjts gyümölcsöt extra életért vagy sebességért.

Gyors indítás (helyileg):
1. Nyisd meg a mappát: `c:\Users\HP\Desktop\jatek.html`
2. Indíts egy egyszerű HTTP szervert (ha van Python):

```powershell
python -m http.server 8000 --directory .
```

3. Nyisd meg a böngésződben: `http://localhost:8000/game.html`

GitHub-ra feltöltés (parancsok):
1. Hozz létre egy új repositoryt GitHubon (ne add hozzá README-t online, ha a helyi commitot szeretnéd feltolni), majd másold a távoli URL-t (pl. `https://github.com/<felhasznalo>/<repo>.git`).
2. A helyi mappában futtasd:

```powershell
git remote add origin https://github.com/<felhasznalo>/<repo>.git
git branch -M main
git push -u origin main
```

Ha van `gh` (GitHub CLI) telepítve, egyszerűen létrehozhatsz repo-t és fel is tolhatod:

```powershell
gh repo create <felhasznalo>/<repo> --public --source . --remote origin --push
```

Megjegyzés: ha szeretnéd, segítek a távoli repo létrehozásában is — szólj, ha szeretnéd, hogy megpróbáljam a `gh` parancsot itt (ha telepítve van).
# Chronologie des faits qui m’exaspèrent

Site statique d’une seule page (`index.html`), sans dépendance : HTML, CSS et JavaScript dans un seul fichier.

## Mettre le site en ligne avec GitHub Pages

1. Pousser ces fichiers sur la branche `main`.
2. Sur GitHub : **Settings → Pages**.
3. Dans **Build and deployment**, choisir **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Enregistrer.
4. Après une à deux minutes, le site est en ligne à l’adresse `https://jdumas989.github.io/politico/`.

## Modifier les faits

Les faits sont dans le tableau JavaScript `var F=[...]` de `index.html`. Chaque fait a ces champs :

- `d` : date ISO pour le tri
- `l` : date affichée
- `s` : mouvance (`g` gauche et extrême gauche, `r` droite, `e` extrême droite, `p` progressiste, `i` institutions, `n` auteurs non identifiés)
- `t` : texte du fait
- `k` : nature du danger
- `w` : mot du nuage (un seul par fait)
- `u` : sources, liste de `[nom, url]`

Le fichier `.nojekyll` indique à GitHub Pages de servir les fichiers tels quels.

# Vérification des acquis

- La largeur des cellules de la deuxième colonne est d'environ 237px. On peut le vérifier dans les outils de développement du navigateur.
- `display: grid` définit le conteneur comme une grille. La valeur de `gris-templte-columns` choisie est `200px repeat(3, 1fr);`, ce qui veut dire que la première colonne fait 200px de largeur, puis les 3 suivantes prennent à parts égales ce qui leur reste d'espace. `gap` définit la taille de la gouttière entre chaque élément de la grille.
- La 9ème cellule se range à la suite des autres selon la largeur du conteneur. Ici elle s'est mise à la ligne, donc se trouve sur la première colonne et fait donc 200px de large.
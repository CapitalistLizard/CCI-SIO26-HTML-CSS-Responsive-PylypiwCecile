# Exercice 4 — Tester une disposition

## Mise en place

* Ajout de 3 cartes dans `index.html` (Systèmes, Sécurité, Projets), soit 6 cartes au total.
* `exercice-4.css` est chargé après `style-responsive.css`, pour que la grille remplace l'ancienne disposition en `flex`.
* La grille est écrite en *mobile first* : 1 colonne par défaut, puis `@media (min-width: 600px)` pour 2 colonnes, et `@media (min-width: 900px)` pour 3 colonnes.
* `gap: 16px` est déclaré une seule fois sur `.activites`, donc il s'applique dans tous les cas.

## Tests

Méthode : mode responsive des outils de dev (Ctrl+Maj+M), largeur réglée à la main. Le nombre de colonnes est vérifié avec le badge `grid` de l'inspecteur, et le défilement horizontal en regardant s'il y a une barre de défilement en bas de la page.

| Largeur testée | Colonnes attendues | Colonnes observées | Défilement horizontal |
| --- | --- | --- | --- |
| 360px | 1 | 1 | Non |
| 600px | 2 | 2 | Non |
| 768px | 2 | 2 | Non |
| 1280px | 3 | 3 | Non |

Vérification des limites : à 599px on a bien 1 colonne, à 899px 2 colonnes et à 900px 3 colonnes. L'écart entre les cartes reste de 16px à toutes les largeurs, et la photo garde ses proportions.

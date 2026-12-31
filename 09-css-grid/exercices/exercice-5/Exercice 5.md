# Exercice 5

## Erreurs

- Le `display: grid;` contient une faute de frappe et est appelé `gird`.
- `grid-template-columns` : `columns` prend un S.
- `repeat(3, 1fr)` n'avait pas de virgule entre les deux valeurs.
- `gap: 20;` n'a aucune unité, j'ai mis en `px`.

## Comportements observés selon la largeur du viewport

| 1200px                          | 700px      | 400px                                                        |
| ------------------------------- | ---------- | ------------------------------------------------------------ |
| Photos disposées sur 3 colonnes | 2 colonnes | 1 colonnes, les photos dépassent du viewport à cause de leur largeur minimale de 220px. |


# Exercice 3 - Répartition Flexbox

## Question 2

Espace libre : 200px

Distance entre deux blocs : 

- `space-between:` : Environ 66,6px
- `space-around` : 40px

## Question 3

| Valeur                       | `flex-start`                     | `flex-end`                       | `center`                          | `space-between`                  | `space-around`                   | `space-evenly`                   |
| ---------------------------- | -------------------------------- | -------------------------------- | --------------------------------- | -------------------------------- | -------------------------------- | -------------------------------- |
| Schéma ASCII                 | `[ 1 ][ 2 ][ 3 ][ 4 ]..........` | `..........[ 1 ][ 2 ][ 3 ][ 4 ]` | ` .....[ 1 ][ 2 ][ 3 ][ 4 ].....` | `[ 1 ]...[ 2 ]....[ 3 ]...[ 4 ]` | `.[ 1 ]...[ 2 ]..[ 3 ]...[ 4 ].` | `..[ 1 ]..[ 2 ]..[ 3 ]..[ 4 ]..` |
| Espace avant le premier bloc | 0                                | 200px                            | 100px                             | 0                                | 25px                             | 40px                             |
| espace entre blocs           | 0                                | 0                                | 0                                 | 66,6px                           | 50px                             | 40px                             |

## Question 4

- **Barre de navigation (logo à gauche, liens à droite) : `space-between`.**
  Le logo et le groupe de liens sont poussés aux deux extrémités. Les liens doivent
  être regroupés dans un seul élément (`<nav>` ou `<ul>`), sinon ils seraient
  répartis sur toute la largeur.
- **Galerie de vignettes : `space-evenly`.**
  Les espaces entre les vignettes et aux deux extrémités sont tous identiques.
  `space-around` donne aussi des marges égales aux extrémités, mais elles sont
  deux fois plus petites que les espaces entre les vignettes.

## Question 5

Avec un `gap` de 30px, les blocs et les trois espacements occupent 490px
(4 × 100 + 3 × 30). Il reste 110px d'espace libre, à droite (600 − 490).
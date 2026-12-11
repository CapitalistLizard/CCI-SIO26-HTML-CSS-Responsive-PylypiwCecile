# Exercice 2 - positionnements

Appliquer un `display` différent à chaque groupe `p` parent ne changera pas grand-chose sur l'apparence des `span` à l'intérieur, car la propriété `display` n'est pas héritée. J'ai donc appliqué le `display` demandé sur tous les éléments `.e` enfants du groupe parent concerné.

|                                                   | `.g1`               | `.g2`               | `.g3`        |
| ------------------------------------------------- | ------------------- | ------------------- | ------------ |
| Retour à la ligne avant/après                     | Non                 | Non                 | Oui          |
| Effet de `width`/`height`                         | Aucun               | Fonctionnel         | Fonctionnel  |
| Effet des marges hautes et basses                 | Fonctionnel         | Fonctionnel         | Fonctionnel  |
| Effet du padding vertical sur les lignes voisines | Ne les repousse pas | Ne les repousse pas | Les repousse |

## Menu de navigation inline

Habituellement, les menus sont sous la forme d'une liste non-ordonnée `<ul>` avec des éléments de liste `<li>`. `<ul>` étant en `display: block` par défaut, il falalit appliquer un `display: inline` sur les éléments `<li>` pour qu'ils s'alignent horizontalement dans leur conteneur. Pour la hauteur cliquable de 40px, j'ai mis les liens `<a>` en `display: inline-block` pour bénéficier des propriétés du `inline` et du `block` en hybride, ce qui m'a permis de mettre une règle `height` sans que les éléments de liste ne se remettent à la verticale.
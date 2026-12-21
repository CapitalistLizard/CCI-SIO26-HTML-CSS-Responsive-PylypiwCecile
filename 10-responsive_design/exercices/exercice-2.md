# Exercice 2 — Corriger les dimensions

## Tableau avant/après

| Propriété | Ancienne valeur | Nouvelle valeur | Justification |
| --- | --- | --- | --- |
| `box-sizing` (tous les éléments) | `content-box` (par défaut) | `border-box` | Le padding est inclus dans la largeur : `.bandeau` et `.pied` en `width: 100%` ne dépassent plus du viewport. |
| `.bandeau` / `.pied` → `padding` | `20px 40px` | `20px 5%` | Les marges intérieures latérales s'adaptent à la largeur de l'écran au lieu de rester à 40px sur un petit écran. |
| `.menu` → `flex-wrap` | `nowrap` (par défaut) | `wrap` | Les liens du menu peuvent passer à la ligne quand il n'y a plus assez de place. |
| `.menu` → `gap` | `24px` | `12px 24px` | Ajoute un espace vertical entre les lignes de liens quand le menu passe à la ligne. |
| `.menu a` → `width` | `180px` | supprimée | Chaque lien prend seulement la largeur de son texte, au lieu de 4 × 180px qui ne tiennent pas sur un petit écran. |
| `.page` → `width` | `1100px` | `90%` | Le conteneur principal suit la largeur du viewport. |
| `.page` → `max-width` | aucune | `1100px` | Sur grand écran, la page ne dépasse pas son ancienne largeur et les lignes de texte restent lisibles. |
| `.photo` → `width` | `900px` | `100%` | L'image n'est jamais plus large que son conteneur. |
| `.photo` → `max-width` | aucune | `900px` | Sur grand écran, l'image garde au maximum sa taille d'origine. |
| `.photo` → `height` | `300px` | `auto` | La hauteur est calculée à partir de la largeur et des proportions de l'image : elle n'est plus déformée. |
| `.photo` → `display` | `inline` (par défaut) | `block` | Supprime le petit espace sous l'image dû à l'affichage en ligne. |
| `.activites` → `flex-wrap` | `nowrap` (par défaut) | `wrap` | Les cartes passent à la ligne quand il n'y a plus assez de place. |
| `.carte` → `width` | `340px` | `flex: 1 1 250px` | Chaque carte a une base de 250px, mais peut grandir pour remplir la ligne ou rétrécir sur un petit écran. |

## Tests réalisés

Méthode : outils de développement en mode responsive (Ctrl+Maj+M), largeur du viewport modifiée à la main. Pour chaque largeur, j'ai vérifié s'il y avait une barre de défilement horizontale, si l'image était déformée, et comment les cartes et le menu se plaçaient.

| Largeur | Défilement horizontal | Image | Cartes | Menu | Résultat |
| --- | --- | --- | --- | --- | --- |
| 320px | Non | Proportions respectées | 1 par ligne (3 lignes) | Sur 2 lignes | OK |
| 375px | Non | Proportions respectées | 1 par ligne (3 lignes) | Sur 1 ligne | OK |
| 768px | Non | Proportions respectées | 2 puis 1 (2 lignes) | Sur 1 ligne | OK |
| 1024px | Non | Proportions respectées | 3 sur 1 ligne | Sur 1 ligne | OK |
| 1280px | Non | Proportions respectées | 3 sur 1 ligne | Sur 1 ligne | OK |
| 1440px | Non | Proportions respectées, max 900px | 3 sur 1 ligne, page limitée à 1100px | Sur 1 ligne | OK |

Comparaison avec `style.css` : la page débordait à toutes les largeurs testées (de 780px en trop à 320px, et encore de 80px à 1440px à cause du padding de `.bandeau` et `.pied`).

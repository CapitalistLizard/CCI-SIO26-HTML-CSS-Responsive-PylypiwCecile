# Exercice 3 — Point de rupture

## Point de rupture choisi

**600px** : en dessous de 600px de large (600 compris), la mise en page « écran étroit » s'applique.

## Comment il a été trouvé

Je suis parti de `style-fluide.css` et j'ai réduit la largeur du viewport petit à petit, de 1440px à 320px, dans le mode responsive des outils de dev (Ctrl+Maj+M). J'ai noté à quelles largeurs la mise en page changeait :

| Largeur | Ce qu'on observe |
| --- | --- |
| 1440px → 878px | 3 cartes côte à côte, menu sur une ligne : la mise en page convient. |
| 876px | La 3e carte passe seule à la ligne et s'étire sur toute la largeur (disposition 2 + 1). C'est moins équilibré, mais les deux cartes du haut restent lisibles. |
| ~600px | Les deux cartes du haut sont proches de leur largeur minimale (250px) : le texte est serré et les titres longs comme « Programmation » prennent toute la carte. Le menu horizontal se rapproche du bord, et les marges internes du bandeau et du pied de page prennent de plus en plus de place par rapport au contenu. **C'est ici que la mise en page ne convient plus.** |
| 576px | Les cartes passent d'elles-mêmes une par ligne. |
| 322px | Le menu passe sur 2 lignes et les liens se mélangent : il n'est plus lisible. |

J'ai choisi 600px parce que c'est la largeur où plusieurs éléments commencent à être gênés en même temps : les cartes trop serrées et le menu qui va bientôt casser. Je me suis basé sur le contenu de la page, pas sur un appareil précis. 600px correspond quand même à peu près à la limite entre smartphone et tablette.

Après ajout de la media query, j'ai vérifié à 601px (cartes 2 + 1, menu horizontal) puis à 600px (menu vertical, cartes empilées en pleine largeur, marges réduites). Il n'y a pas de défilement horizontal entre 320px et 1440px.

## Syntaxe de la media query

```css
@media (max-width: 600px) {
    .bandeau,
    .pied {
        padding: 12px 16px;
    }

    .menu {
        flex-direction: column;
        gap: 8px;
    }

    .carte {
        flex-basis: 100%;
    }
}
```

* `@media` : indique que les règles qui suivent ne s'appliquent que sous une condition.
* `(max-width: 600px)` : la condition est vraie quand la largeur du viewport est **inférieure ou égale** à 600px. Avec `min-width`, ce serait l'inverse (600px et plus).
* `{ ... }` : contient des règles CSS normales, qui **remplacent** celles de la feuille de style seulement quand la condition est vraie. La media query est placée à la fin du fichier pour que ses règles passent après les règles générales.
* `padding: 12px 16px` : réduit les marges internes du bandeau et du pied de page.
* `flex-direction: column` : le menu passe de l'horizontal au vertical, les liens sont les uns sous les autres.
* `flex-basis: 100%` : chaque carte prend toute la largeur de la ligne, donc elles s'empilent.

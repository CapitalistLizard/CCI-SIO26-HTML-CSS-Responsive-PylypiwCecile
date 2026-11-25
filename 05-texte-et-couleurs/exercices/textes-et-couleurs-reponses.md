# Les propriétés CSS de texte de couleur et de présentation

Aujourd'hui nous allons voir les propriétés CSS permettant de modifier le style du texte d'une page HTML, ainsi que les couleurs.

## Recherche autonome

- Une couleur en CSS peut être définie par `color:` si on a besoin de changer la couleur du texte, `background-color:` pour la couleur d'une boîte. Si besoin, on peut aussi changer la couleur d'une bordure avec `border:`.

    **Exemples :**

    `color: aquamarine;` - Change la couleur d'un texte en un bleu turquoise (ne faites pas ça en vrai pour des raisons de lisibilité.).

    `background-color: #50a0c8;` - Mets une couleur de fond d'un élément en bleu. Ici, un code hexadécimal pour la couleur voulue a été utilisé.

    `border: 2px solid #ff33cc` - La couleur d'une bordure ne se définit pas seule, il faut d'abord également décrire sa largeur (ici 2px), et son style (la propriété "solid" en fait une ligne continue), et ensuite on peut indiquer sa couleur, ici un rose bonbon en code hexadécimal.

- Les attributs `px`, `em` et `rem` permettent de définir la taille d'éléments HTML.

    | Attribut | Description                                                  |
    | -------- | ------------------------------------------------------------ |
    | `px`     | Il s'agit d'une unité de taille absolue. Si j'applique la règle `height: 200px;` à un élément, il fera toujours 200px de hauteur, peu importe si je le regarde sur un écran 4K ou un téléphone Blackberry. Il est en revanche déconseillé de s'en servir pour régler la taille du texte pour des raisons d'accessibilité. |
    | `em`     | Cet attribut se base sur la taille de police de caractères de l'élément parent de l'objet. Il se règle donc comparativement. Avec `1em`, l'élément prendra la même taille de police, `2em` lui donnera le double de sa taille etc. Il faut donc préférablement l'utiliser avec la propriété `font-size`, mais on peut aussi l'appliquer à des `margin` ou `padding` pour avoir des blocs s'adaptant proportionnellement à la taille des caractères. |
    | `rem`    | Cet attribut se base sur la taille de police de l'élément root de la page, donc la balise `<html>`. On l'utilise de la même façon que `em`. Il est conseillé de s'en servir pour pouvoir augmenter la taille globale du texte en cas de besoin, par exemple pour une option affichant le site en gros caractères. |

- **Choisir une police de caractères** se fait sur plusieurs critères, de design certes, mais aussi de lisibilité. Il faut aussi faire attention à l'encodage des caractères de la police choisie, toutes ne comportent pas des accents. La plupart des UI designers préconisent de privilégier une police simple, sans empattements comme Roboto pour les paragraphes, et s'autoriser une police un peu plus fantaisiste pour les titres. En général, il vaut mieux éviter les polices calligraphiées ou difficiles à lire en général sur les longues phrases.

- L'attribut `font-weight` détermine la graisse des caractères d'un texte. Selon les possibilités de la police choisie, on peut simplement la mettre en `bold`, en `bolder` ou bien choisir une valeur entre 100 et 900 pour un paramétrage plus fin. 

    `font-style` permet de définir un texte en italique. On peut choisir entre les attributs `italic` ou `oblique` qui sont très similaires, `oblique` étant un peu plus prononcé.

- Il est important de veiller à un contraste correct entre les différents éléments du site, car pour exemple, un contraste trop peu prononcé entre du texte et le fond nuirait à la lisibilité. Les personnes déficientes visuelle ou avec un daltonisme verront leur expérience de navigation grandement altérée.
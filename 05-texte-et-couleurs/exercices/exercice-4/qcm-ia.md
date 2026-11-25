# Vérifier la compréhension

Le modèle IA utilisé pour cet exercice est Claude Sonnet 5.5 en niveau moyen. 

## Question 1

Tu as ce bout de code :

```css
p {
  color: #333333;
  background-color: #f5f5f5;
}
```

Que fait chacune de ces deux propriétés sur les paragraphes ? Explique avec tes mots.

### Ma réponse avant correction

L'attribut color change la couleur des caractères du texte, et background-color change la couleur du fond, comme un effet surlignage sur Word.

### Corrigé de l'IA

Bien vu, c'est exact : `color` agit sur le texte, `background-color` sur le fond de l'élément. Petite nuance sur ton analogie : contrairement à un surlignage Word qui ne couvre que les lettres, le fond d'un `<p>` s'étend sur toute la boîte de l'élément (en pratique, toute la largeur disponible), pas juste autour du texte. Et au passage, on dit « propriété » en CSS plutôt qu'« attribut » (les attributs, c'est pour le HTML, comme `class` ou `href`).

### Justesse de la réponse initiale

Partiellement juste

### À retenir

Je dois penser à dire "propriété" et non "attribut" pour du CSS, j'ai dû faire l'erreur dans l'es exercices précédents aussi.

## Question 2

Tu veux que le texte d'un titre soit écrit en Arial, et que si Arial n'est pas disponible sur l'ordinateur du visiteur, le navigateur utilise n'importe quelle police sans empattement (sans serif).

Écris la ligne de CSS qui fait ça, et dis-moi pourquoi on met plusieurs valeurs séparées par des virgules.

### Ma réponse avant correction

Il me semble que c'est "font-family: "Arial", Sans-Serif;". Avec les valeurs présentées ainsi avec les virgules, le navigateur les lit les unes après les autres et applique celle pouvant s'afficher par défaut ?

### Corrigé de l'IA

Oui, c'est ça. Ta ligne fonctionne, et ton explication est juste : le navigateur parcourt la liste dans l'ordre et utilise la première police disponible. Cette liste s'appelle une « pile de polices » (*font stack*).

Deux petites précisions :

- La dernière valeur est en général une **famille générique** (`sans-serif`, `serif`, `monospace`...), qui sert de filet de sécurité : le navigateur trouvera toujours une police qui correspond à ce style. Elle s'écrit en minuscules et sans guillemets, comme `sans-serif`. CSS ne fait pas la différence entre majuscules et minuscules ici, mais c'est la convention.
- Les guillemets autour d'`Arial` ne sont pas nécessaires : on ne les met que si le nom contient des espaces, comme `"Times New Roman"`.

Version conventionnelle : `font-family: Arial, sans-serif;`

### Justesse de la réponse initiale

Juste

### À retenir

`sans-serif` n'a pas besoin de majuscules, et les guillemets ne sont nécessaires que si le nom de la police contient des espaces.

## Question 3

Tu as ce CSS :

```css
html { font-size: 16px; }
h1 { font-size: 2rem; }
p { font-size: 1.5em; }
```

Quelle est la taille en pixels du `h1` et du `p` ? Et explique-moi la différence entre `rem` et `em`.

### Ma réponse avant correction

rem se base sur la taille donnée par la balise root (ici html), et em se base sur la taille donnée par la balise parente. Si h1 et p sont au même niveau, je pense que h1 fait 32px et p fait 24px.

### Corrigé de l'IA

Exact sur les trois points : `rem` se base sur la racine (`html`), `em` sur la taille de police de l'élément parent, et tes calculs sont bons : `h1` = 2 × 16 = **32px**, `p` = 1,5 × 16 = **24px**.

Petite précision sur `em` : si on l'utilise sur `font-size`, il se réfère bien au parent, mais sur les autres propriétés (`padding`, `margin`, `width`...), il se base sur la taille de police **de l'élément lui-même**. C'est une source de confusion classique.

Ta condition « au même niveau » était la bonne : ici `h1` et `p` héritent tous les deux de `html` (via `body`), donc le calcul est direct. Ça devient plus piégeux avec des `em` imbriqués, qui se multiplient d'un niveau à l'autre.

### Justesse de la réponse initiale

Juste

### À retenir

`em` se réfère bien à l'élément parent quand on l'utilise sur `font-size`, mais sur les autre propriétés comme `margin`, `padding`, `width`, il se base sur l'élément dans lequel on est.

## Question 4

Tu veux que le texte d'un paragraphe soit en gras, et que le texte d'une citation `<blockquote>` soit en italique.

Écris les deux règles CSS correspondantes. Bonus : cite-moi une autre valeur possible pour `font-weight` que `bold`.

### Ma réponse avant correction

p{font-weight: bold;} pour le paragraphe, et blockquote{font-style: italic;} pour le texte de citation.
à la place de bold, je peux utiliser une valeur allant de 100 à 900. Pour mettre en gras dans ce cas là j'aurais mis 800, je pense.

### Corrigé de l'IA

Tes deux règles sont correctes, et ta valeur numérique aussi : `font-weight` accepte bien des valeurs de 100 à 900 (par pas de 100 en pratique, même si les navigateurs modernes acceptent aussi des valeurs intermédiaires pour les polices variables).

Petite précision sur le 800 : `bold` correspond exactement à **700**, et `normal` à **400**. Ta valeur de 800 donnerait du gras aussi, mais plus appuyé (« extra-bold ») si la police le propose. Et c'est là le point important : le rendu dépend de la police. Si elle n'existe qu'en deux graisses (normale et grasse), 700 et 800 s'afficheront pareil, le navigateur prenant la graisse disponible la plus proche. Il existe aussi `lighter` et `bolder`, qui sont relatives à la graisse du parent.

### Justesse de la réponse initiale

Juste

### À retenir

La valeur de font-weight pour obtenir du gras est de 700. Avec 800 j'aurais pu avoir du extra-bold selon si la police le propose. le rendu de `lighter` et `bolder` dépendent eux de l'élément parent.

## Question 5

Tu as ce CSS :

```css
.titre {
  text-align: center;
}
```

Que fait cette propriété exactement ? Cite-moi au moins deux autres valeurs possibles, et dis-moi sur quel type d'élément elle s'applique (le `.titre` lui-même, ou son contenu ?).

### Ma réponse avant correction

Cette propriété aligne le texte au centre de son élément parent par rapport à sa largeur. Deux autres valeurs possibles sont left et justify. Elle s'applique sur le contenu texte car c'est une propriété faite pour ça, l'appliquer sur une div vide ne fera rien.

### Corrigé de l'IA

Tu as bien compris l'essentiel : `text-align` aligne le **contenu en ligne** (texte, images, `inline-block`...) à l'intérieur de la boîte de `.titre`, et sur une `div` vide, effectivement, ça ne change rien. `left` et `justify` sont deux valeurs valides (les autres : `right`, `start`, `end`, `center`).

Deux précisions :

- Il faut distinguer deux niveaux : la propriété se **déclare sur le conteneur** (`.titre`), et c'est le **contenu de ce conteneur** qui est aligné. Dans ta formulation, « par rapport à l'élément parent » est un peu ambigu : le texte est centré dans la largeur de `.titre` lui-même, pas dans celle de son parent. Autre point utile : `text-align` est **héritée**, donc les éléments enfants de `.titre` la reçoivent aussi.
- `text-align: center` ne centre **pas** un bloc lui-même (une `div` avec une largeur fixe, par exemple). Pour ça, on utilise plutôt `margin: 0 auto;` ou Flexbox.

### Justesse de la réponse initiale

Partiellement juste

### À retenir

La propriété `text-align` s'applique sur le texte de l'élément sélectionné et le texte de ses éléments enfants aussi.

## Question 6

Voici deux règles :

```css
.a { color: #777777; background-color: #ffffff; }
.b { color: #000000; background-color: #ffffff; }
```

Laquelle est la plus lisible, et pourquoi ? Dis-moi aussi ce qu'est le **contraste** en accessibilité web, et si tu connais le ratio minimum recommandé par les WCAG pour du texte normal.

### Ma réponse avant correction

Je dirais que c'est la .b qui est la plus visible, car le contraste est plus élevé. le texte de .a est dans un gris plus clair. Le contraste en accessibilité web est la différence de teinte entre du texte et sa couleur de fond, et le ratio minimum, il y en a sûrement un mais je l'ai oublié...

### Corrigé de l'IA

Bonne réponse sur `.b` : le noir sur blanc donne le contraste maximal (ratio de **21:1**), alors que le gris `#777777` sur blanc est juste à la limite (environ **4,48:1**).

Précisions sur ta définition : le contraste n'est pas une différence de *teinte* (la couleur elle-même, rouge, bleu...) mais de **luminosité** relative entre le texte et son fond. Un rouge et un vert peuvent avoir des teintes très différentes et pourtant un contraste catastrophique s'ils ont la même luminosité (c'est un vrai problème pour les personnes daltoniennes). Le contraste s'exprime sous forme de ratio, de 1:1 (aucun contraste) à 21:1 (noir sur blanc).

Pour le ratio minimum, c'est normal de l'avoir oublié, on y revient dans le bilan. Les WCAG (niveau AA) demandent :

- **4,5:1** pour le texte normal
- **3:1** pour le texte large (à partir d'environ 24px, ou 18,5px en gras)

Au passage, ton `.a` à `#777777` est un cas d'école : il tombe pile sous la barre des 4,5:1, donc il échoue de très peu au niveau AA.

### Justesse de la réponse initiale

Partiellement juste

### À retenir

La luminosité et la teinte sont deux choses différentes, c'est la luminosité qui est prise en compte dans le contraste. Le ratio minimum demandé par les WCAG niveau AA est 4,5:1 pour le texte normal, et 3:1 pour le texte large.

## Question 7

Tu écris ce CSS :

```css
body {
  background-color: #1a1a1a;
}
```

Tu ouvres ta page et le texte est illisible, alors que tu n'as jamais écrit de `color`. Explique pourquoi c'est un problème, quelle valeur par défaut le navigateur applique au texte, et ce que tu écrirais pour corriger.

### Ma réponse avant correction

Ici la couleur de fond du body est en gris très sombre, et par défaut le navigateur applique une couleur noire `#000000` aux textes. Si je tiens à avoir un fond noir, je mettrais tout le texte en blanc avec html{color: white;} ou dans un gris très clair pour éviter un contraste trop inconfortable comme `#e6e6e6`.

### Corrigé de l'IA

Tout est juste : le texte noir (`#000000`) sur un fond `#1a1a1a` donne un contraste d'environ 1,1:1, donc quasiment illisible. Ton idée du gris très clair est même une vraie bonne pratique : le blanc pur sur fond très sombre peut fatiguer les yeux (effet de halo), et `#e6e6e6` sur `#1a1a1a` reste très largement au-dessus des 4,5:1 requis.

Deux précisions :

- Tu as écrit `html{color: white;}` : ça fonctionne, car `color` est **héritée** et se propage à tout le contenu. Mais on la met plus souvent sur `body`, à côté du `background-color`, pour que les deux réglages de base soient au même endroit.
- Dans la même logique, les **liens** (`<a>`) ont leur propre couleur par défaut (bleu foncé), qui serait elle aussi peu lisible sur fond sombre : héritage ne veut pas dire que tout suit. Il faudrait donc aussi définir `a { color: ... }`.

### Justesse de la réponse initiale

Juste

### À retenir

Mettre la couleur du texte sur `body` est une meilleure pratique que sur `html`. Il faut aussi faire attention à la couleur bleue par défaut des liens `<a>`, aussi peu lisible sur fond noir.

## Question 8

Tu as ce HTML et ce CSS :

```html
<div class="carte">
  <p>Bonjour</p>
</div>
```

```css
.carte { font-size: 2em; }
.carte p { font-size: 2em; }
```

Si le `font-size` du `html` est de 16px, quelle est la taille réelle du texte « Bonjour » ? Explique ton raisonnement étape par étape.

### Ma réponse avant correction

Alors, si le html est à 16px, et qu'un font-size: 2em est appliqué sur la div .carte qui est parente de l'élément p ayant lui aussi un font-size: 2em, alors la taille de police de P est à 64px.

### Corrigé de l'IA

Exact : **64px**. Le raisonnement détaillé, c'est : `.carte` fait 2 × 16 = 32px (l'`em` se base sur son parent, ici `body`, qui hérite de `html`), puis le `p` fait 2 × 32 = **64px**, car son parent est maintenant `.carte` et non plus `html`. C'est l'effet de multiplication des `em` imbriqués dont on parlait à la question 3.

Une petite précision de méthode : tu as donné le résultat, mais je t'avais demandé le raisonnement étape par étape. Ici ta phrase le laisse entendre (parent à 2em, enfant à 2em), mais détaille les étapes la prochaine fois : en CSS, c'est le calcul intermédiaire (32px) qui permet de repérer l'erreur quand le résultat ne correspond pas à ce qu'on attendait.

Si on avait écrit `2rem` sur le `p` à la place, il aurait fait 2 × 16 = 32px, quel que soit son parent. C'est tout l'intérêt de `rem` : un résultat prévisible, sans effet d'empilement.

### Justesse de la réponse initiale

Partiellement juste

### À retenir

Je dois penser à mieux détailler mon raisonnement.

## Question 9

Un collègue te montre cette règle et te dit qu'elle est « accessible » :

```css
.alerte {
  color: #ffcc00;
  background-color: #ffffff;
  font-size: 12px;
}
```

Est-il dans le vrai ? Justifie avec ce que tu sais du contraste, et propose deux modifications possibles pour améliorer la situation.

### Ma réponse avant correction

La couleur `#ffcc00` est un jaune canari, et le fond est en blanc pur. Le ratio de contraste est de 1.5:1, ce qui est insuffisant pour que son site soit accessible. Mon collègue peut soit mettre la couleur de fond en noir, ce qui rendrait le contraste beaucoup plus acceptable en gardant un certain style, soit changer la couleur de son texte pour le mettre en noir ou gris très foncé sur son fond blanc.

### Corrigé de l'IA

Oui, ton raisonnement tient. Ton collègue se trompe : `#ffcc00` sur blanc donne bien environ **1,5:1**, très loin des 4,5:1 exigés. Tes deux pistes sont valables : un fond noir ou sombre donnerait environ 14:1, et un texte gris très foncé ou noir sur le fond blanc fonctionnerait aussi.

Une précision : tu n'as pas relevé le `font-size: 12px`. C'est un texte petit, donc c'est bien le seuil de 4,5:1 qui s'applique, sans l'exception « texte large » à 3:1. Même avec ce seuil assoupli, le jaune échouerait, mais c'est un détail à avoir en tête. Pour vérifier un ratio en pratique, on utilise un outil comme le *WebAIM Contrast Checker* plutôt qu'un calcul à la main.

### Justesse de la réponse initiale

Juste

### À retenir

Je dois également faire attention à la taille de police qui change le ratio de contraste minimum.

## Question 10

Dernière question, et elle revient sur le point que tu avais oublié à la question 6 :

1. Quels sont les deux seuils de contraste WCAG niveau AA (texte normal et texte large) ?
2. À partir de quelle taille un texte est-il considéré comme « large » ?
3. Écris une règle `body` complète qui définit : une police Verdana avec un repli sans empattement, une taille de base de `1rem`, une couleur de texte et une couleur de fond avec un bon contraste.

Après ta réponse, je te fais le bilan de tes points faibles.

### Ma réponse avant correction

1. Pour le texte normal la valeur de contraste minimale est de 4,5:1, et pour un texte large elle est de 3:1.
2. Je ne suis pas sûre, à parti de 15px je dirais ?
3. body {font-family: Verdana, sans-serif; font-size: 1rem; color: `#e5ffff`; background-color: `#222b2b`;}

### Corrigé de l'IA

1. **Correct.** 4,5:1 pour le texte normal, 3:1 pour le texte large.
2. **Pas tout à fait.** Un texte est « large » à partir de **24px** (18pt) en graisse normale, ou **environ 18,66px** (14pt) en gras. À 15px, on reste sur le seuil de 4,5:1.
3. **Correct.** Ta règle est valide et bien construite : pile de polices avec repli générique, `1rem` pour respecter la taille de base du navigateur. Ton `#e5ffff` sur `#222b2b` donne un contraste d'environ **13,9:1**, très au-dessus des 4,5:1 requis, et le gris très clair évite l'effet de halo du blanc pur.

### Justesse de la réponse initiale

Partiellement juste

### À retenir

Un texte est considéré comme "large" à partir de 24px, et la règle de ratio minimum à 3:1 s'applique alors.

## Bilan de l'IA

Tu as bien réussi ce quiz : tes réponses étaient justes sur le fond presque à chaque fois. Les points à consolider sont surtout des précisions.

**1. Le contraste (ton point le plus faible)**

- Tu as oublié les seuils WCAG et la taille d'un « texte large ».
- Tu définissais le contraste comme une différence de teinte, alors que c'est une différence de **luminosité**. Retiens l'exemple du rouge et du vert de même luminosité.
- À réviser : 4,5:1 (texte normal), 3:1 (texte large : 24px, ou 18,66px en gras), et l'usage d'un outil comme le WebAIM Contrast Checker.

**2. Les valeurs précises des propriétés**

- `bold` = 700 et `normal` = 400. Tu avais mis 800 pour le gras.
- Les valeurs de `text-align` : il y en a plus que `left`, `center` et `justify` (`right`, `start`, `end`).

**3. Les nuances de comportement**

- `em` se base sur le parent pour `font-size`, mais sur l'élément lui-même pour `padding`, `margin`, etc.
- `text-align` se déclare sur le conteneur et s'applique à son contenu, et il ne centre pas un bloc (il faut `margin: 0 auto` ou Flexbox).
- Les liens ont leur propre couleur par défaut : l'héritage ne règle pas tout.

**4. Vocabulaire et méthode**

- On parle de « propriété » en CSS, et d'« attribut » en HTML.
- Détaille tes étapes de calcul (comme le 32px intermédiaire à la question 8) : c'est ce qui permet de retrouver une erreur.

**Tes points forts :** la logique de la pile de polices, les calculs `rem`/`em` (même imbriqués), l'héritage, et surtout ton réflexe d'accessibilité : tu as repéré le contraste insuffisant du jaune sur blanc et proposé de bonnes corrections.






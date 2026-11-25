# Diagnostic

## La balise <body>

### Problèmes rencontrés

La propriété `color` appliquée sur cette balise concerne la couleur de tout le texte de la page. l'ennui est que le `background-color` de cette même page est dans un gris très proche, ce qui rend la lecture difficile, même si les titres et paragraphes qu'on verra après ont un `background-color` blanc. Je vais tout de même garder le `background-color` sombre du `<body>` et faire en sorte que tout le texte soit lisible dessus.

La police de caractères Papyrus est appelée à l'aide de la propriété `font-family`. L'utilisation de cette police est interdite depuis 2001 pour des raisons de lisibilité, mais de toute façon le site ne parviens pas à l'afficher car mon navigateur ne semble pas l'intégrer par défaut. 

Le `font-size` par défaut est à 10px absolus, ce qui est très petit. 

### Corrigés

J'ai changé `color` pour un gris très clair afin d'avoir une lecture plus confortable en mode sombre. J'ai également mis une police sans empattements par défaut pour `font-family`, les polices sans empattements étant plus faciles à lire. J'ai également mis la `font-size` par défaut à 13px.

## Les titres H1 et H2

### Problèmes rencontrés

Le titre `h1` est de couleur jaune, ce qui ne convient à aucune configuration pour aider sa lisibilité, surtout quand son `background-color` est blanc pur. Sa `font-size` est très petite aussi et est en pixels, ce qui est une taille absolue et doit être réglée indépendamment de tout le reste. Pour finir, il est aligné à droite, ce qui le fait sortir du sens de lecture habituel.

Le titre `h2` a une couleur grise trop proche de la couleur de fond du site, et sa font-size est en pixels et aussi beaucoup trop petite.

### Corrigés

J'ai enlevés les attributs `background-color` et `color` des titres `h1` et `h2` pour qu'ils reprennent ceux par défaut de la balise `<body>`. Ainsi on réduit aussi le nombre de requêtes. J'ai également changé leurs unités de taille pour `rem` au lieu de `px`. Le titre `h1` est maintenant aligné au centre.

## Les balises <p>

### Problème rencontrés

Les paragraphes sont aussi dans une couleur trop proche du fond du site, en plus d'être sur un fond blanc pur qui casse les yeux. Leur `font-size` est à 9px, ce qui est minuscule et ignore complètement la valeur par défaut donnée sur le `body`. Le `font-weight` est à 100, ce qui est très fin, surtout pour une police de couleur claire. 

Concernant le texte du `footer`, sa couleur est elle aussi trop proche de celle du fond du site web, et aucune taille ni alignement de texte ne sont déclarés, ce qui ne permet pas vraiment de l'isoler du restant du site.

### Corrigés

J'ai retiré les attributs qui créaient une redondance avec ce qui était déjà déclaré dans le `body` en plus de ruiner la lisibilité des paragraphes et j'ai simplement laissé la justification du texte avec `text-align`.

pour le texte du `footer`, je lui ai mis une couleur légèrement plus claire mais tout de même plus sombre que les autres paragraphes de la page et j'ai rajouté un `font-size: 0.9rem` pour qu'il soit plus petit que le restant du site, et je l'ai également aligné au centre. 

## Autres éléments

### Problèmes rencontrés

Le paragraphe avec la classe `.alerte` est supposé mettre en avant un message important. Seulement, ses couleurs, orange sur fond rouge le rendent difficile à lire.

Le lien `<a>` est lui perdu dans le fond du site à cause de sa couleur.

### Corrigés

Pour que le paragraphe `.alerte` reste plus visible que les autres sur le fond sombre tout en étant bien visible, je me suis contentée de le faire un peu plus grand avec `font-size` et lui rajouter de la graisse avec `font-weight`.

Pour le lien `<a>`, je l'ai légèrement éclairci et laissé le soulignage pour qu'on continue de comprendre qu'il s'agit d'un lien.






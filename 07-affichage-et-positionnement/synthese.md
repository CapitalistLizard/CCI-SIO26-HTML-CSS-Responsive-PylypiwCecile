# Affichage et positionnement

## Recherche autonome

- Quelle différence existe-t-il entre `block` et `inline` ?
    - Les éléments `block` commencent toujours sur une nouvelle ligne et prennent par défaut toute la largeur de leur élément parent (ou "conteneur").  Les éléments `inline` ne commencent pas sur une nouvelle ligne et prennent la largeur de leur contenu.
- Pourquoi un élément en ligne ne se comporte-t-il pas comme un élément de type bloc ?
    - Les éléments `inline` servent à être placés à la suite d'autres éléments sans briser le "flux" d'une page HTML, contrairement au `bloc` qui prend toute la largeur de son conteneur et décale tout. Ce sont deux comportements en opposition permettant de structurer une page plus efficacement en connaissant comment ils fonctionnent.
- Quelle différence existe-t-il entre `relative` et `absolute` ?
    - `position: relative;` rend un élément "déplaçable" dans le flux du document. On peut ajuster sa position avec les propriétés `left`, `right`, `top` et `bottom`. `position: absolute;` permet de placer un élément relativement  à son premier ancêtre n'ayant pas de `position: static`. 
- Par rapport à quel élément un élément en position absolue est-il positionné ?
    - Par rapport à à son premier ancêtre n'ayant pas de `position: static`. 
- Pourquoi le positionnement absolu ne doit-il pas être utilisé pour toute la mise en page ?
    - Parce qu'ils sortent du flux et se placent par rapport au document entier, en plus de se superposer sur les autres blocs. Ils ne s'adaptent pas à la largeur du viewport et peuvent se chevaucher de manière inattendue.

## Formalisation

### Comparaison `inline` et `block`

| Critère             | `block`                                       | `inline`                          |
| ------------------- | --------------------------------------------- | --------------------------------- |
| Retour à la ligne   | Oui, avant et après                           | Non, reste dans la ligne de texte |
| Largeur par défaut  | Toute la largeur disponible dans le conteneur | S'adapte à la taille du contenu   |
| `width`/`height`    | Respectés                                     | Ignorés                           |
| Exemples de balises | `div`, `p`, `h1`, `ul`, `section`             | `span`, `a`, `strong`, `em`       |

```
┌──────────────── <body> (block) ────────────────┐
│ ┌───────────── <h1> (block) ───────────────┐   │
│ └──────────────────────────────────────────┘   │
│ ┌───────────── <p> (block) ────────────────┐   │
│ │ du texte [span] du texte [a] du texte    │   │
│ │ (inline : ça se suit sur la même ligne)  │   │
│ └──────────────────────────────────────────┘   │
│ ┌───────────── <div> (block) ──────────────┐   │
│ └──────────────────────────────────────────┘   │
│                                                │
│   ↓ les blocs s'empilent de haut en bas        │
└────────────────────────────────────────────────┘
```

### Comparaison des positions

| Valeur                | Reste dans le flux ?               | Positionné par rapport à                                     | Attributs `top`, `left` etc. |
| --------------------- | ---------------------------------- | ------------------------------------------------------------ | ---------------------------- |
| `static` (par défaut) | Oui                                | Aucun                                                        | Sans effet                   |
| `relative`            | Oui, il reste à sa place d'origine | Sa position d'origine                                        | Décale l'élément             |
| `absolute`            | Non                                | L'ancêtre positionné le plus proche (`position` autre que `static`) | Place l'élément              |
| `fixed`               | Non                                | Le viewport (il reste fixé au défilement)                    | Place l'élément              |


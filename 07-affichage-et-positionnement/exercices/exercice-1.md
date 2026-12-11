# Exercices positionnement

## Rendu prévu

```
┌──────────────── <body> (block) ──────────────────────┐
│ ┌───────────── <h1> (block) ───────────────────────┐ |
│ |Flux normal                                      | |
│ └──────────────────────────────────────────────────┘ |
│ ┌───────────── <p> (block) ────────────────────────┐ |
│ │Avant le texte, un span[span], puis un lien[a], et| |
| |du gras[strong].                                  | |
│ └────────────────────────────────────────────── ───┘ |
│ ┌───────────── <div> (block) ──────────────────────┐ |
│ |Un div                                            | |
│ └──────────────────────────────────────────────────┘ |
| ┌───────────── <div> (block) ──────────────────────┐ |
│ |Un autre div                                      | | 
│ └──────────────────────────────────────────────────┘ |
└──────────────────────────────────────────────────────┘
```

## Comparaison des règles

### .a

Les règles `width`et `height` n'ont aucun effet sur `.a` car c'est un élément `inline`. Sa taille ne dépend que de son contenu. Les `margin` et `background` fonctionnent cependant.

### .b

Le `padding` et le `background` ne sont pas des règles influençant la taille ou le positionnement de l'élément, les deux ont donc bien un effet.

### Ajout du `display: block` à `a`

Maintenant en `display: block`, le `<span>` prend toute une ligne du contenu de la page web, et prend désormais en compte les valeurs de `width` et de `height`. Le `<span>` est devenu un élément du flux qui ne s'aligne plus derrière les autres.

| Élément  | `block` | `inline` |
| -------- | ------- | -------- |
| `h1`     | x       |          |
| `p`      | x       |          |
| `span`   |         | x        |
| `a`      |         | x        |
| `strong` |         | x        |
| `div`    | x       |          |


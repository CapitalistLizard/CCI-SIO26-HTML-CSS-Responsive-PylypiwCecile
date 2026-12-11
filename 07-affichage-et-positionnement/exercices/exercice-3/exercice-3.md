# Exercice 3 - positionnements

```css
.carte{
    position: relative;
    width: 300px;
    border: 3px dashed darkorchid;
    background-color: azure;
}

.badge{
    position: absolute;
    right: 10px;
    top: 10px;
}

.decale{
    position: relative;
    left: 20px;
    top: 10px;
}

.bandeau{
    position: fixed;
    bottom: 0;
}
```

`.carte` a une position `relative` pour rester dans le flux tout en permettant à ses éléments enfants de se positionner par rapport à lui. Comme pour le `.badge` qui lui a une position `absolute` lui permettant de se placer par rapport à son conteneur sans décaler les autres éléments.

Le `.bandeau` a une position `fixed` et un bottom à `0`, ce qui le fixe en bas de la page et le rendra visible même si on la fait défiler.

Le `.decale` a une position `relative` pour pouvoir le déplacer par rapport à sa position initiale sans que les autres éléments du flux ne bougent. 


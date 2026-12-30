# Exercice 4 - choix entre Grid et Flexbox

**S1 -** Flexbox, avec `justify-content: space-between;` et `align-items: center;`

**S2 -** Grid, pour gérer à la fois les lignes et les colonnes de la galerie.

**S3 -** Flexbox, car on n'a besoin que d'une seule dimension pour aligner deux éléments sur une ligne.

**S4 -** Grid, car c'est plus adapté pour une mise en page complète :

```css
.tableau{
	display: grid;
    grid-template-columns: 250px 1fr;
}
```

**S5 -** Flexbox avec un `flex-wrap: wrap;` et un conteneur avec une hauteur non fixe peut être utilisé dans cette situation.

**S6 -** Grid servira à gérer l'organisation des colonnes du formulaire.

```css
.form{
	display: grid;
	grid-template-columns: repeat(2, minmax(170px, 1fr));
}
```


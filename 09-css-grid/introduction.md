# CSS Grid : Introduction

## Recherche autonome

- CSS Grid permet de découper un conteneur à la fois en colonnes et en lignes, et les enfants de se conteneur vont se placer selon les cases.
- Flexbox agit sur une seule dimension à la fois (ligne ou colonne), tandis que Grid agit sur les deux dimensions en même temps. Grid permet de gérer la mise en page d'une page web au complet ou d'une galerie par exemple, tandis que Flexbox est plus adapté pour des usages plus ciblés, comme la disposition d'un menu.
- Une grille de trois colonnes se crée ainsi : 

```css
.conteneur {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
```

`repeat(3, 1fr)` est un raccourci pour `1fr 1fr 1fr`.

- L'unité `fr` signifie "fraction" et est une unité de l'espace restant.

- `minmax(min, max)` donne à une colonne ou une ligne une taille **plancher** et une taille **plafond**.

    `minmax(200px, 1fr)` signifie « jamais moins de 200px, et au-delà, prends ta part de l'espace libre ».
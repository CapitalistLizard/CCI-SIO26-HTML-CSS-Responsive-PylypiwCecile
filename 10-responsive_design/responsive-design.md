# Partie 10 - Le responsive design

## Recherche autonome

- Une page doit être responsive pour pouvoir être consultable et ergonomique sur tous les supports (smartphone, tablette, écran widescreen...)
- `meta viewport` sert à indiquer comment se comporte le contenu de la page par rapport à la largeur de son affichage. 
- Une media query modifie certaines propriétés CSS selon la taille (largeur ou hauteur) du viewport.
- Un élément de largeur fixe ne change pas de taille lorsque le viewport change, ce qui arrive par exemple avec une largeur en `px`, une largeur fluide varie selon la largeur du viewport (par exemple avec une largeur définie en `%`).
- On choisit un point de rupture selon la largeur où la mise en page commence à se "casser" : conteneurs trop larges, texte trop gros... On se base sur le contenu et sa visibilité. 
- On teste une page à plusieurs largeurs d'écran pour s'assurer que tout s'affiche correctement selon l'appareil utilisé. 

## Formalisation

Dans le `<head>`, `<meta name="viewport" content="width=device-width, initial-scale=1.0">` indique que la page prend la largeur réelle de l'écran de l'appareil, sans zoom au départ. 

Une media query s'écrit `@media (max-width: 768px) { ... }` : les règles CSS entre les accolades ne s'appliquent que si le viewport respecte la condition (`min-width` ou `max-width`).

Les unités fluides (`%`, `vw`/`vh`, `em`/`rem`) varient selon le parent, le viewport ou la taille de police, contrairement au `px` qui reste fixe.

On choisit un point de rupture en élargissant la page petit à petit et en repérant la largeur où la mise en page commence à se "casser" : on se base sur le contenu plutôt que sur des appareils précis.

On teste la page avec le mode responsive du navigateur (F12) et sur de vrais appareils, à plusieurs largeurs d'écran, pour vérifier que tout reste lisible et utilisable.
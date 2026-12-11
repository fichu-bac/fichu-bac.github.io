# Fichu, le site

Site vitrine et boutique de Fichu : fiches de révision du bac en PDF.

- `index.html` : tout le site (une seule page, sections Matières, Philosophie, Aperçu, Tarifs, Méthode, FAQ).
- `img/` : aperçus des fiches (page 1 nette, pages 2 à 4 en basse résolution, floutées sur le site).

## Réglages

En bas de `index.html`, l'objet `CONFIG` contient :

- `links` : le lien Payhip de chaque produit (`complet`, `pack-existence`, `pack-culture`, `pack-morale`, `pack-connaissance`, `pack-techno`, et `fiche-<notion>` pour chaque fiche à l'unité). Un lien vide affiche « La boutique ouvre très bientôt ».
- `email` et `tiktok` : affichés dans la FAQ.

## Mise en ligne

Le site est publié avec GitHub Pages, depuis la branche `main`, à la racine du dépôt, à l'adresse https://fichu-bac.github.io/ (dépôt nommé `fichu-bac.github.io`).

`robots.txt`, `sitemap.xml` et `og.jpg` (aperçu des liens partagés) servent au référencement Google.

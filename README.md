# sophroresearch.org

Site statique multilingue de Sofrocay Research Unit, construit par Jekyll et servi par GitHub Pages.

## Langues

Français, anglais, italien, allemand, néerlandais, espagnol (`fr`, `en`, `it`, `de`, `nl`, `es`).

- `_data/<langue>.yml` : tous les textes de la page d'accueil d'une langue (accroche, axes, publications, actualités).
- `<langue>/index.html` : page d'accueil, construite à partir du fichier de données.
- `index.html` : redirige vers la langue du navigateur, l'anglais par défaut.

## Blog

Un article = un fichier `<langue>/_posts/AAAA-MM-JJ-titre-court.md` :

```
---
title: Titre de l'article
---
Texte en Markdown.
```

L'article paraît dans `/<langue>/blog/`. Le lien « Blog » et les derniers articles n'apparaissent dans une langue que lorsqu'elle a au moins un article.

## Reprise sur sofrocay.com

`/<langue>/embed.json` contient le contenu de la page d'accueil et les cinq derniers articles. La page « Research Unit » de sofrocay.com lit `https://sophroresearch.org/fr/embed.json` à chaque visite : modifier ce dépôt suffit à la mettre à jour.

# Pepet Conseil

Site de Pepet Conseil, cabinet de conseil en patrimoine et en investissement à Cannes (gérant : Charles Pepet). Site statique (HTML et CSS, sans JavaScript ni étape de build), sur la charte du logo : noir et blanc, capitales à empattements espacées, monogramme « cp » manuscrit.

**Aperçu en attente de validation par Charles : `noindex` et `robots.txt` fermé.**

## Pages

- `index.html` : accueil sur une page (ouverture, approche, domaines, le cabinet, contact).
- `mentions-legales.html` : mentions légales tirées du registre (SIREN 948 949 961).

## Voir en local

À la racine du dépôt :

```
python -m http.server
```

puis ouvrir http://localhost:8000/.

## À compléter avec Charles avant la mise en ligne

- E-mail et téléphone du cabinet (emplacement commenté dans la section Contact de `index.html`).
- Numéro ORIAS et catégories, association professionnelle, médiateur, capital social (emplacements commentés dans `mentions-legales.html`). Ces mentions sont obligatoires pour un intermédiaire en assurance ou en finance.
- Relecture des textes de l'approche et des domaines.
- Le logo est recomposé en typographie (Cormorant Garamond et Mrs Saint Delafield) : le remplacer par le fichier d'origine si Charles l'a en vectoriel.

## Mise en ligne sur pepet-conseil.fr

1. Retirer `<meta name="robots" content="noindex, nofollow">` des deux pages et ouvrir `robots.txt` (`Allow: /`).
2. Remplacer l'adresse de `og:image` par `https://pepet-conseil.fr/assets/img/og-pepet-conseil.jpg`.
3. Ajouter un `sitemap.xml` et une balise canonique par page.
4. Mettre à jour l'hébergeur dans les mentions légales s'il change.

## Polices

Hébergées dans `assets/fonts/` (aucune requête vers Google) : Cormorant Garamond, Jost et Mrs Saint Delafield, sous licence SIL Open Font License.

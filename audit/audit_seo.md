# Audit SEO — Fleurs Roussel

## Périmètre et méthode

J'ai inspecté les six pages du projet local (`/`, `/bouquets`, `/ateliers`, `/livraison`, `/contact`, `/mentions-legales`), leurs fichiers HTML, les images, les liens, `../robots.txt`, l'absence de `sitemap.xml` et le HTML du catalogue reçu sans exécuter JavaScript. Le contrôle initial a été conservé dans le commit `6e5cb35`, avant toute correction. Les six URL locales répondaient en HTTP 200. Les lignes mentionnées dans les preuves initiales correspondent à ce commit ; elles peuvent avoir changé ensuite.

Les vérifications ci-dessous portent sur `http://localhost:8080` et sur les fichiers du projet. Elles ne prouvent pas qu'une version publique a été mise à jour ni qu'un moteur de recherche a exploré ou indexé le site. Aucun nouveau score Lighthouse n'est présenté ici.

## Problèmes observés et corrections

### 1. Exploration bloquée par `../robots.txt` — corrigé

- **Preuve avant correction :** `../robots.txt` contenait `User-agent: *` puis `Disallow: /`. `GET /robots.txt` répondait en HTTP 200 avec cette règle.
- **Effet :** les robots respectant ce fichier ne pouvaient explorer aucune page.
- **Ce que j'ai fait :** j'ai remplacé la règle par `Allow: /` dans `../robots.txt`.
- **Vérification :** `GET /robots.txt` répond en HTTP 200 avec `User-agent: *` et `Allow: /`.
- **Commit :** `e487012`.

### 2. Accueil exclu de l'indexation — corrigé dans le projet local

- **Preuve avant correction :** `index.html:8` contenait `<meta name="robots" content="noindex, nofollow">`.
- **Effet :** la page demandait à ne pas être indexée et à ne pas suivre ses liens.
- **Ce que j'ai fait :** j'ai retiré cette directive de préproduction.
- **Vérification :** l'accueil répond en HTTP 200 et le HTML servi ne contient plus `noindex`.
- **Commit :** `9cdbb7b`.

### 3. Adresse canonique de préproduction sur l'accueil — corrigé sans inventer d'URL

- **Preuve avant correction :** `index.html:9` déclarait `https://preprod.fleurs-roussel.fr/` comme URL canonique.
- **Effet :** cette adresse de préproduction était présentée comme la version de référence de l'accueil.
- **Ce que j'ai fait :** j'ai retiré cette balise. Je n'ai pas ajouté d'autre adresse canonique sans avoir vérifié l'adresse publique à utiliser.
- **Vérification :** le HTML servi de l'accueil ne contient plus `preprod.fleurs-roussel.fr`.
- **Commit :** `9cdbb7b`.

### 4. Titres de navigateur génériques ou identiques — corrigé

- **Preuve avant correction :** `bouquets.html:6`, `ateliers.html:6` et `livraison.html:6` utilisaient tous `<title>Fleurs Roussel</title>` ; l'accueil avait seulement `<title>Accueil</title>`.
- **Effet :** ces titres ne distinguaient pas clairement les pages dans les résultats de recherche.
- **Ce que j'ai fait :** j'ai donné aux six pages des titres distincts, fondés sur leur contenu, par exemple « Bouquets de saison à Blois | Fleurs Roussel » et « Livraison de bouquets à Blois | Fleurs Roussel ».
- **Vérification :** les six URL locales répondent en HTTP 200 et servent les six nouveaux titres.
- **Commit :** `b130933`.

### 5. Même description sur les six pages — corrigé

- **Preuve avant correction :** la ligne 7 de chaque fichier HTML contenait `Bienvenue sur le site de Fleurs Roussel.`.
- **Effet :** la description ne résumait pas le contenu propre à chaque page.
- **Ce que j'ai fait :** j'ai rédigé une description par page en reprenant uniquement les informations présentes sur cette page.
- **Vérification :** les six URL locales servent les nouvelles descriptions.
- **Commit :** `b130933`.

### 6. Titres visibles mal hiérarchisés — corrigé

- **Preuve avant correction :** l'accueil avait trois `<h1>`, les cinq autres pages en avaient deux ; `../livraison.html` passait de `<h1>` à `<h4>` pour ses sous-parties.
- **Effet :** la structure des contenus était difficile à interpréter.
- **Ce que j'ai fait :** j'ai remplacé le nom du site dans l'en-tête par un paragraphe, conservé un seul `<h1>` par page, passé « Les bouquets de la semaine » en `<h2>` et les sous-parties de la livraison en `<h2>`.
- **Vérification :** les six pages servies ont chacune un seul `<h1>` et aucun `<h4>`.
- **Commit :** `4dbc9e2`.

### 7. Image principale de l'accueil sans texte alternatif — corrigé

- **Preuve avant correction :** `index.html:55` contenait l'image `../images/accueil.jpg` sans attribut `alt`. L'image a été inspectée visuellement : elle représente une illustration de fleurs colorées dans un pot vert.
- **Effet :** le contenu de cette image n'était pas décrit dans le HTML.
- **Ce que j'ai fait :** j'ai ajouté `alt="Illustration de fleurs colorées dans un pot vert"`.
- **Vérification :** l'accueil répond en HTTP 200 et sert cet attribut.
- **Commit :** `8686f4f`.

### 8. Fiches des bouquets sans description ni texte d'image — corrigé

- **Preuve avant correction :** les 12 objets de `../data/bouquets.json` avaient `description` et `alt` vides ; `js/catalogue.js` les insérait directement dans les cartes.
- **Effet :** les cartes n'apportaient pas de résumé du bouquet et leurs images n'avaient pas de texte alternatif utile.
- **Ce que j'ai fait :** j'ai rempli les 12 descriptions à partir des notes de Madame Roussel et donné aux 12 images un libellé lié au nom du produit. J'ai écarté la promotion datée de mai 2026 et l'anecdote concernant une cliente.
- **Vérification :** le JSON servi répond en HTTP 200, contient 12 produits et n'a aucun champ `description` ou `alt` vide.
- **Commit :** `13f96b5`.

### 9. Liens « en savoir plus » et « cliquez ici » — corrigé

- **Preuve avant correction :** `../index.html` utilisait ces libellés pour `/livraison` et `/ateliers`, et `livraison.html` pour `/contact`.
- **Effet :** la destination des liens était peu claire lorsque le lien était lu seul.
- **Ce que j'ai fait :** j'ai remplacé les textes par « les modalités de livraison », « consultez les informations sur les ateliers » et « contactez la boutique ».
- **Vérification :** l'accueil et la page Livraison répondent en HTTP 200 sans ces anciens libellés de lien.
- **Commit :** `2a24d8d`.

### 10. Catalogue vide dans le HTML initial — corrigé dans le code

- **Preuve avant correction :** `../bouquets.html` contenait `<ul id="liste-bouquets" ...></ul>` sans fiche. `js/catalogue.js` ajoutait les cartes après un appel à `data/bouquets.json`.
- **Effet :** un client qui ne lance pas JavaScript ne recevait aucun bouquet dans le HTML initial.
- **Ce que j'ai fait :** j'ai placé les 12 fiches dans `../bouquets.html`. Le script conserve le chargement du JSON et les filtres par occasion quand JavaScript fonctionne. J'ai mis à jour `README.md` pour expliquer la synchronisation nécessaire entre le JSON et le HTML.
- **Vérification :** `GET /bouquets` répond en HTTP 200 avec 12 fiches et 12 descriptions dans le HTML initial ; la syntaxe de `../js/catalogue.js` a été contrôlée avec `node --check`. Je n'ai pas réalisé de capture visuelle avec JavaScript désactivé.
- **Commit :** `4a3be8d`.

## Corrections complémentaires vérifiées

### 11. Numéro de téléphone contradictoire — corrigé

- **Preuve avant correction :** `../contact.html:52` affichait `02 54 78 12 30`, alors que son pied de page et les autres pages affichaient `02 54 00 00 00`.
- **Source pour trancher :** le message de Madame Roussel joint au brief se termine par `02 54 00 00 00`.
- **Ce que j'ai fait :** j'ai remplacé dans la zone principale de Contact le numéro affiché et son lien `tel:` par ceux du brief.
- **Vérification :** `GET /contact` répond en HTTP 200 ; le numéro `02 54 00 00 00` apparaît deux fois et `02 54 78 12 30` n'apparaît plus.
- **Commit :** `c98a5fe`.

### 12. Données structurées absentes de l'accueil — corrigé dans le code

- **Preuve avant correction :** aucun script `application/ld+json` n'était présent dans les six fichiers HTML.
- **Ce que j'ai fait :** j'ai ajouté sur l'accueil une description de type `Florist` avec le nom, l'adresse, le téléphone confirmé et les horaires déjà affichés sur le site. Je n'ai pas ajouté d'URL publique non vérifiée. Le type et les champs suivent la [documentation Schema.org](https://schema.org/Florist) et la [documentation de Google](https://developers.google.com/search/docs/appearance/structured-data/local-business).
- **Vérification :** l'accueil répond en HTTP 200 et sert un JSON valide avec ces valeurs. Son exploitation par Google n'a pas été vérifiée.
- **Commit :** `1b508db`.

## Points encore ouverts

### 13. `sitemap.xml` absent

- **Preuve initiale :** aucun `sitemap.xml` à la racine et `GET /sitemap.xml` répondait en HTTP 404.
- **Contrôle complémentaire :** `../README.md` désigne `fleurs-roussel.fr` comme site vitrine. Depuis cet environnement, une requête vers `https://fleurs-roussel.fr/` a échoué avec « Hôte inconnu ». Les six URL publiques finales n'ont donc pas été vérifiées.
- **État :** non corrigé. Je n'ai pas créé de sitemap avec des adresses publiques supposées.

### 14. Aperçu du partage Facebook sans image ni description

- **Source du signalement :** dans son message joint au brief, Madame Roussel indique que le partage du site sur Facebook n'affiche ni image ni texte.
- **Constat dans le code :** les six pages ne contiennent aucune balise `og:title`, `og:description`, `og:image` ou `og:url`.
- **État :** non corrigé. La [documentation de Meta](https://developers.facebook.com/docs/sharing/webmasters) demande une URL d'image accessible pour `og:image` et une URL de page de référence pour `og:url`. L'adresse publique ne répond pas depuis cet environnement, et aucun aperçu Facebook réel n'a pu être contrôlé.

## Rapports Lighthouse existants

Le dossier `audit/` du projet contient cinq rapports HTML de départ, pour l'accueil, les ateliers, les bouquets, le contact et la livraison. Aucun rapport de départ pour les mentions légales n'a été constaté. Ce document ne reprend aucun score Lighthouse non vérifié et ne prétend pas mesurer l'effet des corrections sur ces scores.

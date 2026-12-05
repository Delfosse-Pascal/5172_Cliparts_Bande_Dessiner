# Cliparts Bande Dessinée — Archive locale hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 5172_Cliparts_Bande_Dessiner »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/5172_Cliparts_Bande_Dessiner/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 11 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Mini-site statique **100 % hors-ligne** (HTML/CSS/JS pur, aucun framework) qui indexe une
collection de cliparts de bande dessinée et de musique libre de Pascal Delfosse. Toutes les
pages, vignettes et lecteurs fonctionnent depuis le système de fichiers local (`file://`),
sans accès Internet.

## Ouverture locale

Double-cliquez sur **`index.html`** à la racine. Le site s'ouvre dans votre navigateur par
défaut (Chrome, Firefox, Edge, Brave, Opera récents). Aucune installation, aucun serveur requis.

## Structure du site

```
/
├── index.html                              ← accueil racine (sommaire des 12 collections)
├── README.md                               ← ce fichier
├── musique/
│   └── index.html                          ← 7 pistes MP3 — lecteur HTML5 (1 page)
└── image/
    ├── Bande_Dessiner_ClipartsA1/          428 images → index.html + page-2..9.html      (9 pages)
    ├── Bande_Dessiner_Cliparts_A2/         802 images → index.html + page-2..17.html     (17 pages)
    ├── Bande_Dessiner_ClipartsA3/          355 images → index.html + page-2..8.html       (8 pages)
    ├── Bande_Dessiner_ClipartsA4/          937 images → index.html + page-2..19.html     (19 pages)
    ├── Bande_Dessiner_ClipartsA5/          290 images → index.html + page-2..6.html       (6 pages)
    ├── Bande_Dessiner_ClipartsA6/          394 images → index.html + page-2..8.html       (8 pages)
    ├── Bande_Dessiner_ClipartsA7/          134 images → index.html + page-2..3.html       (3 pages)
    ├── Bande_Dessiner_ClipartsA8/          421 images → index.html + page-2..9.html       (9 pages)
    ├── Bande_Dessiner_ClipartsA9/          344 images → index.html + page-2..7.html       (7 pages)
    ├── Bande_Dessiner_ClipartsA10/         622 images → index.html + page-2..13.html     (13 pages)
    └── Bande_Dessiner_ClipartsA11/         445 images → index.html + page-2..9.html       (9 pages)
```

Pagination : strictement plus de 50 médias par dossier → scission en pages de 50.
La page 1 est `index.html`, les suivantes `page-2.html`, `page-3.html`, etc.
Navigation « Précédent · 1 2 3 … · Suivant » ; la page courante est mise en évidence et non
cliquable.

## Fonctionnalités

- **Trois menus centrés** sur chaque page (ordre fixe) :
  1. **Menu principal** (`nav.main-menu`) — 11 liens vers le site en ligne de Pascal Delfosse
     (ouverture dans un nouvel onglet). Voir la table de mapping ci-dessous.
  2. **Menu social** (`nav.social-menu`) — Pinterest, Flickr, Tumblr, X, YouTube.
  3. **Barre d'outils** (`header.toolbar`) — Musique, Police, Accueil, Mode clair/sombre.
- **Centrage triple-verrou** : règles CSS `!important`, attribut `style=""` inline, et passe JS
  unique au `DOMContentLoaded` (`setProperty(..., 'important')`, sans `MutationObserver` ni
  `setTimeout`). Centrage vérifié géométriquement (gouttières gauche/droite symétriques).
- **Lightbox** : clic sur une image → plein écran ; `Échap` ferme ; flèches ←/→ naviguent
  (avec bouclage). Gestion par délégation d'événements sur `document` uniquement.
- **Mode clair / sombre** : bascule `data-theme` sur `<html>`, persistance `localStorage["theme"]`.
- **Sélecteur de police** : cycle de 5 polices (Calligraphique *Special Elite* par défaut, Courier,
  Georgia, Trebuchet, Verdana), persistance `localStorage["font-idx"]`, le bouton affiche la police
  courante.
- **Lecteur musique** : le bouton « Musique » ouvre `musique/index.html` dans une fenêtre séparée
  nommée `lecteurMusique` (480×380), réutilisée entre navigations → la lecture persiste.
- **Galeries** : grille adaptative `repeat(auto-fill, minmax(180px, 1fr))`, nom de fichier, taille
  (Ko/Mo) et dimensions px sous chaque image (lues dans l'en-tête GIF/JPEG quand disponibles).
- **Charte « bureau administratif »** : beige, gris, bleu encre, blanc ; motifs formulaire / classeur
  / trombone / tampon / grille. Chaque page varie la forme des tuiles (`clip-path` : rectangle, carré,
  cercle, hexagone, losange, trapèze), le dégradé d'en-tête et le motif de fond. Animations limitées
  à des transitions ≤ 300 ms (seule exception décorative : le dégradé animé du bouton Musique).
- **Accessibilité hors-ligne** : `localStorage` enveloppé dans `try/catch` (certains navigateurs
  le bloquent sous `file://`) — la page reste fonctionnelle même si le stockage est refusé.

## Notes sur les ressources externes (échec silencieux)

Le `<head>` de chaque page injecte des ressources hébergées sur `filedn.eu` (favicon, `style.css`,
`script.js`, `basedusite.css`). Elles sont un **bonus d'enrichissement, jamais une dépendance** :

- Les feuilles de style et le script portent `onerror="this.remove()"` → en cas d'échec réseau,
  la balise se retire sans casser la page.
- Tout le CSS et le JS **nécessaires** au fonctionnement sont **inlinés** dans chaque page. Hors
  ligne (ou si `filedn.eu` est bloqué), le site fonctionne intégralement : centrage, thème, police,
  lightbox et lecteur restent opérationnels (vérifié en supprimant les 6 nœuds externes à l'exécution).
- `script.js` distant (enrichit le menu social et réécrit `document.title` quand il se charge en
  ligne) installe un `MutationObserver` borné à l'enrichissement social ; il ne touche pas à la
  structure `<header>`/`<nav>`/`<main>`. Conservé tel quel (audit pré-flight §4).
- `menu.js` distant est **volontairement exclu** : il exécute
  `header.innerHTML = menuContent + header.innerHTML`, ce qui détruirait les boutons de la barre
  d'outils. Le menu principal est reproduit en HTML inline à la place.

## Table de mapping du menu principal (vérifiée HTTP 200)

Catalogue source : `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index_links.js` —
dernière vérification : **2026-06-02**. Chaque URL a renvoyé **200 OK + page HTML valide**.

| # | Libellé | URL | HTTP | Origine du mapping |
|---|---------|-----|------|--------------------|
| 1 | Accueil | `…/index.html` | 200 | racine (catalogue + menu.js) |
| 2 | Menu Rapide | `…/proget/index.html` | 200 | cible réelle trouvée (remplace le repli racine du §8.1) |
| 3 | Aleatoire | `…/aliatoires/index.html` | 200 | menu.js en ligne (confirmé par le catalogue) |
| 4 | Mes Bannieres | `…/Les_Bannieres_De_Pascal/index.html` | 200 | unanime |
| 5 | Musique Pascal | `…/La_Musique_Libre/index.html` | 200 | hub 27 galeries ; `Musique_Finale_Pascal` rejeté (erreur MP3) |
| 6 | Menu Sociaux | `…/menusociaux/index.html` | 200 | unanime |
| 7 | Mon Arts | `…/Les_Toiles_De_Pascal/index.html` | 200 | hub art (alt. `Mes-videos-Arts` aussi 200) |
| 8 | Video en ligne | `…/Video_En_Ligne/index.html` | 200 | unanime |
| 9 | Clips Video | `…/clipenligne/index.html` | 200 | unanime |
| 10 | Folie De Pascal | `…/Index_De_Folie_De_Pascal/index.html` | 200 | unanime |
| 11 | Illution Optique | `…/300_illusions_Optiques/index.html` | 200 | hub illusions (alt. `Optical_Full_Life` aussi 200) |

Préfixe commun : `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/`.
Aucun repli racine n'a été nécessaire : les 11 cibles ont une page réelle qui répond 200.
Le mapping est mémorisé dans `_menu_targets.json` (fichier de tooling exclu du livrable, préfixé `_`)
pour comparaison entre régénérations.

## Curseurs (.cur / .ani)

Aucun fichier curseur n'est présent dans cette arborescence (uniquement GIF, JPG, MP3) — la page
type « curseurs » ne s'applique pas ici.

## Récapitulatif chiffré

- **Médias indexés** : 5179 (5172 images GIF/JPG + 7 pistes MP3)
- **Pages HTML produites** : 110 (1 accueil + 108 pages de galeries + 1 page musique)
- **Collections** : 12 (11 galeries d'images + 1 collection musique)
- **Liens internes cassés** : 0 · **Pages orphelines** : 0 · **Build idempotent** : oui (sortie identique au 2ᵉ passage)

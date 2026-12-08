# Portfolio personnel — Mounir

Site vitrine monopage présentant Mounir, développeur web et designer UI/UX. Le projet met en avant ses réalisations, ses services et ses moyens de contact au moyen d’une interface sobre, responsive et facile à parcourir.

## Fonctionnalités

- Navigation par ancres vers l’accueil, les projets, les services et le contact.
- Section d’introduction avec présentation et boutons d’action.
- Galerie de trois projets : Calculator, Google Clone et YouTube Clone, avec liens vers leurs déploiements.
- Présentation des services de développement web et de conception UI/UX.
- Contact par e-mail et lien WhatsApp dans le pied de page.
- Année du copyright mise à jour automatiquement par un petit script JavaScript.

## Technologies

- **HTML5** : structure sémantique du contenu (en-tête, navigation, sections, articles et pied de page).
- **CSS3** : mise en page, palette de couleurs, composants, transitions et adaptation aux différentes tailles d’écran.
- **JavaScript natif** : actualisation de l’année affichée dans le pied de page.

Aucun framework ni outil de compilation n’est nécessaire. Le document HTML charge la feuille de style externe `style.css`.

## Structure de la page

1. **Accueil (`#home`)** — nom, métier, courte présentation et liens d’action.
2. **Projets (`#projects`)** — cartes des réalisations avec liens externes ouverts dans un nouvel onglet.
3. **Services (`#services`)** — descriptions des prestations proposées.
4. **Contact (`#contact`)** — invitation à discuter d’un projet, adresse e-mail et lien d’envoi de courriel.
5. **Pied de page** — copyright et accès à WhatsApp.

## Design et responsive

Les variables CSS définies dans `:root` centralisent les couleurs et la largeur maximale du contenu. La classe `.wrap` aligne les sections, tandis que Flexbox et CSS Grid organisent les menus, cartes et colonnes. Des requêtes média à **720 px** et **470 px** réorganisent les grilles et ajustent les espacements et la navigation pour les écrans plus petits. Le défilement vers les ancres est fluide et l’en-tête reste visible pendant la navigation.

## Installation et aperçu local

1. Cloner ou télécharger le dépôt.
2. Vérifier que le fichier HTML et `style.css` se trouvent aux emplacements attendus par le lien `<link rel="stylesheet" href="style.css">`.
3. Ouvrir le fichier HTML dans un navigateur. Aucun serveur ni installation de dépendances n’est requis pour cet aperçu statique.

## Personnalisation

Modifier le contenu et les URL dans le HTML pour mettre à jour le profil, les projets, l’adresse e-mail ou le lien WhatsApp. Adapter les couleurs, la typographie, les espacements et les points de rupture dans `style.css`. Le script du pied de page renseigne l’année courante automatiquement.

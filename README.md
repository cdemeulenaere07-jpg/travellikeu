# TravelLikeU — prototype mobile

## Ce que contient cette version
- Interface mobile responsive en français.
- Accueil, formulaire de création de voyage, résultat, voyages enregistrés et profil.
- Création d'un itinéraire de démonstration selon la destination, les dates et le style choisi.
- Sauvegarde locale dans le navigateur (`localStorage`).
- Fichiers PWA pour préparer l'installation sur un téléphone.

## Limites importantes
Ce prototype n'est pas encore une application IA connectée : les suggestions sont des exemples génériques générés localement. Il n'y a pas encore de compte utilisateur, de synchronisation cloud, de lieux vérifiés, de cartes interactives ni de paiement. Ces fonctions nécessitent un backend et des comptes de services configurés séparément. Ne mets jamais une clé API secrète dans le code côté navigateur.

## Tester sur téléphone
La PWA doit être servie depuis une adresse HTTPS pour pouvoir être installée comme application.
1. Décompresse ce dossier.
2. Héberge les fichiers sur un service HTTPS statique (par exemple GitHub Pages ou Netlify) avec l'aide d'un adulte responsable pour les comptes et paramètres.
3. Ouvre l'adresse HTTPS sur ton téléphone.
4. Sur iPhone : Safari > Partager > Sur l'écran d'accueil.
5. Sur Android : Chrome > menu ⋮ > Installer l'application / Ajouter à l'écran d'accueil.

Tu peux aussi ouvrir `index.html` sur ordinateur pour faire un premier essai, mais les fonctions PWA nécessitent HTTPS.

## Prochaine phase de développement
1. Créer un backend sécurisé (Firebase Cloud Functions ou équivalent).
2. Ajouter authentification et base de données.
3. Connecter un fournisseur IA via le backend.
4. Ajouter des données géographiques et vérifier les lieux.
5. Tester sécurité, coûts, confidentialité et règles de publication.


## Version Premium — design
Cette version conserve les fonctions de démonstration existantes et modernise l'interface :
- identité bleu océan et blanc ;
- en-tête photographique immersif ;
- cartes et formulaires affinés ;
- section d'inspiration avec photographies.

Les photos sont chargées depuis Unsplash : une connexion Internet est nécessaire pour les afficher.
Les itinéraires restent des exemples génériques enregistrés localement dans le navigateur. Cette version n'est pas encore connectée à une IA, à un compte utilisateur ni à une base de données cloud.

Pour tester sur iPhone, publie le contenu du dossier `TravelLikeU` sur un hébergement HTTPS avec l'aide d'un adulte responsable, puis ouvre l'adresse dans Safari et choisis Partager > Sur l'écran d'accueil.

# SPORDORA V2.4 — version de test

## Installation / mise en ligne
1. Décompressez l'archive.
2. Publiez le contenu du dossier `spordora-v2` dans un dépôt GitHub Pages séparé de votre V1.2.
3. Ouvrez l'adresse GitHub Pages dans Safari sur iPhone, puis utilisez Partager → Sur l'écran d'accueil.

## Données
- La V2 utilise une nouvelle clé locale `spordora-v3`.
- Au premier lancement sur le même navigateur et la même origine, elle reprend automatiquement le modèle de routines et les journées sauvegardées dans `spordora-v2` ou `spordora-v1`.
- Les données historiques ne sont pas supprimées de l'ancien stockage.
- Exportez une sauvegarde JSON depuis Paramètres avant toute manipulation importante.
- Pour récupérer des données sur un autre appareil, exportez puis importez le JSON.

## Modules
Accueil, routines et préparation des journées futures, objectifs annuels avec récompenses facultatives, suivi course à pied et vélo, notes quotidiennes/personnelles, tâches.

## Important
Cette version est une copie de test. Gardez votre V1.2 publiée et intacte tant que la V2 n'a pas été vérifiée. Le transfert automatique des anciennes routines fonctionne si la V2 est ouverte sur la même origine/navigateur que la V1.2 ; sinon utilisez l'export/import.

## Nouveautés V2.4
- Identité visuelle anthracite, texte clair et typographie Montserrat (chargée en ligne, avec polices de secours).
- Conseils de préparation qui changent automatiquement selon les disciplines activées : course à pied, vélo ou les deux.
- Bilan mensuel des routines calculé sur le total des actions réalisées / prévues. Pour le mois en cours, les journées futures sont exclues du calcul.
- Jauges avec contour clair pour améliorer leur lisibilité.


## Nouveautés V2.4
- Choix du thème clair ou sombre dans Paramètres, mémorisé sur cet appareil.
- Paramètres accessibles depuis la roue dentée en haut de l’application.
- Export JSON avec date de dernière sauvegarde affichée.
- Confirmation avant import pour éviter un remplacement accidentel des données.


## Améliorations V2.4
- Gestion individuelle des citations favorites depuis le tableau de bord : chaque citation enregistrée dispose de son bouton « Retirer ».
- Suppression de tous les favoris possible depuis le même espace.
- Bibliothèque enrichie de citations attribuées à des personnalités connues, en complément des citations anonymes.
- Les favoris existants restent stockés dans `localStorage` sous la clé `spordora-v3` : une mise à jour des fichiers sur le même site ne les efface pas.
- Le bilan mensuel des routines et les conseils sportifs adaptés à la course à pied, au vélo ou aux deux disciplines sont conservés.


## Nouveautés V2.4
- Les tâches ponctuelles sont désormais regroupées dans la rubrique « Routines », sous les routines quotidiennes.
- La navigation principale comporte six rubriques, avec « Paramètres » directement accessible en bas de l’écran.
- Le choix du thème clair ou sombre est accessible depuis cette rubrique Paramètres.

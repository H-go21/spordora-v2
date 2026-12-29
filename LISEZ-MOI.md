# SPORDORA V2.6 — version de test

## Installation / mise en ligne
1. Décompressez l'archive.
2. Publiez le contenu du dossier `spordora_v2` à la racine du dépôt GitHub Pages `spordora-v2`.
3. Ouvrez l'adresse GitHub Pages dans Safari sur iPhone, puis utilisez Partager → Sur l'écran d'accueil.

## Nouveautés V2.6
- Deux streaks indépendantes : régularité (au moins 50 % des routines du jour) et journée parfaite (100 %).
- Affichage de la série actuelle, du record personnel et du nombre total de journées validées.
- Paliers de régularité à 3, 7, 14, 30, 50 et 100 jours, avec badges et citations spéciales débloquées.
- Les journées sans routine planifiée sont ignorées dans le calcul et ne cassent pas une série. Les journées futures ne sont jamais prises en compte.
- Accueil recentré sur les informations du jour : routines, tâches à échéance aujourd'hui ou en retard, séances sportives du jour et note du jour.
- Quatre dispositions prédéfinies : Minimaliste, Productivité, Sportif et Complet.
- Personnalisation libre : afficher/masquer les modules et modifier leur ordre. Les préférences sont enregistrées automatiquement sur cet appareil.
- Navigation inférieure renforcée pour rester fixée au bas de l'écran, avec prise en compte de la zone de sécurité iPhone.

## Données et compatibilité
- La clé de stockage principale reste `spordora-v3` : les données V2.5 sont conservées lors du remplacement des fichiers sur la même origine.
- Les préférences du tableau de bord sont ajoutées au même fichier de données et incluses dans les sauvegardes JSON.
- Exportez une sauvegarde JSON depuis Paramètres avant toute mise à jour importante.
- Les données sont stockées localement dans le navigateur. Pour les transférer vers un autre appareil, utilisez Exporter puis Importer.

## Utilisation hors connexion
Après une première ouverture réussie avec Internet, le service worker met en cache les fichiers essentiels de l'application. SPORDORA peut ensuite être utilisée hors connexion sur le même appareil et dans le même navigateur / mode application. Les polices distantes peuvent être remplacées par une police de secours sans connexion.

## Note sur les streaks
Une journée est éligible dès lors qu'au moins une routine est planifiée. Une journée à 50 % ou plus valide la streak de régularité ; une journée à 100 % valide également la streak parfaite. Une journée en cours n'interrompt pas immédiatement la série si le seuil n'est pas encore atteint : elle reste en attente jusqu'au changement de date. Les journées sans routine prévue sont ignorées.

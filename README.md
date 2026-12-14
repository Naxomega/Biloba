> [!WARNING]
> Biloba n'est en AUCUN CAS affilié, ni maintenu de quelconque manière que ca soit par la Ville de Besançon, Grand Besançon Métropole, ou Keolis Besançon Mobilités (Ginko)
# Biloba
Il aurait pu aussi s'appeler Ginko'Clock, mais j'ai choisi Biloba (*Ginko Biloba* est le nom complet de la plante eponyme)\
Site internet qui permet d'avoir les horaires en temps réel des trams/bus Ginko via une interface légère.\
(En gros, Optymo'Clock mais pour Besançon)
## Fonctionnalités
- Interface simple et élegante
- Utilisable sur des appareils peu puissants
- Visualise chaque arrêt avec toutes les lignes qui y passent
- Voir les arrêts proches de vous
- Une carte pour voir les autres arrêts (fonctionne avec Leaflet)
- Système de favoris (arrêts, lignes et destinations)
- Multimodalité avec les horaires des trains SNCF directement dans la page des gares (uniquement Gare Viotte et Gare de la Mouillère pour le moment)
## Roadmap
- [x] Implémenter toutes les lignes (hors Proxi et spéciales)
- [x] Améliorer l'ésthetique du site (techniquement complêté, mais j'ajouterais plus tard une plus jolie interface si j'en ai vraiment besoin)
- [x] Système de localisation (page "Autour de moi" qui liste les arrêts à proximité)
- [x] Système de stockage persistant (pour des arrêts favoris notamment)
- [x] Interface plus adapté aux appareils mobile (Avec une navbar comme la plupart des applis mobile d'aujourd'hui)
- [ ] Système d'information de chaque bus comme l'appli/site officiel
- [ ] Documentation complète sur l'implémentation de l'API et la logique derrière
- [x] Infos trafic pour chaque ligne
- [x] Retirer un maximum de choses codées en dur (partiel, voir plus bas)
- [ ] Mode Kiosque qui imite les écrans à quai (par exemple pour mettre un vieux télephone à l'entrée de chez vous pour voir les horaires)
- [x] Annonces des bus/trams à haute voix (comme aux stations de tram)
- [x] Priorités sur certaines lignes (par exemple, si je consulte la page Gare Viotte en venant de la ligne L3, les L3 remonteront en haut de la liste)
- [x] Menu paramètres qui permettera de modifier les paramètres de l'app (vous l'avez pas vue venir celle la) (annonces TTS, nombre d'horaires affichées en une fois, etc...)
- [x] Implémentation d'autres services de transports liés de près ou de loin à Besançon (notamment les cars Mobigo et TER/TGV SNCF) (Trains uniquement)
## Implémentation des fonctionnalités
Quelque chose codé "en dur", c'est qu'il est implémenté de manière fixe dans le code (par exemple un bouton T1 en html sur la page "Lignes"). Et le but c'est d'éliminer au maximum les fonctionnalités codées en dur (donc demander à l'API les lignes, et alors créer un bouton T1 avec les infos de l'API), car si Keolis changent les lignes ou autre infos, le site sera immédiatement obsolète, et de plus, ca réduit la charge de travail en termes de maintenance et d'amélioration (par exemple, si je veut modifier le design de la page des horaires, j'ai qu'un seul fichier à modifier au lieu des multiples autrefois)

Voici une checklist ce de qui est en dur ou non (coché = pas en dur)
- [ ] Onglet "Lignes"
- [x] Page de sélection des directions
- [x] Page de sélection des arrêts
- [x] Page des horaires

- [ ] Style et couleurs

Vous noterez que c'est un peu comme une arborescence. Et mon objectif c'est de remonter dans cet arbre pour éliminer progressivement les implémentation en dur.

Je vais pour l'instant laisser tout comme c'est actuellement, car cela me permet d'avoir une forme de contrôle sur les données, et de pouvoir plus facilement réparer des éventuelles erreurs faites par moi ou KBM.
# Documentation
Elle est accessible [ici](Doc\documentation.md)
# Mentions Légales
Ginko, Les mobilités de Grand Besançon Métropole est une marque déposée par Grand Besançon Métropole, touts droits réservés
# Crédits
- Keolis Besançon Mobilité, pour l'API Ginko
- Les contributeurs de Leaflet
- Train Nomade, pour l'API SNCF
## Licence

Ce projet est sous licence **GNU Affero General Public License v3.0 (AGPLv3)**.
Comme dit dans le fichier [LICENCE](LICENCE.MD), ce projet vous est distribué sans la moindre garantie.

### Résumé rapide :

| 🟢 Vos permissions | 🟡 Vos devoirs | 🔴 Vos interdictions |
| --- | --- | --- |
| **Utiliser** le projet gratuitement (perso ou commercial) | **Conserver** le nom de l'auteur (Naxoméga) et la mention de licence | **Fermer le code** source en le rendant propriétaire |
| **Modifier** et adapter le code source | **Ouvrir le code** de vos modifications sous licence AGPLv3 | **Relever la responsabilité** de l'auteur en cas de bug |
| **Redistribuer** ou **héberger** l'application en ligne | **Rendre le code accessible** aux utilisateurs du site/service (lien web) |  |

> _Ce résumé est fourni à titre indicatif. En cas de doute juridique, seul le texte du fichier [LICENSE](LICENSE.MD) fait foi._
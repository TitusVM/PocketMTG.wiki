# PocketMTG
## Description
PocketMTG est une application mobile dont le but est d'accompagner les joueurs du jeu de cartes [Magic The Gathering](https://magic.wizards.com/en) durant leur partie de jeu. L'application est construite autour de deux fonctionnalités essentielles au jeu:
* un compteur de vie partagé
* un lanceur de dés (à facettes variables)
* un générateur de proxy

Le compteur de vie est partagé entre plusieurs joueurs dans une même "room" multijoueur. L'accès à celle-ci se fait à travers un QR code soit directement dans PocketMTG (utilisation du capteur caméra) ou alors depuis l'application caméra (nice-to-have).

Le but du compteur de vie n'est pas seulement d'indiquer le nombre de points de vie des joueurs, mais permet aussi de suivre les dégâts de certains effets indirectes (poison, dégâts de commandant) qui modifient les conditions de victoire. Par exemple, un joueur perd s'il atteint 10 points de poison même en ayant encore tous ses points de vie.

## Objectifs principaux
* assurer l'aspect multijoueur (une room avec plusieurs joueurs)
* pouvoir générer et lire des codes QR
* mettre en place un générateur de nombres aléatoire (mécanique de lancer de dés)
* respecter les bonnes pratiques UX
* pouvoir générer une carte sur mesure (Nom/Type/Couleur, Description, Power/Toughness etc...)

## Objectifs secondaires
* intégrer des éléments officiels du jeu à travers une API (p.ex [Scryfall](https://scryfall.com))
* animer le lancer de dés
* 
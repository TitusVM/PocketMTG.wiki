# PocketMTG
## Description
PocketMTG est une application mobile dont le but est d'accompagner les joueurs du jeu de cartes [Magic The Gathering](https://magic.wizards.com/en) durant leur partie de jeu. L'application est construite autour de deux fonctionnalités essentielles au jeu:
* un compteur de vie partagé
* un lanceur de dés (à facettes variables)
* un générateur de proxy (nice-to-have)
Le compteur de vie est partagé entre plusieurs joueurs dans une même "room" multijoueur. L'accès à celle-ci se fait à travers un QR code soit par l'application caméra (nice-to-have) ou alors directement depuis l'application.

Le but du compteur de vie n'est pas seulement d'indiquer le nombre de points de vie des joueurs, mais permet aussi de suivre les dégâts de certains effets indirectes (poison, dégâts de commandant) qui modifient les conditions de victoire. Par exemple, un joueur perd s'il atteint 10 points de poison même en ayant encore tous ses points de vie.
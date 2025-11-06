8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog 

Nous n'avons pas beaucoup de place pour stocker et nos placards sont pleins ; les imprimantes sont couteuses et souvent volumineuses ; nous voulons la déplacer facilement pour des [animations](https://github.com/arnaudrco/festisol/wiki) ; pourquoi ne pas prendre une ancienne imprimante [jouet](https://github.com/arnaudrco/festisol/wiki/Imprimante-3D-jouet-TINA2) et la remettre à neuf ? 

Vous pouvez réparer à [Orsay](https://github.com/arnaudrco/exemples/wiki/Impression-3D)[ Bures](https://github.com/anumby-source/developpement-voiture/wiki/Impression-3D),
[amusez vous à concevoir un objet en ligne sans programmer](https://github.com/anumby-source/developpement-voiture/wiki/Impression-3D-Tinkercad)
[programmer un objet avec un logiciel libre](https://github.com/arnaudrco/exemples/wiki/Impression-3D-Openscad) préparer des animations pour les [Ecodélégués](https://github.com/arnaudrco/festisol/wiki/Ecod%C3%A9l%C3%A9gu%C3%A9s) avec notre imprimante jouet [TINA2](https://github.com/arnaudrco/festisol/wiki/Imprimante-3D-jouet-TINA2)  

# Consignes

NE PAS ETEINDRE SI BUSE CHAUDE 

## ventilateur d'origine 

<img width="613" height="363" alt="image" src="https://github.com/user-attachments/assets/c5d2142b-0fb8-41fd-9941-15409572b298" />

ne tourne pas
grillé ? Mauvais contact ? (diagnostic à faire)
il est encore "en place" mais débranché (ne devrais pas gêner)
à terme il faudra le retirer s'il s'avère grillé (après diagnostic)

## nouveau ventilateur installé / branché
il y a 2 vis plus longues. Elles sont pour les 2 coins du bas.
tourne mais a un mauvais contact
j'ai "tordu" le fil pour essayer de maintenir le contact
cette torsion (boucle) est maintenue par une petite attache plastique noire + vis au-dessus du ventilo
soit remplacer le fil, soit acheter/remplacer tout le ventilo
en attendant vérifiez régulièrement visuellement qu'il tourne (car silencieux). Il doit se mettre en marche à partir de 50°C.

## nouveau firmware
pour info le homing Z ne se fait plus en haut avec à la pièce que tu as imprimé (rouge)
à la place il se fait désormais en bas via le capteur. C'est plus logique...

## plateau magnetique
e coin abimé doit être placé à l'avant-droit
veiller à bien placer le plateau sans qu'il ne dépasse d'aucun coté

## bouton / encodeur rotatif
il fonctionne pas super...
on peut faire avec mais envisagez de le remplacer si vraiment trop pénible

[encodeur rotatif](https://github.com/arnaudrco/exemples/wiki/R%C3%A9parer-un-micro-onde)
 
# Amélioration de l'imprimante

<img width="535" height="501" alt="image" src="https://github.com/user-attachments/assets/353e5c6b-5440-44ae-9bad-b8d4492eb381" />


Le matériel informatique se périme vite. Notre imprimante [TINA](https://github.com/arnaudrco/festisol/wiki/Imprimante-3D-jouet-TINA2) avait besoin de réglage ; même une "vieille" imprimante 3D de 2 ans qui n'est plus commercialisée se répare ! Ambroise l'a démontée et nous allons remonter un nouveau ventilateur !

nous allons ajouter une pièce



démontage 

<img width="669" height="475" alt="image" src="https://github.com/user-attachments/assets/e10133bb-7f8c-42e4-9a9b-366124ac355b" />

merci Ambroise pour la [video](https://www.reppersdelight.spacymen.com/public/RD_images/Tina2_Protection_removal_480.mp4)





# Imprimante 3D TINA 2

La TINA d'occasion m'a donné un peu de mal ( 2 buses bouchées, galet d'entrainement du filament encrasé, papier 3M gondolé ..). Mais cela vaut le coup !

Merci Ambroise pour la documentation

https://www.reppersdelight.spacymen.com/index.php?


notre nouvelle petite imprimante 

<img width="350" height="419" alt="image" src="https://github.com/user-attachments/assets/aa3e6543-d763-4bd8-bbbc-b40490209447" />



## changement de buse

<img width="776" height="572" alt="image" src="https://github.com/user-attachments/assets/1d794926-8eb2-45c3-a098-54dbcab80faa" />

## nouveau logiciel

Les logiciels de construction de pièce (modeleur) et interface vers imprimante (trancheur) sont préinstallés sur les PC portables des Muses. Pour le micro logiciel (firmware) de l'imprimante :

https://github.com/weedo3d/Tina2Upgradefirmware/tree/main/Release/V1.2.0

https://github.com/weedo3d/TINA2firmware/tree/main/Release/V2.16.0

Logiciel Ambroise à tester

## Électronique de la TINA 2. 

<img width="514" height="441" alt="image" src="https://github.com/user-attachments/assets/465cc0d9-2ae8-4e44-a917-1b57dd5aae25" />

## Ventilateur

<img width="1265" height="1265" alt="image" src="https://github.com/user-attachments/assets/9f5f1cf5-fe19-4da3-a9cf-3f4d44fafcd7" />

Sur [thingiverse](https://www.thingiverse.com/thing:6652893)

<img width="350" height="279" alt="image" src="https://github.com/user-attachments/assets/c1984ed3-3c1f-4c9e-81e0-4b1ce93d40f1" />

Ventilateur Ambroise à tester

# Référence

L'imprimante a du potentiel mais je galère pour la régler; faut-il mettre un plateau chauffant comme la TINA2s ? j'ai contacté [Ambroise](https://www.reppersdelight.spacymen.com/index.php?) 

Pas besoin d'ajouter un plateau chauffant.J'ai énormément travaillé sur ce modèle dont j'ai hacké le firmware.Je la connais par cœur et je pourrais te la régler.Mon blog [ici](https://www.reppersdelight.spacymen.com/index.php?) avec pas mal de taf consacré à cette imprimante

https://www.reppersdelight.spacymen.com/index.php?category/Weedo

1. [Animation jardin solaire 2023](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
1. [Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Escape game](#escape-game--escape-game)
1. [Reparation de cymbales électroniques](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
1. [Zéro déchet](https://github.com/arnaudrco/festisol/wiki/Zero-d%C3%A9chet)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Boite à outils pour construire les jouets](https://github.com/anumby-source/jouets/wiki#%C3%A9tape-1--la-bo%C3%AEte-%C3%A0-outils)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)








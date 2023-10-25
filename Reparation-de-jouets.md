Reparation de jouets [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

1. [Jouets à réparer](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-r%C3%A9parer)
1. [Jeux informatiques anciens](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
1. [ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
1. [Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
1. [télécommande IR pour tractopelle](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
1. [Jouets à construire](https://github.com/arnaudrco/exemples/wiki/Jouets-amusants)
1. [Jouets à construire pour tout petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

Une voiture sans  [télécommande](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande) ? Pas facile mais j'ai pu refaire une nouvelle électronique à partir des élements restants

![image](https://github.com/arnaudrco/festisol/assets/90700891/e773fd54-263e-4987-8798-631485640471)

Une petite moto électrique abandonnée dans la rue ; la batterie au plomb a été changée contre une batterie provenant d'un PC portable : elle s'allume, vrombit et avance sans problème !

![image](https://github.com/arnaudrco/festisol/assets/90700891/67258243-0012-48d5-98e6-a70e341cab42)

Les jouets sont souvent facilement réparables avec un peu de couture, avec un multimètre ou simplement en vérifiant l'état du boîtier à piles https://www.repaircafe-orsay.org/reparer-les-jouets/

Je propose de regarder une réparation plus complexe d'une batterie de 5 cymbales trouvée sans cables et fonctionnant à l'origine avec une console de jeux. 

# Reparation d'une batterie de 5 cymbales

Nous avons trouvé un jouet cassé dont il reste le bloc composé de 5 cymbales. Les connecteurs sont arrachés. Nous avons réparé ce jouet pour le faire fonctionner sans sa console d'origine 

![cymbale](https://github.com/arnaudrco/arnaud-rco/blob/main/cymbale.PNG)

Comment réparer une cymbale Nintendo ?

les codes se trouvent [ici](https://github.com/arnaudrco/festisol/tree/main/cymbale)


# Réalisation d’une cymbale unique

![image](https://user-images.githubusercontent.com/90700891/204108666-a415176a-2a08-46c3-8c4b-81b0cb07e9c9.png)

La cymbale est composée d'un capteur piezzo

![image](https://user-images.githubusercontent.com/90700891/204108792-4e165879-6b4a-412e-91ec-541dc088aa2e.png)


# Réalisation d'un ensemble de 5 cymbales

le code se trouve [ici](https://github.com/arnaudrco/festisol/blob/main/cymbale/batterie-5-cymbales.ino)

## connexion sur PC

La batterie utilisait la console Nintendo pour être commandée. Les sons produits par la batterie peuvent être reproduit sur un PC. Nous utilisons Hairless MIDI : logiciel libre en version Linux, Mac ou PC disponible [ici](http://projectgus.github.io/hairless-midiserial/)

![image](https://user-images.githubusercontent.com/90700891/204108714-6065ac29-0f27-4fd2-be4f-d5b25016bac7.png)

## connexion des cymbales sans la console Nintendo

![image](https://user-images.githubusercontent.com/90700891/204108839-d31d3ead-43d2-43ab-afc4-9b9ee8a0686e.png)

EN COURS Une version sans logiciel ( vue comme un clavier musical en mode USB HID ) 

Ne jetez plus vos jouets ! Les jouets cassés sont souvent en plastique, ils sont très souvent réparables facilement. 

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)




[J'ai mis 2-3 truc sur ce drive]
(https://drive.google.com/drive/folders/1X4_WQbijav7gtIXJmM1oY7YymZYZnvQL?usp=drive_link)Welcome to the D-Mur-Jeu---421

wiki! Mais on est où là ?!
Je comprends rien on est sur un site ou dans un invité de commande ? *réalise* C'est juste un réseau social de geek en fait.

Bref je ne sais pas vraiment ce que je fais mais comme c'est sensé être le wiki et que je comprends "l'endroit où on parle en français", bah je vais résumer un peu le projet ici.

Quête principale : Réaliser un jeu mural/borne de 421 selon les règles du Dollemol (ils seraient les premiers à tester l'hypothétique jeu).
Quête post-game : Réaliser le jeu de 421 mural entièrement analogique (horlogerie industrielle + machine old-school de casino)

**Etape 1 :  421 - Type "règles du Dollemol"**
- Le but du 421 est de faire le meilleur score à chaque tour.
- Une partie se compose de plusieurs manches. Lorsqu'un joueur perd une manche il perd 1 vie, chaque joueur commence la partie avec 2 vies.
- La partie se termine lorsqu'un joueur perd ses deux vies.
- Chaque manche est divisée en 2 phases principales : la CHARGE suivie de la DÉCHARGE.
- Pour N joueurs il y à N*5+1 jetons dans le pot au début de chaque manche.
- Lors de la CHARGE, le perdant du tour prends des jetons venant du pot. La CHARGE prend fin lorsqu'il n'y à plus de jetons dans le pot.
- Lors de la DÉCHARGE, le perdant du tour prends des jetons venant de la cagnotte du meilleur joueur du tour. Un joueur est sauvé lorsqu'il n'a plus de point dans sa cagnotte. La DÉCHARGE prend fin lorsqu'il ne reste plus qu'un joueur avec la totalité des jetons.
- Le perdant de la manche perd une vie et une nouvelle manche commence.

règles du Dol:
- Lorsqu'il ne reste que 2 joueurs lors de la DÉCHARGE, le score 421 permet de sauver le joueur.
- Un seul lancer par tour lors de la CHARGE, et jusqu'à 3 lancers (maximum) lors de la DÉCHARGE.
- La "mortalité" des joueurs : lorsqu'un joueur perd un manche il devient "mortel", à la seconde il "meurt". (et paie sa tournée)

**Etape 2 : CONCEPTION**
Mélangez une machine à sous de casino et un jeu de comptoir... et ça fait uunn e jmeauc hdien ec oàm pstoouisr .d.e. casino 
(1/fun)

Plus sérieusement, le projet est né de ma découverte frustrante des machines à sous de casino, entièrement numérique, conçu pour distiller la dopamine en laissant les joueurs passif, ayant abandonnés à la fois l'essence du jeu et de la beauté mécanique.

1) Le "hasard" - est nécessaire pour un jeu de dés. Mais comment "matérialiser" le hasard en mécanique ? Un dé propulsé dans une ampoule dont la surface intérieure serait irrégulière. Le dé est lu par un lecteur Braille à pins une fois le dé retombé dans le fond de l'ampoule. (voir si déterministe)

2) Le "jeu" - interagit avec le.s joueur.s en reprenant les codes des machines à sous (Levier, boutons, guichet 'flipboard', lumière, son)

3) Les règles - sont (dans un premier temps) traitées par un micro-ordinateur. Celui-ci fait le lien entre les inputs (joueur>bouton, joueur>levier) et les outputs (dés>guichets, phases>lumières)

**Etape 3 : LE PROGRAMME**
Le programme se trouve dans le read-me sur la page d'accueil du projet (il me semble) il est quasi terminé (un élément ne fonctionne pas encore).
Il devra traité les inputs et outputs en fonctions des règles du jeu. Etant destiné à un public type "bar" la robustesse du programme (et du jeu physique) est un élément primordial du projet.
Le programme est loin d'être optimal et peut être condensé. Je débute en python comme tu le sais.

(((J'hésitais à me lancer dans un jeu type "mobile" ou "flash" à la Balatro mais version 421, coopératif/concurrentiel avec une esthétique pixel-art...mais je ne vais pas partir dans tous les sens car apprendre les interfaces et la programmation de jeu c'est pas vraiment compatible avec l'apprentissage de machine hardware...mais si quelqu'un veut développer un jeu avec moi je suis chaud!)))

Désormais je vais devoir me renseigner sur le GPIO.

j'en suis là actuellement!

**Etape 4 : LA MACHINE**
La machine héberge tous les composants nécessaires au fonctionnement du jeu (cerveaux-moteur, circuit, ampoule à dés, inputs, outputs, bac à pièces,...).
Elle sera construite en matériaux bois, acier inoxydable, plastique et plexi ou acrylique (pas de verre en cas de rage-quit sauf si épaisseur > 12mm).
Elle doit être un minimum waterproof (à destination d'un bar). Facilement nettoyable et avec accès pour l'entretien et la maintenance.
En fonction des fonds disponibles, je souhaite employer des artisans.
PS : J'adore l'esthétisme rétro des machines à soda des Call Of Zombie et du jeu Fall Out. (style Atomic Punk 70-80s)

**Etape 5 : L'EXPOSITION**
L'endroit stratégique reste le bar, ce n'est pas une machine à sous mais un jeu payant (chaque joueur doit insérer une pièce dans l'encoche prévue à cet effet) car la législation en matière de jeu d'argent et de hasard et hyper stricte et demande de passer des certifications. De plus je ne souhaite pas faire de concurrence à des acteurs biens trop puissants pour moi (casino, mafia, état).
Cette phase d'exposition servira de phase de test et j'en profiterai pour contacter des placeurs de jeux.
Si je trouve preneur alors je pourrai me lancer dans la conception de 421 avec des règles spécifiques, voire même d'autres jeux de comptoir.

**Etape 6 : LE POST-GAME**
Le véritable objectif de ce projet et que je puisse rentrer dans le monde du développement et de la mécanique. J'attends depuis qu'on m'a demandé "ce que je ferai quand je serai grand" de réaliser mon rêve : être inventeur.
Un "divertissement" abordable (vendu à des entreprises pour des consommateurs), personnalisable et à la portée de tous m'a semblé être un choix de premier projet judicieux. 
Le prototype sera électromécanique. En revanche je chercherai un mécène afin de pouvoir concevoir une machine complétement mécanique (+ électrique pour la partie lumière uniquement). 

**Etape 7 : PROJETS A VENIR**
- un automate de pile ou face
- le jeu de 421 balatro-like
- un automate cellulaire logique (conçu pour être Turing complet à l'échelle cellulaire ---> programmation organique)
- la cryptosignature ---> méthode graphique de chiffrement NP complexe
- une infographie scientifique universelle

Merci de m'avoir lu.
                                    -Superc3be
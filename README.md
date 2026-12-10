# Jeu de la Bataille (Python POO)

## 1. Cahier des charges

Le but de ce mini-projet est de réaliser un programme en Python permettant de jouer à la bataille à partir d'un jeu de 52 cartes.

Ce programme doit être développé en utilisant les principes de la **programmation orientée objet**.

Chaque carte est caractérisée par deux informations :

- sa **couleur** : cœur, carreau, trèfle ou pique ;
- sa **valeur** : de 1 à 13.

La bataille est un jeu de cartes simple qui se joue à **deux joueurs** avec un jeu classique de 52 cartes.

## 2. Composition du jeu de cartes

Le paquet contient 52 cartes réparties en :

- 4 couleurs : cœur, carreau, trèfle et pique ;
- 13 valeurs par couleur, numérotées de 1 à 13 (du plus faible au plus fort) :
  - 1 : As
  - 2 à 10 : cartes numérotées
  - 11 : Valet
  - 12 : Dame
  - 13 : Roi

## 3. But du jeu

Gagner la totalité des cartes du jeu.

## 4. Déroulement d'un tour

Chaque joueur retourne en même temps la carte du dessus de son paquet. Celui qui a la carte la plus forte remporte les cartes posées et les glisse sous son paquet.

## 5. En cas d'égalité : la bataille

Quand les deux joueurs posent des cartes de même valeur, il y a **bataille** :

1. Chaque joueur pose une carte cachée, puis une nouvelle carte visible.
2. On compare les nouvelles cartes visibles : la plus forte remporte tout le pli (toutes les cartes déjà posées).
3. Si les cartes visibles sont encore égales, on recommence (une carte cachée + une carte visible) jusqu'à ce qu'une carte prenne l'avantage.

## 6. Fin de la partie

La partie se termine dès que l'un des deux joueurs n'a plus de cartes. L'autre joueur, qui a récupéré l'ensemble des 52 cartes, est déclaré **vainqueur**.

Si un joueur n'a plus assez de cartes pour terminer une bataille, il perd la partie.


1. Quelles sont les règles du jeu ?

- Joueurs et paquet : Deux joueurs s'affrontent avec un jeu classique de 52 cartes distribué équitablement (26 cartes chacun au départ).
- Hiérarchie des cartes : Les valeurs vont de 1 à 13 dans l'ordre croissant (1 = As, 2 à 10 = cartes numérotées, 11 = Valet, 12 = Dame, 13 = Roi). La couleur (cœur, carreau, trèfle, pique) n'intervient pas dans la comparaison.
- Tour normal : Chaque joueur pose la carte du dessus de son paquet. Celui dont la carte a la valeur la plus haute gagne les cartes jouées et les glisse sous son paquet.
- Bataille (égalité) : Si les deux cartes visibles ont la même valeur, chaque joueur pose 1 carte cachée puis 1 carte visible. On compare les nouvelles cartes visibles : la plus forte remporte toutes les cartes posées durant le tour et la bataille. Si l'égalité persiste, on recommence (1 carte cachée + 1 carte visible) jusqu'à ce qu'un joueur l'emporte.
- Fin de partie : La partie s'arrête dès qu'un joueur n'a plus de cartes, ou lorsqu'il n'a plus assez de cartes pour terminer une bataille (il faut au moins 2 cartes : 1 cachée et 1 visible). L'autre joueur est déclaré vainqueur.

2. Quels sont les objets nécessaires au fonctionnement du programme ?

- 52 objets cartes : chacun représente une carte définie par sa couleur et sa valeur.
- Des paquets de cartes : un paquet initial de 52 cartes (à mélanger et distribuer), le paquet de chaque joueur, et un pot/pli contenant les cartes posées pendant le tour ou la bataille.
- 2 objets joueurs : chacun possède un nom, un paquet de cartes et la capacité de jouer ou recevoir des cartes.
- 1 objet partie (ou moteur de jeu) : il gère la distribution, le déroulement des tours, les batailles et la fin de la partie.

3. Quelles classes faut-il créer ?

- Carte : représente une carte à jouer.
- Paquet : représente un ensemble de cartes et gère les opérations sur ces cartes (mélanger, piocher, ajouter, compter).
- Joueur : représente un joueur avec son nom et son paquet.
- JeuBataille (ou Partie) : orchestre l'ensemble du jeu selon les règles.

4. Quels sont les attributs et les méthodes associés à chaque classe ?

Classe Carte
- Attributs :
  - couleur (str) : 'cœur', 'carreau', 'trèfle' ou 'pique'.
  - valeur (int) : de 1 à 13.
- Méthodes :
  - __init__(self, couleur, valeur) : initialise la carte.
  - __str__(self) : affiche la carte de façon lisible (ex. : "As de cœur", "10 de pique", "Roi de carreau").
  - __gt__(self, autre), __lt__(self, autre), __eq__(self, autre) : compare deux cartes selon leur valeur.

Classe Paquet
- Attributs :
  - cartes (list) : liste des objets Carte.
- Méthodes :
  - __init__(self, cartes=None) : initialise un paquet (vide ou avec une liste de cartes).
  - remplir_jeu_52(self) : crée les 52 cartes (4 couleurs x 13 valeurs).
  - melanger(self) : mélange aléatoirement les cartes.
  - piocher(self) : retire et renvoie la carte du dessus du paquet.
  - ajouter_en_dessous(self, cartes) : ajoute une ou plusieurs cartes sous le paquet.
  - est_vide(self) : renvoie True si le paquet est vide, False sinon.
  - __len__(self) : renvoie le nombre de cartes dans le paquet.

Classe Joueur
- Attributs :
  - nom (str) : nom du joueur.
  - paquet (Paquet) : paquet personnel du joueur.
- Méthodes :
  - __init__(self, nom) : initialise le joueur avec un nom et un Paquet vide.
  - jouer_carte(self) : pioche et renvoie la carte du dessus de son paquet.
  - recevoir_cartes(self, cartes) : ajoute les cartes gagnées sous son paquet.
  - a_des_cartes(self) : vérifie si le joueur possède encore au moins une carte.
  - peut_faire_bataille(self) : vérifie si le joueur possède au moins 2 cartes pour effectuer une bataille.

Classe JeuBataille
- Attributs :
  - joueur1 (Joueur) : premier joueur.
  - joueur2 (Joueur) : second joueur.
  - pot (list) : cartes posées sur la table au cours du tour ou de la bataille.
- Méthodes :
  - __init__(self, nom1="Joueur 1", nom2="Joueur 2") : initialise les deux joueurs et le pot.
  - distribuer(self) : crée un paquet de 52 cartes, le mélange et distribue 26 cartes à chaque joueur.
  - jouer_tour(self) : fait jouer une carte à chaque joueur, compare les valeurs et attribue le pot ou lance une bataille.
  - gerer_bataille(self) : vérifie que chaque joueur peut jouer 2 cartes, ajoute une carte cachée et une carte visible de chaque joueur au pot, puis compare les nouvelles cartes visibles (en boucle si nouvelle égalité).
  - verifier_fin_partie(self) : vérifie si la partie est terminée et détermine le vainqueur.
  - lancer_partie(self) : exécute la boucle de jeu jusqu'à la fin de la partie et affiche le gagnant.

5. Comment les différents objets interagissent-ils entre eux ?

1. Distribution : JeuBataille crée un Paquet de 52 objets Carte, le mélange, puis distribue les cartes aux Paquets de joueur1 et joueur2.
2. Tour de jeu : JeuBataille demande à chaque Joueur d'appeler jouer_carte(), qui appelle piocher() sur son Paquet. Les deux Cartes sont ajoutées au pot de JeuBataille.
3. Gain du tour : JeuBataille compare les deux Cartes. Le Joueur gagnant reçoit toutes les Cartes du pot via recevoir_cartes(), qui appelle ajouter_en_dessous() sur son Paquet. Le pot est ensuite vidé.
4. Bataille : En cas d'égalité, JeuBataille appelle peut_faire_bataille() sur chaque Joueur. Si les deux le peuvent, chacun pose une carte cachée puis une carte visible ajoutées au pot, et on compare les nouvelles cartes visibles jusqu'à ce qu'un joueur gagne ou ne puisse plus jouer.
5. Fin de partie : JeuBataille vérifie l'état de chaque Joueur avec a_des_cartes() et peut_faire_bataille() pour arrêter la partie dès qu'un joueur n'a plus de cartes ou ne peut plus batailler, déclarant l'autre vainqueur.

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

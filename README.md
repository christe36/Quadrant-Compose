
# Quadrant Compose - Exercice Jetpack Compose

## Le projet

 Le but était d'appliquer la plupart des notions vues jusqu'ici (Text, Row, Column, padding,

Modifier.weight) et de créer un écran divisé en 4 quadrants, chacun

présentant une fonction Composable (Text, Image, Row, Column) avec son nom

et sa description.

## Ce que j'ai fait

J'ai créé le composable ComposeQuadrantScreen avec :

- une Column contenant deux Row (haut et bas), chacune avec un

  Modifier.weight(1f) pour occuper 50% de la hauteur

- dans chaque Row, deux quadrants avec Modifier.weight(1f) pour occuper

  chacun 50% de la largeur, ce qui donne 4 zones égales

Chaque quadrant (ComposeQuadrant) contient :

- une couleur de fond différente

- une marge intérieure de 16dp sur tout le quadrant

- le contenu centré verticalement et horizontalement

- un titre en gras avec une marge de 16dp en dessous

- une description en taille de police par défaut, alignée en justifié

## Ce que j'ai appris

Le Modifier.weight() est vraiment pratique pour diviser l'espace de façon

proportionnelle entre plusieurs éléments dans un Row ou un Column, sans

avoir à calculer des tailles fixes. C'est ce qui permet d'avoir exactement

4 zones égales sur l'écran peu importe la taille de l'appareil.

Comme pour les exercices précédents, le composable reçoit ses textes en

paramètres plutôt que d'utiliser stringResource() directement à l'intérieur.

## Problème rencontré

Même erreur de build que sur mes projets précédents à cause des versions

trop récentes dans libs.versions.toml (core-ktx, activity-compose,

lifecycle-runtime-ktx). J'ai dû les redescendre pour que ça compile avec

la version d'AGP du projet.

## Fichiers principaux

- MainActivity.kt : contient l'écran et les 4 quadrants

- strings.xml : contient les titres et descriptions des 4 fonctions Composable


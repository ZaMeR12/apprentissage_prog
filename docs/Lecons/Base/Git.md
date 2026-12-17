---
title: Git
icon: material/git
---

Git est un système de contrôle de version distribué qui permet de suivre les modifications apportées à des fichiers et de collaborer avec d'autres développeurs sur des projets.
Il est largement utilisé dans le développement logiciel pour gérer le code source et faciliter la collaboration entre les membres d'une équipe.

L'architecture de Git repose sur un modèle de graphe acyclique dirigé (DAG) où chaque commit est un nœud du graphe et les branches sont des pointeurs vers ces commits. Cela permet de gérer efficacement les versions et les branches du code source.

Cela ressemble à un arbre généalogique ou d'archive, où chaque commit représente un instantané du projet à un moment donné.

<br>

Voici un exemple de graphe Git avec des commits et des branches :

``` mermaid
---
config:
    theme: 'classic'
    themeVariables:
        'git0': '#ee2222'
        'git1': '#49ad49'
---
gitGraph
   commit id: "Initial commit"
   commit id: "Base de la structure du projet"
   branch dev
   checkout dev
   commit id: "Première fonctionnalitée"
   commit id: "Correction d'un bug"
   checkout main
   merge dev
   commit id: "Mise à jour"
```

## Commit

Un commit est un enregistrement des modifications apportées à un projet à un moment donné. Il contient des informations sur les fichiers modifiés, ajoutés ou supprimés, ainsi qu'un message décrivant les changements effectués.

## Branch

Une branche est une version parallèle du projet qui permet de travailler sur des fonctionnalités ou des corrections de bugs sans affecter la branche principale (souvent appelée "main" ou "master"). Les branches permettent aux développeurs de collaborer et d'expérimenter sans perturber le code stable.

## Merge

Le merge est le processus de fusion de deux branches distinctes en une seule. Lorsqu'une branche est fusionnée dans une autre, les modifications apportées dans la branche source sont intégrées dans la branche cible. Cela permet de combiner les travaux effectués sur différentes branches et de maintenir un historique cohérent du projet.

<br>

<iframe width="560" height="315" src="https://www.youtube.com/embed/c5TSRxrDEK8?si=0dzNM5p6nIArr4iu" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## :material-github: Github

GitHub est une plateforme de développement collaboratif qui utilise Git pour le contrôle de version. Elle permet aux développeurs de partager leur code, de collaborer sur des projets open source et de gérer les versions de leurs applications.

<iframe width="560" height="315" src="https://www.youtube.com/embed/y-an0v208A0?si=g_-2CqEY3ZNkbDD0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<br>

<iframe width="560" height="315" src="https://www.youtube.com/embed/0IkPdwGrpCc?si=6Nr1GrF9wuZH_3Ly" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Outils pratiques pour utiliser Git

- [Git comet](https://gitcomet.dev/){target="_blank"}: Un outil en ligne de commande pour effectuer des commits Git avec des messages plus conviviaux et interactifs.
- [:material-git:Git](https://git-scm.com/docs){target="_blank"}: La documentation officielle de Git, qui fournit des informations détaillées sur les commandes, les concepts et les meilleures pratiques pour utiliser Git efficacement.

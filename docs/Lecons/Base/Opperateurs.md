---
title: Oppérateurs
icon: lucide/ampersands
---

Les oppérateurs sont la partie du code qui permet de gérer la logique autant sur les conditions que les caculs effectués par le code.

!!! info "Pour information"

    Les exemple sont volontairement montrer en C# seulement pour simplifier l'idée du fonctionnement logique
    de base d'un programme.

## Arithmétique

### Addition (+)

Permet de faire des additions.

!!! note

    Le **++** permet de faire une addition incrémental de 1. Cependant, cet oppérateur **raccourci** n'existe pas sur tous les langages.

    ``` cs
        int compteur = 0;

        // Compteur va devenir 1
        compteur++;
        // Compteur va devenir 2
        compteur++;
    ```

### Soustraction (-)

Permet de faire une soustraction.

!!! note

    Le **++** permet de faire une soustraction décrémentale de 1. Cependant, cet oppérateur **raccourci** n'existe pas sur tous les langages.

    ``` cs
        int compteur = 5;

        // Compteur va devenir 4
        compteur--;
        // Compteur va devenir 3
        compteur--;
    ```

### Multiplication (*)

Permet de faire une multiplication.

### Division (/)

Permet de faire une division.

### Modulo (%)

Le modulo permet de faire une division entre 2 nombres et donne soit **1** s'il y a un reste décimal et **0** s'il en a pas.

??? example

    -   3/2 = 1.5
        - 3%2 = 1
    -   4/2 = 2
        - 4%2 = 0

## Assignation

Permet d'assigner une modification pour les variables.

!!! warning "Attention"

    Un seul **=** n'est pas une comparaison, mais bien une assignation de valeur pour une variable.
    Allez sur la section [**comparaison**](#comparaison) si vous voulez faire autre chose qu'une assignation.

!!! note

    Il existe d'autres oppérateurs d'assignation, mais ceux-ci sont les plus souvents utiles et comprenables.

| **Oppérateur** | **Exemple** | **Équivalence** |
| -------------- | ----------- | --------------- |
| =              | x=5         | x=5             |
| +=             | x+=3        | x=x+3           |
| -=             | x-=3        | x=x-3           |
| *=             | x*=3        | x=*3            |
| /=             | x/=3        | x=x/3           |

## Comparaison

Permet de comparer des variables et/ou des valeurs.

!!! note

    Les oppérateurs de comparaison ne servent qu'à vérifier si c'est vrai ou non. Donc, il retourne par défaut un [booléen](./Variables.md#boolean).

| **Oppérateur** | **Nom**             | **Exemple** |
| -------------- | ------------------- | ----------- |
| ==             | Égale à             | x==y        |
| !=             | N'équivaut pas      | x!=y        |
| >              | Plus grand que      | x > y       |
| <              | Plus petit que      | x < y       |
| >=             | Plus grand ou égale | x >= y      |
| <=             | Plus petit ou égale | x <= y      |

## Logique

Permet de combiner plusieurs autres oppérateurs.

!!! warning "Attention"

    Plus il y a d'oppérateur logique dans une même condition, plus la représentation mentale de cette logique est complexe.
    Parfois, il est plus simple et lisible de décortiquer en plusieurs morceaux les conditions logiques lorsque possible.

| **Oppérateur** | **Nom**     | **Description**                                         | **Exemple**        |
| -------------- | ----------- | ------------------------------------------------------- | ------------------ |
| &&             | ET logique  | Retourne vrai si les deux conditions sont vraies        | x > 3 &&  x < 10   |
| \|\|           | OU logique  | Retourne vrai si un ou plusieurs conditions sont vraies | x > 3 \|\| x < 4   |
| !              | NON logique | Retourne le résultat inverse. Ex: vrai devient faux.    | !(x > 3 && x < 10) |

## Ordre logique des oppérateurs

| Priorité | Opérateurs      | Description                                                |
| -------- | --------------- | ---------------------------------------------------------- |
| 1        | `( )`           | Parenthèses                                                |
| 2        | `++ -- !`       | Incrémentation, décrémentation et négation logique         |
| 3        | `* / %`         | Multiplication, division et modulo                         |
| 4        | `+ -`           | Addition et soustraction                                   |
| 5        | `< > <= >=`     | Inférieur, supérieur, inférieur ou égal, supérieur ou égal |
| 6        | `== !=`         | Égalité et inégalité                                       |
| 7        | `&&`            | ET logique                                                 |
| 8        | `\\|\\|`        | OU logique                                                 |
| 9        | `= += -= *= /=` | Affectation et affectations composées                      |

---
icon: lucide/square-code
title: "Clean Code"
---

Le Clean Code est un concept de programmation qui met l'accent sur la lisibilité, la maintenabilité et la simplicité du code. Il s'agit d'écrire du code qui est facile à comprendre et à modifier, même pour les développeurs qui n'ont pas écrit le code original.

## Uncle Bob

Le meilleur pour parler du Clean Code est Robert C. Martin, également connu sous le nom de "Uncle Bob". Il a écrit un livre intitulé "Clean Code: A Handbook of Agile Software Craftsmanship" qui est considéré comme une référence dans le domaine.

Voici les 2 premières leçons de la conférence de Robert C. Martin sur le Clean Code, qui sont disponibles sur YouTube :

### Leçon 1

<iframe width="560" height="315" src="https://www.youtube.com/embed/7EmboKQH8lM?si=0wZ8iNt5ImTgc44N" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Liste des points abordés dans la leçon 1 :

- Les fonctions doivent être petites et faire une seule chose.
- Les noms des fonctions doivent être explicites et refléter leur comportement.
- Les fonctions doivent avoir un seul niveau d'abstraction.
- Les fonctions doivent avoir un nombre limité de paramètres (idéalement 0 ou 1).
- Les fonctions doivent être organisées de manière cohérente et logique.
- Les fonctions doivent être testables et faciles à comprendre.
- Les fonctions doivent être écrites de manière à minimiser les effets secondaires et les dépendances.
- Le code doit être compris par les autres développeurs, même ceux qui n'ont pas écrit le code original.
- Le code doit être compris par l'auteur du code, même après une longue période d'inactivité.

### Leçon 2

<iframe width="560" height="315" src="https://www.youtube.com/embed/2a_ytyt9sf8?si=RLJLNEj4mPmm62-m" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Liste des points abordés dans la leçon 2 :

- Les classes doivent être petites et avoir une seule responsabilité.
- Les classes doivent être nommées de manière explicite et refléter leur comportement.
- Les classes doivent être organisées de manière cohérente et logique.
- Les classes doivent être testables et faciles à comprendre.
- Les classes doivent être écrites de manière à minimiser les effets secondaires et les dépendances.
- Les commentaires doivent être utilisés avec parcimonie et uniquement pour expliquer le "pourquoi" du code, pas le "comment".
- Le code doit être écrit de manière à être facilement compréhensible par d'autres développeurs, même ceux qui n'ont pas écrit le code original.
- Le code doit être écrit de manière à être facilement modifiable et extensible, afin de faciliter les changements futurs et l'ajout de nouvelles fonctionnalités.
- Le code doit être écrit de manière à être facilement testable, afin de garantir sa fiabilité et sa robustesse.
- Le code doit être écrit de manière à être facilement maintenable, afin de réduire les coûts et les efforts nécessaires pour le maintenir à long terme.
- Le code doit être écrit de manière à être facilement réutilisable, afin de maximiser son efficacité et sa productivité.

## DRY

Le patron DRY (Don't Repeat Yourself) est un principe de programmation qui encourage les développeurs à éviter la duplication de code. L'idée est de centraliser la logique et les fonctionnalités communes dans des fonctions, des classes ou des modules réutilisables, afin de réduire la redondance et d'améliorer la maintenabilité du code.

<iframe width="560" height="315" src="https://www.youtube.com/embed/8hOZe5oVzJY?si=o7gPOxYiMn7YY6f1" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<iframe width="560" height="315" src="https://www.youtube.com/embed/PQ3yEVzBzv0?si=hPWVehum9nYp9S69" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Flexibilité et extensibilité du code

L'importance de la flexibilité et de l'extensibilité du code réside dans la capacité à s'adapter aux changements futurs et à intégrer de nouvelles fonctionnalités sans compromettre la stabilité et la maintenabilité du système existant. Un code flexible et extensible permet aux développeurs de répondre rapidement aux besoins changeants des utilisateurs, d'ajouter de nouvelles fonctionnalités, de corriger des bugs et d'améliorer les performances sans avoir à réécrire complètement le code existant.

<iframe width="560" height="315" src="https://www.youtube.com/embed/vsQya8Ai1jw?si=gMUEBM9uFd4I4ktF" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<br>

![](../../assets/wtfMeter.jpg){width="350" height="350}

## S'assurer que le code fait ce qu'il est censé faire

Même si cela peut sembler évident, il est crucial de s'assurer que le code fait ce qu'il est censé faire.
On ne peut pas simplement dire que le code fonctionne si le code le fait de manière inadéquate ou incorrecte.

Voici un meme qui montre l'importance de s'assurer que le code fait ce qu'il est censé faire :

![](../../assets/memePigeon.jpg){width="350" height="350"}

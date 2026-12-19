---
title: Structures de contrôle
icon: lucide/brain
---

Les structures de contrôles permettent d'établir la logique du code.

!!! info "Pour information"

    Les exemple sont volontairement montrer en C# seulement pour simplifier l'idée du fonctionnement logique
    de base d'un programme.

!!! note "Recommandation"

    Il est recommander de comprendre et lire les [oppérateurs logique](./Opperateurs.md) avant de lire cette leçon.

## Base

### Conditionnelles

Les structures conditionnelles permets de faire une action ou non selon des condition établit par le développeur.

#### If/else if/else (Si/sinon si/sinon)

Le **if** permet de dire sur un premier niveau si telle(s) condition(s) est valide/invalide qu'elle action est effectuée.

??? example

    ``` cs
    class Program {
        static bool EstPair(int nombre) {
            if (nombre % 2 == 0){
                return true;
            }
        }
    }
    ```

Le **else if** permet de dire sur un niveau intermédiaire infini si telle(s) condition(s) est valide/invalide qu'elle action est effectuée.

Le **else** lui il permet de faire une action finale si aucune des autres conditions au dessus de lui était remplissable.

??? example

    ``` cs
    class Program {
        static void StadeDeVieHumaine(int age) {
            // Si l'age est inférieur de 13 ans
            if (age < 13 ){
                Console.WriteLine("C'est un enfant.");
            }
            // Si l'age est inférieur de 18 ans
            else if (age < 18){
                Console.WriteLine("C'est un adolescent.");
            }
            // Sinon si l'age est suppérieur à toutes les autres conditions
            else{
                Console.WriteLine("C'est un adulte.");
            }
        }
    }
    ```

!!! note 

    À prendre en compte que le bloque de if/else if/else exécute seulement la première condition remplissable pour une action. Dès qu'une action a été faite,
    les autres conditions du bloque est ignoré par le programme.

### Répétitives (boucles)

#### For

Le **for** est la boucle de base qui boucle sur un nombre d'itération tant qu'une condition n'est pas arrivée.

??? example

    Voir [**_Mettre une variable dans un string_**](#mettre-une-variable-dans-un-string) pour mieux comprendre cet exemple.

    ``` cs
    class Program {
        static void Main() {
            for (int i = 0; i < 5; i++;){
                Console.WriteLine($"Itération numéro {i}.");
            }
        }
    }
    ```

#### While

Le **while** est une boucle infini tant que la condition est valide.

??? example

    ``` cs
    class Program {
        static void Main() {
            int i = 0;
            while (i < 5) {
                Console.WriteLine(i);
                i++;
            }
        }
    }
    ```

#### Do while

Le **do while** permet de faire une action avant la vérification de condition du **while**.

??? example

    ``` cs
        class Program {
            static void Main() {
                int i = 0;
                do {
                    Console.WriteLine(i);
                    i++;
                } while (i < 5);
            }
        }
    ```

#### Foreach

Le **foreach** permet de lire un tableau au complet.
**ATTENTION**: le **foreeach** est seulement en lecture. Donc, il n'est pas possible d'écrire dans le tableau en utilisant le **foreach**.

??? example

    ``` cs
        string[] fruits = new string[] { "pomme", "banane", "orange" };
        foreach (string fruit in fruits){
            Console.WriteLine(fruit);
        }
    ```

### Branchement (saut)

#### Break

Le **break** permet de mettre fin à une méthode/fonction. Par exemple, cela permet de quitter une boucle si la boucle n'est plus utile à continuer.

!!! warning Attention

    L'utilisation du break doit être fait seulement lorsqu'on maitrise bien la logique de code.
    Car aussi non cela peut faire des effets inverse à ce qui a été voulu.

#### Return

Le **return** permet d'envoyer la réponse qu'attends une méthode/fonction et ainsi finir celle-ci.

## Avancé

### Mettre une variable dans un string

!!! warning "Attention"

    La structure suivante n'est seulement valide pour C#. Il n'est non plus pas garanti d'avoir un équivalent sur tous les langages.

!!! example

    ``` cs
        int age = 15;
        Console.WriteLine($"J'ai {age} ans!");
    ```

### Guard Clauses Pattern (clauses de garde)

Ce patron qui est adapté pour les développeur plus avancés. Il permet de terminer les méthodes/fonctions le plus tôt possible si les conditions de validation sont invalide.
Cela permet de rendre le code plus facilement lisible.

!!! example "Sans clauses de garde"

    ``` cs
        class Usager {
            bool estActif;
            bool estAdmin;
        }


        class Program {
            static void ModifierFormulaire(Usager utilisateur) {
                if (utilisateur){
                    if (utilisateur.estActif){
                        if (utilisateur.estAdmin){
                            // Traitement
                        }
                    }
                }
            }
        }
    ```

!!! example "Avec clauses de garde"

    ``` cs
            class Usager {
                bool estActif;
                bool estAdmin;
            }


            class Program {
                static void ModifierFormulaire(Usager utilisateur) {
                    if (!utilisateur) return;
                    if (!utilisateur.estActif) return;
                    if (!utilisateur.estAdmin) return;

                    // Traitement
                }
            }
    ```

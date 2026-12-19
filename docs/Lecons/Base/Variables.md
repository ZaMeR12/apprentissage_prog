---
icon: lucide/variable
---

Voici les différents types de variables.

!!! info "Types de variables"

    Les types de variables peuvent être différents selon le langage de programmation ou ayant une nommation différente. Mais le principe reste le même.

## Types de variables

### String

Le string est un type de variable qui permet de stocker du texte. Il est généralement entouré de guillemets ou d'apostrophes.

??? example

    === "TypeScript"

        ``` ts
        const nom: string = "Bob avec cheveux";
        ```

    === "Python"

        ``` py
        nom:str = "Bob avec cheveux"
        ```

    === "C#"

        ``` cs
        string nom = "Bob avec cheveux";
        ```

    === "Java"

        ``` java
        String nom = "Bob avec cheveux";
        ```

### Number

Le number est un type de variable qui permet de stocker des nombres. Il peut être un entier ou un nombre à virgule flottante.

TypeScript:

> Dans le cas de typecript, le variable number est déclarée avec le mot clé `number` et il est tout autant des entiers que des nombres à virgule flottante.

??? example

    ``` ts
    const age: number = 30;
    ```

#### Entier

??? example

    === "Python"

        ``` py
        age:int = 30
        ```

    === "C#"

        ``` cs
        int age = 30;
        ```

    === "Java"

        ``` java
        int age = 30;
        ``` 

#### Décimaux

??? example

    === "Python"

        ``` py
        age:float = 30.5
        distanceKm:double = 75.25
        ```

    === "C#"

        ``` cs
        float age = 30.5f;
        double distanceKm = 75.25;
        ```

    === "Java"

        ``` java
        float age = 30.5f;
        double distanceKm = 75.25;
        ```

### Boolean

Le boolean est un type de variable qui permet de stocker une valeur vraie ou fausse. Il est généralement utilisé pour les conditions et les boucles.

??? example

    === "TypeScript"

        ``` ts
        const estVrai: boolean = true;
        ```

    === "Python"

        ``` py
        est_vrai:bool = True
        ```

    === "C#"

        ``` cs
        bool estVrai = true;
        ```

    === "Java"

        ``` java  
        boolean estVrai = true;
        ```

### Tableau (Array)

Les tableaux sont des variables qui permettent de stocker plusieurs valeurs dans une seule variable. Chaque valeur est accessible par son index.

!!! warning "Attention"

    Les tableaux sont différents selon le langage de programmation. La nomenclature est variable selon le langage utilisé. Il est important de bien comprendre comment les tableaux fonctionnent dans le langage que vous utilisez.

!!! note

    Les tableaux dans la majorité des langage de programmation la première position des éléments à l'intérieur du tableau est de valeur **0**.

??? example

    Position des éléments selon les exemples.

    > - 0: pomme
    > - 1: banane
    > - 2: orange

    === "TypeScript"

        ``` ts
        const fruits: string[] = ["pomme", "banane", "orange"];
        ```

    === "Python"

        ``` py
        fruits:list[str] = ["pomme", "banane", "orange"]
        ```

    === "C#"

        ``` cs
        string[] fruits = new string[] { "pomme", "banane", "orange" };
        ```

    === "Java"

        ``` java
        String[] fruits = new String[] { "pomme", "banane", "orange" };
        ```

### Objet (Class)

Les objets sont des variables qui permettent de stocker plusieurs valeurs dans une seule variable. Chaque valeur est accessible par son nom. Il est généralement utilisé pour représenter des entités du monde réel ou des concepts abstraits.
Cela passe par la création d'une classe qui est un modèle pour créer des objets. Les objets sont des instances de classes.

??? example

    === "TypeScript"

        ``` ts
        type Personne {
            nom: string;
            age: number;
        }

        const personne1 : Personne = {
            nom: "Bob",
            age: 30
        };
        ```

    === "Python"

        ``` py
        class Personne:
            def __init__(self, nom: str, age: int):
                self.nom = nom
                self.age = age

        personne1 = Personne("Bob", 30)
        ```

    === "C#"

        ``` cs
        class Personne {
            public string Nom { get; set; }
            public int Age { get; set; }

            public Personne(string nom, int age) {
                Nom = nom;
                Age = age;
            }
        }
        Personne personne1 = new Personne("Bob", 30);
        ```

    === "Java"

        ``` java
        class Personne {
            private String nom;
            private int age;

            public Personne(String nom, int age) {
                this.nom = nom;
                this.age = age;
            }

            public String getNom() {
                return nom;
            }

            public int getAge() {
                return age;
            }
        }
        Personne personne1 = new Personne("Bob", 30);
        ```

## Nommage des variables

Le nommage des variables est important pour la lisibilité et la maintenabilité du code. Il est recommandé d'utiliser des noms explicites et significatifs qui reflètent le contenu ou la fonction de la variable.

!!! example "Bon exemple:"

    ``` ts
    const nom: string = "Bob";
    const age: number = 30;
    ```

!!! example "Mauvais exemple:"

    ``` ts
    const n: string = "Bob";
    const a: number = 30;
    ```

## Vidéos instructives

<iframe width="560" height="315" src="https://www.youtube.com/embed/ghCbURMWBD8?si=3O0qu1CpRnolFNF5" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<iframe width="560" height="315" src="https://www.youtube.com/embed/iGzM4OlgIuI?si=FzRbKMlvsBpPmHmq" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

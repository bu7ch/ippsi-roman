# Numéraux Romains

Bienvenue dans l'exercice Numéraux Romains sur la piste PHP d'Exercism.


## Introduction

Aujourd'hui, la plupart des gens dans le monde utilisent les chiffres arabes (0–9).
Mais si vous remontiez deux mille ans en arrière, vous constateriez que la plupart des Européens utilisaient plutôt les chiffres romains.

Pour écrire un chiffre romain, nous utilisons les lettres latines suivantes, chacune ayant une valeur :

| M    | D   | C   | L   | X   | V   | I   |
| ---- | --- | --- | --- | --- | --- | --- |
| 1000 | 500 | 100 | 50  | 10  | 5   | 1   |

Un chiffre romain est une séquence de ces lettres, et sa valeur est la somme des valeurs des lettres.
Par exemple, `XVIII` a la valeur 18 (`10 + 5 + 1 + 1 + 1 = 18`).

Il y a cependant une règle qui rend les choses plus délicates : **une même lettre ne peut pas être utilisée plus de trois fois de suite**.
Cela signifie que nous ne pouvons pas exprimer des nombres comme 4 avec le `IIII` qui semblerait naturel.
Au lieu de cela, pour ces nombres, nous utilisons une méthode de soustraction entre deux lettres.
Ainsi, nous pensons à `4` non pas comme `1 + 1 + 1 + 1` mais plutôt comme `5 - 1`.
Et, ce qui est un peu déroutant pour notre esprit moderne, nous écrivons le plus petit nombre en premier.
Ceci s'applique uniquement dans les cas suivants : 4 (`IV`), 9 (`IX`), 40 (`XL`), 90 (`XC`), 400 (`CD`) et 900 (`CM`).

L'ordre est important dans les chiffres romains !
Les lettres (et les composés spéciaux ci-dessus) doivent être classées par valeur décroissante de gauche à droite.

Voici quelques exemples :

```text
 105 => CV
---- => --
 100 => C
+  5 =>  V
```

```text
 106 => CVI
---- => --
 100 => C
+  5 =>  V
+  1 =>   I
```

```text
 104 => CIV
---- => ---
 100 => C
+  4 =>  IV
```

Et un dernier exemple plus complexe :

```text
 1996 => MCMXCVI
----- => -------
 1000 => M
+ 900 =>  CM
+  90 =>    XC
+   5 =>      V
+   1 =>       I
```

## Instructions

Votre tâche est de convertir un nombre de chiffres arabes en chiffres romains.

Pour cet exercice, nous nous intéressons uniquement aux chiffres romains traditionnels, dans lesquels le plus grand nombre est MMMCMXCIX (soit 3 999).

~~~~exercism/note
Il existe de nombreuses façons de convertir entre les chiffres arabes et romains.
Nous vous recommandons d'aborder d'abord une méthode naïve pour vous familiariser avec le concept des chiffres romains, puis de rechercher des méthodes plus efficaces.

Assurez-vous de regarder notre vidéo Deep Dive à la fin pour explorer les différentes approches que vous pouvez adopter !
~~~~

## Source

### Contribué par

- @arueckauer
- @dkinzer
- @Dog
- @kunicmarko20
- @kytrinyx
- @lafent
- @petemcfarlane
- @zembrowski

### Basé sur

Le Kata des Numéraux Romains - https://codingdojo.org/kata/RomanNumerals/
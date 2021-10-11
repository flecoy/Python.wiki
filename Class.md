# Introduction

Support : [Python 3](https://inforef.be/swi/download/apprendre_python3_5.pdf)  
Autres liens : [Python_Paris Diderot](https://python.sdv.univ-paris-diderot.fr/13_dictionnaires_tuples/)  
[Pierre Giraud](https://www.pierre-giraud.com/python-apprendre-programmer-cours/)

Practice : [CodeAcademy](https://www.codecademy.com/)  
[HackerRank](https://www.hackerrank.com/)  



Les vrais hackers cherchent à promouvoir dans leur domaine une certaine éthique, basée principalement sur l’émulation et le partage des connaissances2 . La plupart d’entre eux sont des perfectionnistes, qui veillent non seulement à ce que leurs constructions logiques soient efficaces, mais aussi à ce qu’elles soient élégantes, avec une structure parfaitement lisible et documentée

## Basics

### Language


* Interprété 

La traduction se fait en temps réel, lors de l’exécution. Dans ce cas, le langage est dit interprété et l’exécution du programme (script) nécessite la présence d’un interpréteur. L’un des avantages est qu’un même script peut être exécuté sur plusieurs plateformes différentes, en revanche la traduction (interprétation) du code à chaque exécution a un impact sur les performances.

* Compilé

La traduction se fait “une fois pour toutes”. Dans ce cas, on parle de langage compilé. Le code source du programme est traduit par un compilateur qui génère un fichier exécutable. Cela impose donc de compiler le programme pour chaque plateforme de destination.

* Semi-interprété 

Un langage semi-interprété est traité par un interprète. Mais au lieu de traduire complètement le code source à chaque exécution, celui-ci est préalablement traduit dans un langage intermédiaire (bytecode) proche du langage machine, permettant ainsi de préserver de bonnes performances.

* Haut Niveau
  * sera lisible par l’homme
  * sera facile à écrire et à compiler
  * utilise des compilateurs et des interpréteurs qui nécessitent un grand espace mémoire
  * facilite la recherche et la correction des erreurs
  * facilite le codage et la compilation (rapidité d'éxécution)

* Bas Niveau
  * lisible uniquement par la machine.
  * sera difficile à écrire et à compiler
  * est compact et nécéssite moins de mémoire
  * la recherche des erreurs est difficile
  * le codage et la compilation prennent beaucoup de temps

### Computation

* Interactive Mode
  * Exectuion du code via Python Shell 
  * Ouvrir un outil de commande (cmd) et éxécuter python
  * Primary Prompt = >>>
  * Secondary Prompt = ...
	* A utiliser dans le cas de conditions
  
```
P:\>python
Python 3.6.5 |Anaconda, Inc.| (default, Mar 29 2018, 13:32:41) [MSC v.1900 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>

```

```

P:\>python
Python 3.6.5 |Anaconda, Inc.| (default, Mar 29 2018, 13:32:41) [MSC v.1900 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> the_world_is_flat = True
>>> if the_world_is_flat:
...    print("Be careful not to fall off!")
...
Be careful not to fall off!
>>>

```

* Script Mode

## Les Variables


| Type          |                     Usage                     |
| :------------:| :-------------------------------------------: | 
| int           | utilisés pour stocker les entiers (integer)   |
| float         | utilisés pour stocker les réels (flottants)   |
| str           | utilisés pour une suite de caractères         |
| bool          | utilisés pour les booléens (True , False)     |



## Les Opérateurs de Comparaison

* Arithmétiques

| Opérateurs    |                    Description                   |
| :------------:| :----------------------------------------------: | 
| +             | Addition                                         |
| -             | Soustraction                                     |
| *             | Multiplication                                   |
| /             | Division                                         |
| %             | Modulo (résultat Division Euclidienne)           |
| **            | Puissance		          	           |
| //            | Division Entière (résultat Division Euclidienne) |

* Comparaisons

| Opérateurs    |                   Description                 |
| :------------:| :-------------------------------------------: | 
| ==            | Egal                                          |
| !=            | Différent de                                  |
| >             | Supérieur à                                   |
| <             | Inférieur à                                   |
| >=            | Supérieur ou égal à                           |
| <=            | Inférieur ou égal à                           |

* Sur chaîne de Caractères

| Opérateurs    |                   Description                 |
| :------------:| :-------------------------------------------: | 
| +             | Addition  (Concatenation)                     |
| *             | Multiplication (Répétition)                   |

* Affectations

| Opérateurs    |     Exemple     |     Equivalent à     |                                            Description                                            |
| :------------:| :-------------: |:-------------------: | :-----------------------------------------------------------------------------------------------: |
| =             | x = 1           | x = 1                | Affecte 1 à la variable x                                                                         |
| +=            | x += 1          | x = x + 1            | Ajoute 1 à la dernière valeur connue de x et affecte la nouvelle valeur (l’ancienne + 1) à x      |
| -=            | x -= 1          | x = x - 1            | Enlève 1 à la dernière valeur connue de x et affecte la nouvelle valeur à x                       |
| *=            | x *= 1          | x = x * 1            | Mutliplie par 2 la dernière valeur connue de x et affecte la nouvelle valeur à x                  |
| /=            | x /= 2          | x = x / 2            | Divise par 2 la dernière valeur connue de x et affecte la nouvelle valeur à x                     |
| %=            | x %= 2          | x = x % 2            | Calcule le reste de la division entière de x par 2 et affecte ce reste à x                        |
| //=           | x //= 2         | x = x // 2           | Calcule le résultat entier de la division de x par 2 et affecte ce résultat à x                   |
| **=           | x **= 4         | x = x ** 4           | Elève x à la puissance 4 et affecte la nouvelle valeur dans x                                     |

* Affectations Combinées

## Les Fonctions

Les fonctions permettent en effet de décomposer un programme complexe en une série de sous-programmes plus simples, lesquels peuvent à leur tour être décomposés en fragments plus petits, et ainsi de suite.


### Conventions

| Opérateurs    |                    Description                   |
| :------------:| :----------------------------------------------: | 
| #             | commentaire                                      |
| [ ]           | création d'une liste                             |
| { }           | création d'un dictionnaire                       |
| ( )           | création d'un tuple                              |

```python

type({})
<type 'dict'>
type([])
<type 'list'>
type({1, 2})
<type 'set'>
type({1: 2})
<type 'dict'>
type([1, 2])
<type 'list'>

```

* Les listes sont des collections d’éléments ordonnés et altérables qui peuvent contenir plusieurs fois la même valeur ;
* Les tuples sont des collections d’éléments ordonnés et immuables qui peuvent contenir plusieurs fois la même valeur ;
* Les dictionnaires sont des collection d’éléments non ordonnés mais indexés avec des clefs de notre choix et altérables qui n’acceptent pas de contenir plusieurs fois le même élément ;
* Les ensembles sont des collections d’éléments non ordonnées, non indexés et non modifiables qui n’acceptent pas de contenir plusieurs fois le même élément.

### Affichage

* La fonction `print()`
  * affiche l'argument qu'on lui passe entre parenthèses **et** un retour à ligne
  * `print(args, sep=" ",end="\n")`

* La fonction `end`
  * supprime le retour à ligne
  * permet un contrôle des print
  * `print(" xxxx " , end=" ")`



### Chaînes de Caractères

| Opérateurs    |                    Description                   |
| :------------:| :----------------------------------------------: | 
| \n            | saut de ligne                                    |
| \t            | tabulation                                       |
| \b            | « backspace »                                    |
| \a            | « bip »                                          |
| \\'            | « ' »                                            |
| \\"            | « " »                                            |
| \\\            | « \ »                                            |


* Pour déclarer une chaîne de caractères : 
   * `'...'` : guillemets simples
   * `"..."` : guillemets doubles

* Utilisation du caractère « \ » _(backslash)_
  * Il permet d’écrire sur plusieurs lignes une commande qui serait trop longue pour tenir sur une seule
  * À l’intérieur d’une chaîne de caractères, l’antislash permet d’insérer un certain nombre de codes spéciaux (sauts à la ligne, apostrophes, guillemets, etc.)  
  

### Listes

* Structure de données qui contient une série de valeurs
* Déclarées par une série de valeurs
  * Guillemets simples ou doubles si chaînes de caractères
* Encadrées par des `[ ]`

* On peut appeler les éléments d'une liste par leur numéro
  * ce numéro est un **index**
  * les index d'une liste _n_ commence à 0 et se termine à _n_-1

* Une liste peut être indéxée avec des nombres négatifs
  * les nombres négatifs reviennent à compter à partir de la fin 

#### Fonctions associées aux listes

* `len()`
  * connaître la longueur d'une liste

* `range()`
  * génère des nombres entiers compris dans un internvalle
  * `range([début,] fin[, pas])`

* `list()`
  * permet d'obtenir une liste de nombre entier (fonctionne avec la fonction `range()`)



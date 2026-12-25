# Anti-De4dot

Anti-De4dot rend les programmes .NET plus difficiles à traiter avec le désobfuscateur de4dot. Il ajoute des définitions de types aux noms aléatoires à une copie du programme, à l'aide de la bibliothèque dnlib. Il n'est pas infaillible : combinez-le avec d'autres mesures de protection.

## Traduction

| 🇺🇸                 | 🇨🇳                                 | 🇹🇼                                    | 🇮🇳                  | 🇫🇷                      | 🇦🇪                  | 🇩🇪                     | 🇯🇵                     | 🇪🇸                     |
| -------------------- | ------------------------------------ | --------------------------------------- | --------------------- | ------------------------- | --------------------- | ------------------------ | ------------------------ | ------------------------ |
| [Anglais](README.md) | [Chinois simplifié](README.zh-CN.md) | [Chinois traditionnel](README.zh-TW.md) | [hindi](README.hi.md) | [Française](README.fr.md) | [arabe](README.ar.md) | [Allemand](README.de.md) | [japonais](README.ja.md) | [Espagnol](README.es.md) |

## Captures d'écran

![6874](https://github.com/fl2on/Anti-De4dot/assets/69091361/0a750eb0-44e3-4d15-a799-16382325b8e8)

## Caractéristiques

-   Vous pouvez supprimer l'application ou écrire le chemin d'accès au fichier.
-   Génération aléatoire de noms de types : le code utilise une instance de la classe "RandomNumberGenerator" pour générer un tableau d'octets aléatoires utilisés pour créer des noms de types uniques.
-   Utilisation de blocs « using » : Le code utilise des blocs « using » pour garantir que les objets sont correctement nettoyés après utilisation et pour libérer des ressources telles que la mémoire utilisée par l'instance « RandomNumberGenerator ».

## Exécution de tests

Pour exécuter des tests

```text
  Just open it or drop the application.
```

## Usage éducatif

Ce projet est publié pour apprendre. Utilisez-le uniquement sur des programmes, comptes, réseaux et services qui vous appartiennent ou que vous avez l'autorisation de tester, et respectez leurs conditions et la loi qui s'applique à vous. Cet avis explique l'usage prévu et ne modifie pas la licence.

## Licence

[AVEC](https://choosealicense.com/licenses/mit/)

## Auteurs

-   [@fl2on](https://www.github.com/fl2on)

## Soutien

[![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/nova355killer)  
[![Ko-Fi](https://img.shields.io/badge/kofi-00457C?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/nova355)

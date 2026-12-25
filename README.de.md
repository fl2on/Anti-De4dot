# Anti-De4dot

Anti-De4dot erschwert es, .NET-Programme mit dem Deobfuskator de4dot zu verarbeiten. Es fügt einer Kopie des Programms Typdefinitionen mit zufälligen Namen hinzu und nutzt dafür die Bibliothek dnlib. Es ist nicht unfehlbar und sollte mit anderen Schutzmaßnahmen kombiniert werden.

## Übersetzung

| 🇺🇸                  | 🇨🇳                                        | 🇹🇼                                         | 🇮🇳                  | 🇫🇷                        | 🇦🇪                   | 🇩🇪                    | 🇯🇵                      | 🇪🇸                     |
| --------------------- | ------------------------------------------- | -------------------------------------------- | --------------------- | --------------------------- | ---------------------- | ----------------------- | ------------------------- | ------------------------ |
| [Englisch](README.md) | [Vereinfachtes Chinesisch](README.zh-CN.md) | [Traditionelles Chinesisch](README.zh-TW.md) | [Hindi](README.hi.md) | [Französisch](README.fr.md) | [Araber](README.ar.md) | [Deutsch](README.de.md) | [japanisch](README.ja.md) | [Spanisch](README.es.md) |

## Screenshots

![6874](https://github.com/fl2on/Anti-De4dot/assets/69091361/0a750eb0-44e3-4d15-a799-16382325b8e8)

## Merkmale

-   Sie können die Anwendung löschen oder den Pfad zur Datei schreiben.
-   Zufällige Generierung von Typnamen: Der Code verwendet eine Instanz der Klasse „RandomNumberGenerator“, um ein Array zufälliger Bytes zu generieren, die zur Erstellung eindeutiger Typnamen verwendet werden.
-   Verwendung von „using“-Blöcken: Der Code verwendet „using“-Blöcke, um sicherzustellen, dass Objekte nach der Verwendung ordnungsgemäß bereinigt werden und um Ressourcen wie den von der „RandomNumberGenerator“-Instanz verwendeten Speicher freizugeben.

## Ausführen von Tests

Um Tests durchzuführen

```text
  Just open it or drop the application.
```

## Nutzung zu Lernzwecken

Dieses Projekt wird zum Lernen veröffentlicht. Verwende es nur für Programme, Konten, Netzwerke und Dienste, die dir gehören oder die du testen darfst, und halte dich an deren Bedingungen und das für dich geltende Recht. Dieser Hinweis erklärt den vorgesehenen Zweck und ändert die Lizenz nicht.

## Lizenz

[MIT](https://choosealicense.com/licenses/mit/)

## Autoren

-   [@fl2on](https://www.github.com/fl2on)

## Unterstützung

 [![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/nova355killer)  
[![Ko-Fi](https://img.shields.io/badge/kofi-00457C?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/nova355)

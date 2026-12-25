# Anti-De4dot

Anti-De4dot makes .NET programs harder to process with the de4dot deobfuscator. It adds type definitions with random names to a copy of the program, and it uses the dnlib library to do it. It is not foolproof, so combine it with other protection measures.

## Translation
| 🇺🇸 | 🇨🇳 | 🇹🇼 | 🇮🇳 | 🇫🇷 | 🇦🇪 | 🇩🇪 | 🇯🇵 | 🇪🇸 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [English](README.md) | [简体中文](README.zh-CN.md) | [繁体中文](README.zh-TW.md) | [हिंदी](README.hi.md) | [Française](README.fr.md) | [عربى](README.ar.md) | [Deutsch](README.de.md) | [日本語](README.ja.md) | [Español](README.es.md) |

## Screenshots

![6874](https://github.com/fl2on/Anti-De4dot/assets/69091361/0a750eb0-44e3-4d15-a799-16382325b8e8)

## Features

- You can drop the application or write the path to the file.
- Random generation of type names: The code uses an instance of the 	"RandomNumberGenerator" class to generate an array of random bytes that are used to create unique type names.
- Use of "using" blocks: The code uses "using" blocks to ensure that objects are properly cleaned up after use and to free resources such as memory used by the "RandomNumberGenerator" instance.

## Running Tests

To run tests

```text
  Just open it or drop the application.
```


## Educational use

This project is published for learning. Use it only on programs, accounts, networks and services that are yours or that you have permission to test, and follow their terms and the law that applies to you. This notice explains the intended use and does not change the licence.

## License

[MIT](https://choosealicense.com/licenses/mit/)


## Authors

- [@fl2on](https://www.github.com/fl2on)


## Support

 [![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/nova355killer)   
 [![Ko-Fi](https://img.shields.io/badge/kofi-00457C?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/nova355)

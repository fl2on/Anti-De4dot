# Anti-De4dot

Anti-De4dot hace que los programas .NET sean más difíciles de procesar con el desofuscador de4dot. Añade definiciones de tipos con nombres aleatorios a una copia del programa y usa para ello la biblioteca dnlib. No es infalible, así que combínalo con otras medidas de protección.

## Traducción

| 🇺🇸                | 🇨🇳                                  | 🇹🇼                                 | 🇮🇳                  | 🇫🇷                    | 🇦🇪                  | 🇩🇪                   | 🇯🇵                    | 🇪🇸                    |
| ------------------- | ------------------------------------- | ------------------------------------ | --------------------- | ----------------------- | --------------------- | ---------------------- | ----------------------- | ----------------------- |
| [Inglés](README.md) | [Chino simplificado](README.zh-CN.md) | [chino tradicional](README.zh-TW.md) | [hindi](README.hi.md) | [Francés](README.fr.md) | [árabe](README.ar.md) | [Alemán](README.de.md) | [japonés](README.ja.md) | [Español](README.es.md) |

## Capturas de pantalla

![6874](https://github.com/fl2on/Anti-De4dot/assets/69091361/0a750eb0-44e3-4d15-a799-16382325b8e8)

## Características

-   Puede soltar la aplicación o escribir la ruta al archivo.
-   Generación aleatoria de nombres de tipos: el código utiliza una instancia de la clase "RandomNumberGenerator" para generar una matriz de bytes aleatorios que se utilizan para crear nombres de tipos únicos.
-   Uso de bloques "using": el código utiliza bloques "using" para garantizar que los objetos se limpien adecuadamente después de su uso y para liberar recursos como la memoria utilizada por la instancia "RandomNumberGenerator".

## Ejecución de pruebas

Para ejecutar pruebas

```text
  Just open it or drop the application.
```

## Uso educativo

Este proyecto se publica para aprender. Úsalo solo en programas, cuentas, redes y servicios que sean tuyos o que tengas permiso para probar, y respeta sus condiciones y la ley que te corresponda. Este aviso explica el uso previsto y no cambia la licencia.

## Licencia

[CON](https://choosealicense.com/licenses/mit/)

## Autores

-   [@fl2on](https://www.github.com/fl2on)

## Apoyo

[![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/nova355killer)  
[![Ko-Fi](https://img.shields.io/badge/kofi-00457C?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/nova355)

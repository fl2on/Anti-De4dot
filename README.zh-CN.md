# 抗De4dot

Anti-De4dot 使 .NET 程序更难被反混淆工具 de4dot 处理。它使用 dnlib 库，在程序的副本中添加带有随机名称的类型定义。它并非万无一失，请与其他保护措施结合使用。

## 翻译

| 🇺🇸            | 🇨🇳                    | 🇹🇼                    | 🇮🇳                | 🇫🇷               | 🇦🇪                | 🇩🇪               | 🇯🇵                | 🇪🇸                 |
| --------------- | ----------------------- | ----------------------- | ------------------- | ------------------ | ------------------- | ------------------ | ------------------- | -------------------- |
| [英语](README.md) | [简体中文](README.zh-CN.md) | [繁体中文](README.zh-TW.md) | [印地语](README.hi.md) | [法语](README.fr.md) | [阿拉伯](README.ar.md) | [德语](README.de.md) | [日本人](README.ja.md) | [西班牙语](README.es.md) |

## 截图

![6874](https://github.com/fl2on/Anti-De4dot/assets/69091361/0a750eb0-44e3-4d15-a799-16382325b8e8)

## 特征

-   您可以删除应用程序或写入文件的路径。
-   类型名称的随机生成：代码使用“RandomNumberGenerator”类的实例来生成用于创建唯一类型名称的随机字节数组。
-   使用“using”块：代码使用“using”块来确保对象在使用后得到正确清理，并释放资源，例如“RandomNumberGenerator”实例使用的内存。

## 运行测试

运行测试

```text
  Just open it or drop the application.
```

## 教育用途

本项目为学习目的而发布。请仅用于属于你自己或你已获准测试的程序、账户、网络和服务，并遵守其条款以及适用于你的法律。本声明说明预期用途，不改变许可证。

## 执照

[和](https://choosealicense.com/licenses/mit/)

## 作者

-   [@fl2on](https://www.github.com/fl2on)

## 支持

[![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/nova355killer)  
[![Ko-Fi](https://img.shields.io/badge/kofi-00457C?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/nova355)

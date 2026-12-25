# 抗De4dot

Anti-De4dot 使 .NET 程式更難被反混淆工具 de4dot 處理。它使用 dnlib 函式庫，在程式的副本中加入帶有隨機名稱的型別定義。它並非萬無一失，請與其他保護措施結合使用。

## Translation

| 🇺🇸            | 🇨🇳                    | 🇹🇼                    | 🇮🇳                | 🇫🇷               | 🇦🇪                | 🇩🇪               | 🇯🇵                | 🇪🇸                 |
| --------------- | ----------------------- | ----------------------- | ------------------- | ------------------ | ------------------- | ------------------ | ------------------- | -------------------- |
| [英語](README.md) | [簡體中文](README.zh-CN.md) | [繁体中文](README.zh-TW.md) | [印地語](README.hi.md) | [法語](README.fr.md) | [阿拉伯](README.ar.md) | [德文](README.de.md) | [日本人](README.ja.md) | [西班牙語](README.es.md) |

## 截圖

![6874](https://github.com/fl2on/Anti-De4dot/assets/69091361/0a750eb0-44e3-4d15-a799-16382325b8e8)

## 特徵

-   您可以刪除應用程式或寫入檔案的路徑。
-   類型名稱的隨機產生：程式碼使用「RandomNumberGenerator」類別的實例來產生用於建立唯一類型名稱的隨機位元組數組。
-   使用「using」區塊：程式碼使用「using」區塊來確保物件在使用後得到正確清理，並釋放資源，例如「RandomNumberGenerator」實例使用的記憶體。

## 運行測試

運行測試

```text
  Just open it or drop the application.
```

## 教育用途

本專案為學習目的而發布。請僅用於屬於你自己或你已獲准測試的程式、帳戶、網路和服務，並遵守其條款以及適用於你的法律。本聲明說明預期用途，不改變授權條款。

## 執照

[和](https://choosealicense.com/licenses/mit/)

## 作者

-   [@fl2on](https://www.github.com/fl2on)

## 支援

[![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/nova355killer)  
[![Ko-Fi](https://img.shields.io/badge/kofi-00457C?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/nova355)

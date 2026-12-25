# アンチDe4dot

Anti-De4dot は、.NET プログラムを難読化解除ツール de4dot で処理しにくくします。dnlib ライブラリを使い、プログラムのコピーにランダムな名前の型定義を追加します。万全ではないため、他の保護対策と組み合わせてください。

## 翻訳

| 🇺🇸            | 🇨🇳                      | 🇹🇼                    | 🇮🇳                   | 🇫🇷                  | 🇦🇪                | 🇩🇪                 | 🇯🇵                | 🇪🇸                  |
| --------------- | ------------------------- | ----------------------- | ---------------------- | --------------------- | ------------------- | -------------------- | ------------------- | --------------------- |
| [英語](README.md) | [簡体字中国語](README.zh-CN.md) | [繁体中文](README.zh-TW.md) | [ヒンディー語](README.hi.md) | [フランス語](README.fr.md) | [アラブ](README.ar.md) | [ドイツ語](README.de.md) | [日本語](README.ja.md) | [スペイン語](README.es.md) |

## スクリーンショット

![6874](https://github.com/fl2on/Anti-De4dot/assets/69091361/0a750eb0-44e3-4d15-a799-16382325b8e8)

## 特徴

-   アプリケーションをドロップするか、ファイルへのパスを書き込むことができます。
-   型名のランダム生成: コードは、「RandomNumberGenerator」クラスのインスタンスを使用して、一意の型名の作成に使用されるランダムなバイトの配列を生成します。
-   "using" ブロックの使用: コードは、"using" ブロックを使用して、オブジェクトが使用後に適切にクリーンアップされることを保証し、「RandomNumberGenerator」インスタンスによって使用されるメモリなどのリソースを解放します。

## テストの実行

テストを実行するには

```text
  Just open it or drop the application.
```

## 教育目的での利用

このプロジェクトは学習のために公開しています。自分のもの、またはテストの許可を得たプログラム、アカウント、ネットワーク、サービスにだけ使用し、それぞれの利用規約と適用される法律を守ってください。この注意書きは想定する用途の説明であり、ライセンスを変更するものではありません。

## ライセンス

[と](https://choosealicense.com/licenses/mit/)

## 著者

-   [@fl2on](https://www.github.com/fl2on)

## サポート

[![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/nova355killer)  
[![Ko-Fi](https://img.shields.io/badge/kofi-00457C?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/nova355)

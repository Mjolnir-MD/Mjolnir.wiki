[English][1]

# 入力ファイルの文法

チュートリアルを始める前に、Mjolnirが受け取る入力ファイルの文法についてお話しておきます。

Mjolnirの入力ファイルは独自の形式ではありません。TOMLという設定ファイル記述用言語を採用しています。いくつかのプロジェクトに既に採用されており、多くのフィードバックと共に成長してきました。
TOMLは、言語仕様をシンプルに小さくまとめ、人間にとっても読みやすい設定ファイルを書けるようにすることを目標に設計されています。

以下にそのレポジトリがあります。READMEで文法が詳しく記述されているので、詳しく知りたい方は参照して下さい。

* https://github.com/toml-lang/toml

おおまかに説明しておくと、例えばTOMLのファイルは以下のようになります。

```toml
[fruits] # this is a comment.
number = 3
what   = ["apple", "banana", "peach"]
```

最初の`[fruits]`がテーブル名で、その下にある`foo = bar`が変数の名前とその値を決めています。

TOMLファイルは全体が名前と値を結びつけるテーブルとして構成されています。そしてその値には以下の型が存在します。

| 型 | 例 |
|:---|:---|
| 文字列 （Unicode）  | `"foobar"` |
| 整数 （符号あり64bit） | `-100_000` |
| 浮動小数点数 （倍精度、IEEE754に従う） | `3.142_592_653_589`|
| 真偽値 | `true`または`false`      |
| 日時   | `1979-05-27 07:32:00Z` |
| 配列   | `[1, 2, 3, 4, 5]` |
| テーブル | `{num = 42, pi = 3.14, name = "foo"}`（1行で書く場合） |

そう、テーブルも一つの型です。これはどういうことかというと、テーブルの中でテーブルを定義することも、テーブルの配列を作ることもできるということです。

```toml
[[sweets]] # [[...]]はテーブルの配列を意味します。
name   = "cookie"
number = 12

[[sweets]] # なので同じ名前のテーブルが複数あって構いません。
name   = "cake"
number = 1

[[foods.fishes]] # foodsというテーブルのfishesという要素がテーブルの配列であることを意味します。
name   = "tuna"
type   = "canned"
number = 3

[[foods.fishes]] # そういうことですね。
name   = "cod"
type   = "dried"
number = 1
```

短いテーブルは1行で書くこともできて、その場合以下のようになります。上の例だとこちらの方がわかりやすいかもしれません。

```toml
[foods]
fishes = [
{name = "tuna", type = "canned", number = 3},
{name = "cod",  type = "dried",  number = 1}, # 最後にコンマがついていても構いません。自動出力のとき便利です。
]
```

TOMLのよりしっかりした解説は[TOMLのレポジトリ](https://github.com/toml-lang/toml)に譲るとして、チュートリアルを始めることにしましょう。




[1]:https://github.com/ToruNiina/Mjolnir/wiki/Tutorial-(EN)
[English][1]

Mjolnirは、C++11で書かれた**分子シミュレーション**用パッケージです。

Mjolnirは _普通でない_ 分子シミュレーションを実行することを念頭に置いています。そのため、広く使われているとは言い難い、時にはユーザー独自の分子力場・相互作用を素早く実装し、簡単に動かすことができるように全体がデザインされています。同時に、それによって速度を下げることのないようにも注意して設計されています。

ここでは、その[設計思想][2]、ソフトウェアとしての[使い方][3]、新たな[力場の追加方法][4]を紹介します。

[1]:https://github.com/ToruNiina/Mjolnir/wiki/Home-(EN)
[2]:https://github.com/ToruNiina/Mjolnir/wiki/Mjolnir-Design
[3]:https://github.com/ToruNiina/Mjolnir/wiki/Tutorial
[4]:https://github.com/ToruNiina/Mjolnir/wiki/Developers-Guide
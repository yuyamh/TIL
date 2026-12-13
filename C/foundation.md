## メモ

2周目で覚えられなかったことを、後でまた見返せるようにここに記載していく。

参考
https://kumikomi-career.com/c-variables-operators/

- 小数の出力方法
%f / %.1f
printf("%c", 'A'); → A

- .（ピリオド）：このあとに「小数点以下の桁数」を指定する合図
- 1：小数点以下を 1桁 に制限する（例： 3.14 なら 3.1 に丸められる。小数点以下が切り捨て・四捨五入されて表示）。
- f：float / double（小数・浮動小数点数） を表示するフォーマット指定子

- 文字の出力方法<br>
%c　1文字（char）<br>
printf("%c", 'A'); → A

- キーボードから整数を読む関数
scanf("%d", &変数);<br>
（%dの箇所は適宜変える）<br>
変数名の前の&は変数の場所（アドレス）を渡す印。<br>


- data.lengthみたいな、データのサイズを表す書き方<br>
sizeof 演算子で計算する

```
int data[5] = {10, 20, 30, 40, 50};

// 配列全体のサイズ(20バイト) ÷ 1要素のサイズ(4バイト) = 5
int length = sizeof(data) / sizeof(data[0]);

for (int i = 0; i < length; i++) {
    printf("%d ", data[i]);
}
```

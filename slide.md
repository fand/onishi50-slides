<!-- layout: center -->
<!-- figlet: roman -->

# Byte
# Beat 
# in Rust

onishi50 新春LT大会

---

<!-- layout: center -->
<!-- image_max_width: 15% -->

# こんにちはamagiです

![](./amagi.png)

2013年 はてなインターンで id:onishi さんに初遭遇

---

# インターン生LT大会

![](./intern.png)

---

<!-- layout: center -->
<!-- figlet -->

# Bytebeat...?

---

# bytebeat

`main(){ for(;;t++) putchar(t*t>>7) }` を/dev/dsp等に向けて実行すると音がでる

- 元々はCで書かれていたが、その後JSでエディターが作成され、コミュニティが発展

![](./html5bytebeat.png)

---

# 基本

- `t`: ノコギリ波
- `t&32`: 矩形波
- `Math.random()`: ホワイトノイズ

# テク

- `sin(t * "ABC".charCodeAt(i))`: メロディ

だんだん構築的になってくる


---
<!-- layout: center -->

![](./viznut.png)
頑張れば曲が作れる

---

# 『本当に』頑張れば曲が作れる、けど……

手軽に演奏できるツールがほしいな〜
→ と思い続け、13年……

---

<!-- layout: center -->

# Clawd君 < デキタヨ

---

# 構成

- Ratatui (Rust向けTUIフレームワーク) でUI構築
- cpalで音声出力
- JSサブセットのパーサーをつくり、audio callbackで実行
- 現状そこまで重かったりはしない

---

# 一応Webでも動く……？

- Ratzillaを使うとRatatuiアプリをDOM/Canvas/WebGL2で動かせる
  - フォントの扱いが面倒
- 重い？
  - ASTを毎サンプルevalしている
  - ASTをJSに変換して実行したら速くなりそう


---

# まとめ

特になし
役に立たないツール楽しいね
Thx!

# 第12章 ユニットテスト：動くことがわかる
## 12.1 ラスベガスへようこそ！

## 12.2 はじめてのユニットテスト

# 第13章 リファクタリング：技術的負債の返済
## 13.1 どうしてこうなった

## 13.2 技術的負債

## 13.3 リファクタリングで技術的負債を返済する

# 第14章 テスト駆動開発
## 14.1 テストを先に書く

## 14.2 テストを使って複雑さに立ち向かう

# 第15章 継続的インテグレーション：リリースに備える
## 15.1 ショータイム

## 15.2 リリースに備える文化

## 15.3 継続的インテグレーションとは

## 15.4 どうすればうまくいくのか？

## 15.5 チェックイン手順を習慣づける
###p280 この図は大事な手順が足りない。1の最新のコードを取得したら、テストがオールグリーンであることを次に確かめなければならない。そうでないと、以後の変更によってテストが落ちたのかどうかがわからなくなる。 -- @HIROCAST

こういうことやる人はプログラマと名乗らないで欲しい。具体的な例（あるある -- @HIROCAST

* 手元でテスト通るの確認しないでpushしてくる
* ビルド、テストが落ちた状態で帰宅する
* ビルド、テストが落ちてるのに修正せずに他のコードをコミットする
* テストが遅いからコメントアウトする。だったら、早くしろよ。
* テストが通らないからコメントアウト（削除）する。もうプログラマ辞めた方が良いですよ。

## 15.6 ビルドを自動化する
###いくつか具体的に書いておく -- @HIROCAST

* 代表的なビルドエージェントは [Jenkins](http://jenkins-ci.org/) 大抵の環境、大抵の言語、大抵のことはできる
* リポジトリ(git,svn)を監視して変更があればビルドして、メール、IRC、Skype、Growlで通知
* デプロイの自動化は [capistrano](https://github.com/capistrano/capistrano/wiki) が王道 大抵の環境に適応できる
* push → ビルド（テスト）→ オールグリーン → Capistranoでステージングへデプロイ を自動化すれば非エンジニアがいつでも確認できてフィードバックしてもらえる

## 15.7 作業単位を小さくする
###p285 これらの4つ(ユニットテスト、リファクタリング、テスト駆動開発、継続的インテグレーション)を実践することなしにアジャイル開発を成功させることはかなり難しい。本当に難しい。難しい。難しい。 -- @HIROCAST

## 15.8 この先どこへ向かえばいいのか？
###P286 **誰かにアジャイル開発をおしつけるのはだめだ。何をするべきか口で言うだけじゃいけない。具体的に行動して、君が模範を示すんだ。** -- @HIROCAST

# 付録A アジャイルソフトウェア開発の原則
##A.1アジャイルソフトウェア開発宣言

##A.2 アジャイルソフトウェア開発の12の原則

# 付録B オンラインリソース

# 付録C 参考資料

# 監訳者あとがき
<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/B001G90OVY/ref=nosim?ie=UTF8" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51dZFDPoSNL._SL500_SS120_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/B001G90OVY/ref=nosim?ie=UTF8" target="_blank">カンフー・パンダ スペシャル・エディション [DVD] </a></div><div>ジャック・ブラック￥ 980 <img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-4-0.gif"></div></td></tr></table>
<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/B001G90OZK/ref=nosim?ie=UTF8" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51E%2BReJ8lxL._SL500_SS120_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/B001G90OZK/ref=nosim?ie=UTF8" target="_blank">カンフー・パンダ [Blu-ray] </a></div><div>ジャック・ブラック￥ 1,200 <img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-4-5.gif"></div></td></tr></table>

p306 **師を仰ぎ、師を追いかけ、師に歩調を合わせ、師の意図を組み、そして自らが師になるのだ** -- @HIROCAST
# KPT
## Keep

## Problem

## Try
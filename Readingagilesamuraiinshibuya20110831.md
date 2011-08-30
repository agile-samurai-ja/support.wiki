# 第10章 アジャイルな意思疎通の作戦
## 10.1 イテレーションでやるべき4つのこと
## 10.2 ストーリー計画ミーティング
### [感想] norry_gogo
事前のJIT分析の結果等を元にし、このイテレーションで最適な成果を出せる様に着手前の相談・確認、という感覚かな

## 10.3 ショーケース
### [感想] norry_gogo
実際に本物の完成品を使ってもらうっていうのは色々な情報を引き出せそうですね

## 10.4 イテレーション計画ミーティング
### [感想] norry_gogo
次のイテレーションについてもそうだけど、全体の進捗の定期的な共有にも適したタイミングという事ですね

### [質問] norry_gogo
JIT分析に相当する作業がこのミーティングの後に生じると思うのですが、どのようなタイミングで始めますか？特に、短いタイムボックスで運用しているチーム。コーディング中は「今」に集中した方が良いだろうし

## 10.5 ミニふりかえり
### [感想] norry_gogo
成長のチャンスの場ですね、「うまくやれたこと」は誰かにとっての「どうすればもっとうまくやれるか？」の答えかも

## 10.6 デイリースタンドアップ
### とても参考になるサイト by HIROCASTER
[朝会のパターン：立ってるだけじゃないよ](http://capsctrl.que.jp/kdmsnr/wiki/bliki/?ItsNotJustStandingUp)

* とても参考になりました

## 10.7 自分たちに合った手段を選ぼう
### [質問] norry_gogo
「JIT分析」→「ストーリー計画ミーティング」→「ショーケース」→「イテレーション計画ミーティング」→「ミニふりかえり」という流れが一般的なのでしょうか？

### [感想] norry_gogo
「価値につながらないものが何かあったら、やめてしまおう」この考え方、好きです。逆によりチームにマッチしたアイディアがあればやってみれば、一般的なプラクティスに拘らずにやれば良いと

## マスター・センセイと熱心な弟子

# 第11章 現場の状況を目に見えるようにする
## 11.1 これは……荒れる!
## 11.2 張りものの作り方
## 11.3 チームの意思を明確にする
## 11.4 プロジェクトで使う言葉を共有する
## 11.5 バグを監視する
## マスター・センセイと熱心な弟子

***
これ以降は次回以降に実施予定ですが、忘れないためにも書きたいことがある人は事前に書いておいてください。


# 第12章

# 第13章

# 第14章

# 第15章

p280 この図は大事な手順が足りない。1の最新のコードを取得したら、テストがオールグリーンであることを次に確かめなければならない。そうでないと、以後の変更によってテストが落ちたのかどうかがわからなくなる。 -- @HIROCAST

こういうことやる人はプログラマと名乗らないで欲しい。具体的な例（あるある -- @HIROCAST

* 手元でテスト通るの確認しないでpushしてくる
* ビルド、テストが落ちた状態で帰宅する
* ビルド、テストが落ちてるのに修正せずに他のコードをコミットする
* テストが遅いからコメントアウトする。だったら、早くしろよ。
* テストが通らないからコメントアウト（削除）する。もうプログラマ辞めた方が良いですよ。

## 15.6 ビルドを自動化する

いくつか具体的に書いておく -- @HIROCAST

* 代表的なビルドエージェントは [Jenkins](http://jenkins-ci.org/) 大抵の環境、大抵の言語、大抵のことはできる
* リポジトリ(git,svn)を監視して変更があればビルドして、メール、IRC、Skype、Growlで通知
* デプロイの自動化は [capistrano](https://github.com/capistrano/capistrano/wiki) が王道 大抵の環境に適応できる
* push → ビルド（テスト）→ オールグリーン → Capistranoでステージングへデプロイ を自動化すれば非エンジニアがいつでも確認できてフィードバックしてもらえる

p285 これらの4つ(ユニットテスト、リファクタリング、テスト駆動開発、継続的インテグレーション)を実践することなしにアジャイル開発を成功させることはかなり難しい。本当に難しい。難しい。難しい。 -- @HIROCAST

P286 **誰かにアジャイル開発をおしつけるのはだめだ。何をするべきか口で言うだけじゃいけない。具体的に行動して、君が模範を示すんだ。** -- @HIROCAST

# 監訳者あとがき
<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/B001G90OVY/ref=nosim?ie=UTF8" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51dZFDPoSNL._SL500_SS120_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/B001G90OVY/ref=nosim?ie=UTF8" target="_blank">カンフー・パンダ スペシャル・エディション [DVD] </a></div><div>ジャック・ブラック￥ 980 <img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-4-0.gif"></div></td></tr></table>
<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/B001G90OZK/ref=nosim?ie=UTF8" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51E%2BReJ8lxL._SL500_SS120_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/B001G90OZK/ref=nosim?ie=UTF8" target="_blank">カンフー・パンダ [Blu-ray] </a></div><div>ジャック・ブラック￥ 1,200 <img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-4-5.gif"></div></td></tr></table>

p306 **師を仰ぎ、師を追いかけ、師に歩調を合わせ、師の意図を組み、そして自らが師になるのだ** -- @HIROCAST
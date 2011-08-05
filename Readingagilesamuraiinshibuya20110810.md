## 第3回アジャイルサムライ読書会 渋谷道場 #agilesamurai
* 読書会終了後に有志で飲み会があると思います。(前回からの繰越金2,300円）前回は一人2,600円でした。
* どんどんWikiになんでも書いてください。**（まずいことがあれば消しますので）**

# 第6章 ユーザーストーリーを集める

## 6.2 そこでユーザストーリーですよ

### [感想] norry_gogo
ユーザストーリーをあまり大きくないインデックスカードに書いて詳細を詰め込まない様にするのは、早期の段階で詳細な検討をするコストが将来の過程で無駄になるかもしれないという可能性を避けられる、必要になったときにFace to Faceで詳細確認すればよいと

## 6.3 良く書けているユーザーストーリーとは

### [Point]「できるだけ、エンドツーエンドの切り口になったフィーチャ単位にすることを心がけてみよう。」(p.109)

### [疑問] p112 要件定義書と仕様書の悪い部分だけを取り上げてないか？ユーザーストーリーよりも良い部分はないだろうか？

## 6.4 ストーリー収集ワークショップを開催しよう

### [Point]「どうするのかが最も効率的な情報共有の手段なのかを常に意識することが大切なのだ。」p.122
複雑な条件分岐ケースなどは、一覧表などにしてもらった方が効率的なことがあります。

### [感想]norry_gogo
そういえばですが、熱心な弟子が最後に「自分でもよく考えてみます」と締めくくる事が多いけど、そういう姿勢が大事なんだなと感じる

### [質問] tyabe
お客さんとユーザーストーリーを共有されている方は、どのように共有されていますか？

### [疑問] shio1997
P122でマスターは、アジャイルは文書を作ることを目的としない最後の手段だと仰っていますが、
最終的には仕様書などを作る場合があるということでしょうか。
　＊数年経過して、主な開発メンバーが居なくなり、機能追加する必要が発生した場合文書がないと困ると思います。

### [質問] fukumori
p.122 「モレなくダブリなくストーリーを集められているだろうか？」という確認はこの時点ではどの程度重要なのだろうか。「次のイテレーションでカバーできるからOK」？それとも「この時点でしっかり押さえておいたほうがよい」？



# 第7章

# 第8章

# KPT

## Keep

## Problem

## Try

***
これ以降は次回以降に実施予定ですが、忘れないためにも書きたいことがある人は事前に書いておいてください。

# 第9章

# 第10章

# 第11章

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
* デプロイの自動化は [Home - GitHub](https://github.com/capistrano/capistrano/wiki) が王道 大抵の環境に適応できる
* push → ビルド（テスト）→ オールグリーン → Capistranoでステージングへデプロイ を自動化すれば非エンジニアがいつでも確認できてフィードバックしてもらえる

p285 これらの4つ(ユニットテスト、リファクタリング、テスト駆動開発、継続的インテグレーション)を実践することなしにアジャイル開発を成功させることはかなり難しい。本当に難しい。難しい。難しい。 -- @HIROCAST

P286 **誰かにアジャイル開発をおしつけるのはだめだ。何をするべきか口で言うだけじゃいけない。具体的に行動して、君が模範を示すんだ。** -- @HIROCAST

# 監訳者あとがき
<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/B001G90OVY/ref=nosim?ie=UTF8&amp;tag=hirocaster-22" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51dZFDPoSNL._SL500_SS120_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/B001G90OVY/ref=nosim?ie=UTF8&amp;tag=hirocaster-22" target="_blank">カンフー・パンダ スペシャル・エディション [DVD] </a></div><div>ジャック・ブラック￥ 980 <img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-4-0.gif"></div></td></tr></table>
<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/B001G90OZK/ref=nosim?ie=UTF8&amp;tag=hirocaster-22" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51E%2BReJ8lxL._SL500_SS120_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/B001G90OZK/ref=nosim?ie=UTF8&amp;tag=hirocaster-22" target="_blank">カンフー・パンダ [Blu-ray] </a></div><div>ジャック・ブラック￥ 1,200 <img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-4-5.gif"></div></td></tr></table>

p306 **師を仰ぎ、師を追いかけ、師に歩調を合わせ、師の意図を組み、そして自らが師になるのだ** -- @HIROCAST
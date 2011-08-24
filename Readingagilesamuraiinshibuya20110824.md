# 第8章 アジャイルな計画づくり：現実と向き合う

### [感想] fukumori
この章はずしんと来ました。「もうね、これは慣れてもらうしかないんだよね。」の言葉が重い。

## 8.1 固定された計画の問題
### [感想] norry_gogo
p148の挿絵で少し迷ったのですが、アジャイルな計画づくりでは「放たれた後も軌道を調整できる矢」という意味合いなのですね

* 「構え-撃て-狙え」の元ネタは確か「達人プログラマー」だったと思います。あそこで出ていたのは機関銃で使う「[曳光弾](http://ja.wikipedia.org/wiki/%E6%9B%B3%E5%85%89%E5%BC%BE)」を例えに、撃ち始めてから狙いを修正する、というお話だったかな。
![曳光弾](http://upload.wikimedia.org/wikipedia/commons/thumb/1/18/Tracer_fire_at_MCB_Camp_Pendleton_DM-ST-89-00210.jpg/800px-Tracer_fire_at_MCB_Camp_Pendleton_DM-ST-89-00210.jpg)

* なるほど、凄いわかりやすい！

<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/4894712741/ref=nosim?ie=UTF8&amp;tag=associate_ID-22" target="_blank"><img src="http://ec2.images-amazon.com/images/I/41HTQ8ZP3AL._BO2,204,203,200_PIsitb-sticker-arrow-click,TopRight,35,-76_AA300_SH20_SS160_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/4894712741/ref=nosim?ie=UTF8&amp;tag=associate_ID-22" target="_blank">達人プログラマー―システム開発の職人から名匠への道 [単行本]</a></div><div>アンドリュー ハント￥ 3,990 <img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-4-0.gif"></div></td></tr></table>

曳光弾開発について記述されてます

<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/Ship-ソフトウェアプロジェクト-成功のための達人式ガイドブック-Jared-Richardson/dp/4274066568" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51VF38AXB2L._BO2,204,203,200_PIsitb-sticker-arrow-click,TopRight,35,-76_AA240_SH20_OU09_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/Ship-ソフトウェアプロジェクト-成功のための達人式ガイドブック-Jared-Richardson/dp/4274066568" target="_blank">Ship It! ソフトウェアプロジェクト 成功のための達人式ガイドブック [単行本（ソフトカバー）]</a></div><div>Jared Richardson￥ 2,730</div></td></tr></table>

### [感想] fu_fufufu
p145の「いつもガントチャートがぐちゃぐちゃになってしまうのはなぜなんだぜ!?!」に禿同
はじめにガントチャート作るときスケジュールもですがタスクの洗い出しも含めていつも悩んでます。 

## 8.2 アジャイルな計画づくり
### [感想] norry_gogo
最初の計画を厳格なコミットメントとして扱うと、プロジェクトは始まる前から死んだも同然だ。の所では、アジャイルの良さ(変化に柔軟に対応していく姿勢)が活きてこないとういう意味合いと解釈しました

* アジャイルに限らず一般論としても言えるかな、と思います。最初の計画にこだわって死屍累々ってのはよく見る気が。
* 確かにそうですね！

### [質問] fukumori
プロジェクト開始直後は、ひと通り動作する土台を用意する工数が発生するためにベロシティが低くなる気がするが、どう対応するのが良いのだろうか？

* イテレーションゼロでの下ごしらえが効いてくるのでしょうか

## 8.3 スコープを柔軟に

### [感想] okapon_pon
p153
まず、お客さんに要求の変更はいつでも受け付けられますということと、新しくストーリーを追加した場合には既存のストーリを削る必要があるというところに納得してもらうことが大切だと思いました。追加でこれもやって欲しいというケースは往々としてありうるので。

### [感想] fu_fufufu
p154の「最後には何もかもよくなりますように」と祈ってもいいだろう（これは「奇跡によるマネジメント」という有名なマネジメント手法だ)は気持ちはわかるけどそのプロジェクトにはかかわりたくないな～
その後の事実をありのままがやはり一番ですかな

## 8.4 初回の計画作り
### [疑問] hirowatari
なぜ個人の生産性を計測しようとすると、バグと手戻りが増えるのか？自分を良く見せようとしたくなるから？(P.161)

* 同じくその理由を知りたいな、と思います。ちなみに個人の生産性を計測し、改善することを目的とする手法として、Personal Software Process(PSP)[[解説記事1](http://gihyo.jp/lifestyle/feature/01/psp)][[解説記事2](http://codezine.jp/article/detail/3937)]なんてのもあります。

* 評価者が個人の生産性を重視すると、チームで協調して進める事によるバグやリスクの早期発見などの機会が生まれにくいから、でしょうか？個人の生産性もひっくるめてチームへの関与として考えると良い様な気がします

* 個人が担当タスクの完遂を焦るあまり、独断による開発が進んでしまう傾向があるからかもしれません[angler_ishikoro]

* 「生産性」という言葉には罠がいっぱい。Martin Fowlerの[「生産性は計測不能」](http://capsctrl.que.jp/kdmsnr/wiki/bliki/?CannotMeasureProductivity)も併せて読むと面白いかもしれません。

### [感想] norry_gogo
マスターストーリーリスト上に「重み」の逆三角形が見えた！

## 8.5 バーンダウンチャート
### [感想] norry_gogo
チャートには原因や結果や兆しが見え、今、自分達はどの辺りにどういう状況でいるのか、いつやり遂げられそうかを全員で合意した状態を保てる、便利

@ryuzeeさんの資料が参考になります

[Agile]バーンダウンチャート虎の巻(資料公開)
http://www.ryuzee.com/contents/blog/3548

## 8.6 プロジェクトを途中からアジャイルにしていく
## 8.7 現場で実践する
### [疑問] shsihi
どれも動かせないプロジェクトで変化に対応しようとする場合、不要となったストーリーを発見して捨てる、というのは言われてみれば当たり前だけど、得心しました。しかし、P.173 シナリオ 2 のように、進みが予想より遅かった場合で、プロジェクトに変更がなく捨てられるユーザーストーリーが発見できないという場合は炎上するほかないのでしょうか。
* どうしようもないなら炎上するしかない、が、いち早く炎上する見通しが立つのがアジャイルの利点の一つなので、先に顧客に伝えるなど、できることをやれば解決の糸口が見つかるかもしれない。

### [感想] shio1997
ウォーターフォールモデルだと計画失敗のしわ寄せを下流工程がもろに食って不利益を被っていたが、
アジャイルだとそれが減ると感じた（悪く言えばフィーチャーを諦めることで顧客が我慢する）
### [感想] norry_gogo
悪い知らせは早めに伝えるのがアジャイル開発の流儀だ、とあり、完全な解決はできないかもしれないけど早期発見で対策が早いほど損失を小さくできるのかなと感じた
### [疑問] norry_gogo
挿絵の「ﾌｧｰﾝﾌｧｰﾝ ｳｨｰﾋｯﾀﾞｽﾃｰｯｽﾃｰ」とは…p178
なぜchoo choo trainなんだ　http://youtu.be/Rs1ynO9x0OA?t=1m29s

原書のセリフを検索すると出てきた動画。チューチュートレインって言ってますね。
[YouTube: Chugga Chugga Choo Choo](http://www.youtube.com/watch?v=ABv5ZgXtohI)

* ７章８章を詳しく知りたい場合は、本書の角谷氏が監訳をつとめた下記の書籍がとても参考になる。
<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/4839924023/ref=nosim?ie=UTF8&amp;tag=hirocaster-22" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51A8BTrHYxL._SL500_SS120_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/4839924023/ref=nosim?ie=UTF8&amp;tag=hirocaster-22" target="_blank">アジャイルな見積りと計画づくり ~価値あるソフトウェアを育てる概念と技法~ [単行本（ソフトカバー）]</a></div><div>Mike Cohn￥ 3,360 <img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-5-0.gif"></div></td></tr></table>



# 第9章 イテレーションの運営：実現させる

## 9.1 価値ある成果を毎週届ける

## 9.2 アジャイルなイテレーション
### [メモ] fukumori
p.185のフィードバックループの絵重要。イテレーションをやりっ放しにして積み上げていってもろくなことにならない。ちなみにフィードバックループの重要性は「ワインバーグのシステム思考法」でも書かれている。
<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/432002706X/ref=nosim?ie=UTF8&amp;tag=associate_ID-22" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51P85AB1M6L._BO2,204,203,200_PIsitb-sticker-arrow-click,TopRight,35,-76_AA300_SH20_SS160_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/432002706X/ref=nosim?ie=UTF8&amp;tag=associate_ID-22" target="_blank">ワインバーグのシステム思考法  ソフトウェア文化を創る〈1〉 [単行本]</a></div><div>G.M.ワインバーグ￥ 1,049<img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-5-0.gif"></div></td></tr></table>

* ウォーターフォールのフィードバックが国防総省に採用された時点で削除されてしまった件は以下の動画参照。

[YouTube:The Rise And Fall Of Waterfall](http://www.youtube.com/embed/X1c2--sP3o0)

## 9.3 【急募】アジャイルチーム【切実】

## 9.4 ステップ1：分析と設計：作業の段取りをする
### [感想] norry_gogo
ジャストインタイム分析として次のイテレーションが始まるまでに突っ込んだ分析が完了するサイクルがテンポよくハマるとベストだが、予想以上に時間が掛かってイテレーションの前半に割り込んでしまったとしても「必要なとき、必要なだけ」でやれば平行して柔軟に対応もできるという事か

## 9.5 ステップ2：開発：作業する
### [感想] norry_gogo
ソフトウェア開発の三本柱「バージョン管理・テスティング・自動化」の準備をイテレーションゼロでしておくと良いという事ですね

## 9.6 ステップ3：テスト：作業の結果を確認する

## 9.7 カンバン
### [質問] norry_gogo
開発期はイテレーションが向き、運用時はカンバンが向くという事でしょうか？実際にどんな案件でカンバンをされた事がありますか？
### [疑問] shishi
P199 ・イテレーションのプレッシャーから解放される によると、運用を担当するチームでも本番環境で問題が発生した場合からも解放されるとある。なぜ解放されるのだろうか？

# 今回のKPT

## KEEP
<a href="http://dl.dropbox.com/u/12215539/agilesamuraishibuya/IMG_0295.JPG" target="_blank"><img src="http://dl.dropbox.com/u/12215539/agilesamuraishibuya/IMG_0295_thumb.JPG" width="300" alt="KEEP" /></a>

## PROBLEM
<a href="http://dl.dropbox.com/u/12215539/agilesamuraishibuya/IMG_0297.JPG" target="_blank"><img src="http://dl.dropbox.com/u/12215539/agilesamuraishibuya/IMG_0297_thumb.JPG" width="300" alt="PROBLEM" /></a>

## TRY
<a href="http://dl.dropbox.com/u/12215539/agilesamuraishibuya/IMG_0299.JPG" target="_blank"><img src="http://dl.dropbox.com/u/12215539/agilesamuraishibuya/IMG_0299_thumb.JPG" width="300" alt="TRY" /></a>

***
これ以降は次回以降に実施予定ですが、忘れないためにも書きたいことがある人は事前に書いておいてください。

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
* デプロイの自動化は [capistrano](https://github.com/capistrano/capistrano/wiki) が王道 大抵の環境に適応できる
* push → ビルド（テスト）→ オールグリーン → Capistranoでステージングへデプロイ を自動化すれば非エンジニアがいつでも確認できてフィードバックしてもらえる

p285 これらの4つ(ユニットテスト、リファクタリング、テスト駆動開発、継続的インテグレーション)を実践することなしにアジャイル開発を成功させることはかなり難しい。本当に難しい。難しい。難しい。 -- @HIROCAST

P286 **誰かにアジャイル開発をおしつけるのはだめだ。何をするべきか口で言うだけじゃいけない。具体的に行動して、君が模範を示すんだ。** -- @HIROCAST

# 監訳者あとがき
<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/B001G90OVY/ref=nosim?ie=UTF8" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51dZFDPoSNL._SL500_SS120_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/B001G90OVY/ref=nosim?ie=UTF8" target="_blank">カンフー・パンダ スペシャル・エディション [DVD] </a></div><div>ジャック・ブラック￥ 980 <img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-4-0.gif"></div></td></tr></table>
<table class="AmaGrea"><tr><td class="ag_img"><a href="http://www.amazon.co.jp/gp/product/B001G90OZK/ref=nosim?ie=UTF8" target="_blank"><img src="http://ec2.images-amazon.com/images/I/51E%2BReJ8lxL._SL500_SS120_.jpg"></a></td><td class="ag_info"><div><a href="http://www.amazon.co.jp/gp/product/B001G90OZK/ref=nosim?ie=UTF8" target="_blank">カンフー・パンダ [Blu-ray] </a></div><div>ジャック・ブラック￥ 1,200 <img src="http://images-jp.amazon.com/images/G/09/x-locale/common/customer-reviews/stars-4-5.gif"></div></td></tr></table>

p306 **師を仰ぎ、師を追いかけ、師に歩調を合わせ、師の意図を組み、そして自らが師になるのだ** -- @HIROCAST
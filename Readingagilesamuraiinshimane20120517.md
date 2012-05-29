← [[Readingagilesamuraiinshimane]]

### 偵察 アクトシステムズ読書会

[@tsurur](http://twitter.com/tsurur)  による[アクトシステムズでの読書会](https://github.com/agile-samurai-ja/support/wiki/ReadingAgileSamuraiInActSystems) の紹介

<a href="http://www.flickr.com/photos/javubax/7287325110/" title="IMG_0709 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7071/7287325110_5ef12fca6e_n.jpg" width="320" height="240" alt="IMG_0709"></a>

### 各藩　討論の内容

#### 第13章 リファクタリング
##### 虚構藩

<a href="http://www.flickr.com/photos/javubax/7271063052/" title="IMG_0714 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7227/7271063052_afd4fef0e6_m.jpg" width="240" height="180" alt="IMG_0714"></a>
<a href="http://www.flickr.com/photos/javubax/7271051340/" title="IMG_0767 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7231/7271051340_6e4bca2ca5_m.jpg" width="240" height="180" alt="IMG_0767"></a>
<a href="http://www.flickr.com/photos/javubax/7271060622/" title="IMG_0749 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7100/7271060622_c49bafd79e_m.jpg" width="240" height="180" alt="IMG_0749"></a>

* 開発者にとっては馴染みやすいリファクタリング、それゆえ我々が気になったことがある。
<pre>
オブジェクト指向プログラマ（OOP）が使う隠し味…
</pre>
* なぜ、OOPって限定しているのか？
    * 本では後から効いてくるものだと説明してあるが。
    * オブジェクト指向言語じゃなくても、Cだったり他の言語でもリファクタリングはできる訳です。
* それを考えた。
<pre>
OOPっていうのは、コンピューターの為ではなく人の為のソースコードを書く。
</pre>
* 変数名を分かりやすくしたり、メソッドを抽出したり、リファクタリングは人の為にやっていること
    * OOPは人の為に活動して、お客様に価値を届けると定義すると、リファクタリングも次にソースコードを触る人の為にやることなので、OOPと限定している意味を導き出すことができた。
* 質疑応答
    * 本当にオブジェクト指向プログラミングに限定されるのか？関数プログラミングでも重視されているので、対象がオブジェクトやクラスなのか関数なのかの違いはあるが、リファクタリングできると思います。
        * 着目したのはなぜこの本では限定したのか？ということ。確かに関数型でもできると思う。それでもあえてオブジェクト指向に限定したのは、『人の為に！』を伝えたかったかもしれない。関数プログラミングでも別のアプローチでリファクタリングっていうものを考えているのかもしれません。

<a href="http://www.flickr.com/photos/javubax/7271058342/" title="IMG_0755 by jaVuBax, on Flickr"><img src="http://farm9.staticflickr.com/8022/7271058342_7e6a494a9b_m.jpg" width="240" height="180" alt="IMG_0755"></a>
<a href="http://www.flickr.com/photos/javubax/7271055976/" title="IMG_0757 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7230/7271055976_5671be8c3d_m.jpg" width="180" height="240" alt="IMG_0757"></a>
<a href="http://www.flickr.com/photos/javubax/7271053630/" title="IMG_0758 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7218/7271053630_9635e480e9_m.jpg" width="180" height="240" alt="IMG_0758"></a>


##### スズキ藩

<a href="http://www.flickr.com/photos/javubax/7271120618/" title="IMG_0715 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7243/7271120618_7c83c8cf69_m.jpg" width="240" height="180" alt="IMG_0715"></a>
<a href="http://www.flickr.com/photos/javubax/7271117204/" title="IMG_0730 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7077/7271117204_8a0d5c7945_m.jpg" width="240" height="180" alt="IMG_0730"></a>
<a href="http://www.flickr.com/photos/javubax/7271108944/" title="IMG_0790 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7097/7271108944_9873fba0b0_m.jpg" width="240" height="180" alt="IMG_0790"></a>

* 負債という言葉
    * ネガティブなので、それより貯金と言う言葉を使った方がいいかも。

* 自分の暮らす家
    * 大規模なプロジェクトでは価値観が違う人が大勢集まる。そうするとどうしても汚い部屋ときれいな部屋が混在することになる。トータル的にきれいな家というのは作りにくいと感じた。

* 技術的負債と時間軸
    * リファクタリングのある時と無い時。リファクタリングがある時のグラフは本当に正しいの？

* 技術的負債はコードだけじゃない
    * 重複する設定、重複するテストデータ、データベースの設計、名付けとか。

* 技術的負債という名前
    * 普通の負債と言い方を分けているのは開発者にフォーカスし、開発者がリアルに感じれるネーミング。

* 外部から見た○○の振る舞い
    * 外部ってどこのこと？利用者から見た視点？メソッドレベルの視点？

* リファクタリングの費用対効果
    * リファクタリングをするタイミングが難しい。リファクタリングの価値を知らないユーザーにどう納得してもらうか？

* 質疑応答
    * テストコードのリファクタリングの必要性を感じている。
        * 振る舞いを変えない前提だとテストコードのリファクタリングは振る舞いを変えてしまうのでは？
        * 価値を届け続ける為にテストコードがボトルネックになるなら、リファクタリングじゃなくても何かしらの処置はした方が健康的。

<a href="http://www.flickr.com/photos/javubax/7271114698/" title="IMG_0743 by jaVuBax, on Flickr"><img src="http://farm9.staticflickr.com/8028/7271114698_1f8ff798b1_m.jpg" width="240" height="180" alt="IMG_0743"></a>
<a href="http://www.flickr.com/photos/javubax/7271112856/" title="IMG_0761 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7242/7271112856_9d5a1a962a_m.jpg" width="180" height="240" alt="IMG_0761"></a>
<a href="http://www.flickr.com/photos/javubax/7271111100/" title="IMG_0762 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7238/7271111100_788969f01e_m.jpg" width="180" height="240" alt="IMG_0762"></a>


##### １－２藩

<a href="http://www.flickr.com/photos/javubax/7271088718/" title="IMG_0716 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7215/7271088718_035651f349_m.jpg" width="240" height="180" alt="IMG_0716"></a>
<a href="http://www.flickr.com/photos/javubax/7271076460/" title="IMG_0777 by jaVuBax, on Flickr"><img src="http://farm9.staticflickr.com/8003/7271076460_02393cebfa_m.jpg" width="240" height="180" alt="IMG_0777"></a>
<a href="http://www.flickr.com/photos/javubax/7271085936/" title="IMG_0734 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7231/7271085936_d0a9bbf602_m.jpg" width="240" height="180" alt="IMG_0734"></a>

* 機能追加がまったくわくわくしない。
* 実際に古いシステムだと負債しかないのではないかというレベル。カスタマイズが苦痛だぁ。
* なので、毎分リファクタリングするというのはワクワクする。
* でも、知識が無いとできないよね。オブジェクト指向とか。
* でも、手を止めちゃだめ。あきらめないで！コードを打ちながら成長するんだ。

* リファクタリングをする為にその規約が必要なのではないか。例えば名前付けとか。
* 日常でもファイル名とか、同じ人でも時間が経てば違う付け方をしたりとか。後で後悔するよね。

* 実際にコードレビューした後リファクタリングするのは、コードレビューの意味が無いのでは？
    * リファクタリングはコードの振る舞いを変えないことが前提なのでレビューの後でもしていいんじゃないと個人的に思う。
        * 振る舞いが変わらないことを保証しないといけない。
        * 　→　テストコードがあるから安心♪
        * 　　→　現実では、修正した後でレビューするんじゃない、普通は？

* コードレビューとリファクタリングとテストを弛まなく繰り返すことを推奨しているのではないでしょうか。

<a href="http://www.flickr.com/photos/javubax/7271083170/" title="IMG_0737 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7074/7271083170_1f966af0b1_m.jpg" width="240" height="180" alt="IMG_0737"></a>
<a href="http://www.flickr.com/photos/javubax/7271080700/" title="IMG_0764 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7094/7271080700_8ea8e38ae3_m.jpg" width="180" height="240" alt="IMG_0764"></a>
<a href="http://www.flickr.com/photos/javubax/7271078464/" title="IMG_0765 by jaVuBax, on Flickr"><img src="http://farm9.staticflickr.com/8146/7271078464_92552314b9_m.jpg" width="180" height="240" alt="IMG_0765"></a>

### ワークショップ
#### アジャイルの一歩手前 ~ なぜ我々はアジャイルになりたいのか ~

* 標的
    * 自分達のハート
* 目的
    * アジャイルを進めて行く中で必ず迷子になりそうな時が来る。その時の道しるべとなるものを作る。
* 進め方
    * 時間と立場のマトリクスを作り、各々それぞれに合った状況や課題を思うがまま付箋に書き出す。
    * 付箋をマトリクスにマッピングしながら、議論する。
    * チーム毎に発表

##### 虚構藩の道しるべ

* 昔
    * お金あったけど選べる技術が少なかったよね
* 1995年をターニングポイントにした
* 今
    * お金ないけど選べる技術が多い
* アジャイルというキーワードにフォーカスすると2000年とか2003年がターニングポイントかも。
* プロセスやツールよりも個人と対話をとあるが、なぜそうなったのか。
    * 昔はツールがあまりなくて、良いツールがひとつできると劇的に開発効率が上がった。それが最近は鈍化しているのではないかと感じる。
    * 逆に言うと、昔はツールが流行ってきたのでそれにばっかりのめり込んでしまって、ツールがありきの開発をするようになった。なので、いったん立ち止まって、顧客と対話しようとなったのかもしれない。
* 計画に従うよりも変化への対応
    * 色々なシステムが入ってきて、バブル期にどんどん色々なアイテムを与えられた。いらないものも含めて。それにより要件が増えたが、ユーザー側でまときることができなくなっている。長いスパンで見ると変化は少ないけど、初期に要件がまとめられないことから変化が生まれているのかもしれない。

<a href="http://www.flickr.com/photos/javubax/7271048306/" title="IMG_0806 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7083/7271048306_bb41472a6d_m.jpg" width="240" height="180" alt="IMG_0806"></a>
<a href="http://www.flickr.com/photos/javubax/7271046048/" title="IMG_0812 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7085/7271046048_60d583266d_m.jpg" width="180" height="240" alt="IMG_0812"></a>
<a href="http://www.flickr.com/photos/javubax/7271044142/" title="IMG_0813 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7212/7271044142_c9696b9211_m.jpg" width="180" height="240" alt="IMG_0813"></a>

##### スズキ藩の道しるべ

* 昔
    * 利用者
        * ビジネスの変化が遅かったので一回作って長く使うことができていた。
        * 利用者はITリテラシーの高い人に限られていたので、ウォーターフォールが通じていた。
        * 成果物の価値よりも、コスト、納期、計画通りの機能とか、定量的な数字の方が評価された時代。
    * 技術者
        * 売り手市場が出来上がっていた。営業しなくても、努力しなくても仕事が出来ていた。
        * 作る人は疲弊し、利用者も思った通りのものができないどっちも不幸な時代があった。
        * 予算がついてて時間もビジネスの変化も少なかったので時間的な余裕があった。
        * 無駄な事やってても回る仕組みができた。
* ターニングポイント
    * IT化がひと段落した。
    * 外資系の企業が参入して競争が激化
* 今
    * 利用者
        * 出来たものの価値を評価するようになった
    * 技術者
        * 学ばなければ淘汰される
<pre>
価格競争が激しくなった中で、
価値を提供するプロセスの中でなんとか無駄なものを無くして、
お互い利益を出せるようにする為にアジャイルになる必要がある。
</pre>
* 質疑応答
    * 昔ってどのくらい？
        * 高度経済成長のこと。
        * →　ビジネスのスピードは早かったけど、ITに関しては今より遅い

<a href="http://www.flickr.com/photos/javubax/7271106820/" title="IMG_0795 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7081/7271106820_1c7d0bc731_m.jpg" width="240" height="180" alt="IMG_0795"></a>
<a href="http://www.flickr.com/photos/javubax/7271104466/" title="IMG_0815 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7080/7271104466_36aaed2c65_m.jpg" width="180" height="240" alt="IMG_0815"></a>
<a href="http://www.flickr.com/photos/javubax/7271102708/" title="IMG_0816 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7105/7271102708_3c322be6fc_m.jpg" width="180" height="240" alt="IMG_0816"></a>

##### １－２藩の道しるべ

* 昔
    * 利用者の状態
        * IT利用者は一部の人しかいなかった。とりあえずIT化すれば、業務の効率化できて万々歳であった。
        * 案件についても、長期の計画、規模も大きく、予算も潤沢にあった。また、実現したいことも明確だった。
    * 開発者の状態
        * 技術の数が少なかった。→ 出来ることが限られていた。
        * 作れば売れる。ハッピーな時期。

* 自治体の発注方式が一般化、固定化された発注方式。→ ターニングポイント

* 今
    * 利用者の状態
        * 当事者の意識の欠如。自分達が使うシステムなのに開発者に丸投げする状態。
        * 予算は少ないが、やりたい事が増え、短期で使いたい。要件も複雑化、また、変わる。
        * 以前に比べて、言いたいを遠慮せずに言う力（知識）がついた。
        * 売り手市場から買い手市場？
    * 開発者の状態
        * 技術の多様化、選択肢が増えた。技術の進歩が目まぐるしい。
        * 作っても売れない。
        * 開発者が余っている。
        * 我々としてはWIN-WINの関係を気づきたい。お互い利益を得られるような状態に持っていく必要性に迫られている。

* よって
    * オープンソースを利用してコロコロ変わる要件に対応する為にアジャイルにソフトウェア作る必要性に駆られている。

* 質疑応答
    * アジャイルになる必要性の根拠は？
        * 感じていることは、プロジェクトが進むにつれてお客さんの求めているものは変わる。そういうアンマッチは一回プロジェクトが終わった後に、保守案件として扱う。そうじゃなくて、日々取り込んでいくという形がお客さんにとっても開発者にとってもいいんじゃないか。

<a href="http://www.flickr.com/photos/javubax/7271074228/" title="IMG_0787 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7234/7271074228_d80169fdcf_m.jpg" width="240" height="180" alt="IMG_0787"></a>
<a href="http://www.flickr.com/photos/javubax/7271072208/" title="IMG_0818 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7101/7271072208_855a197ab5_m.jpg" width="180" height="240" alt="IMG_0818"></a>
<a href="http://www.flickr.com/photos/javubax/7271070362/" title="IMG_0820 by jaVuBax, on Flickr"><img src="http://farm8.staticflickr.com/7244/7271070362_fda78574f7_m.jpg" width="180" height="240" alt="IMG_0820"></a>

### 発起人ふりかえり

#### Keep
* 新規参加者、ありがたい。
* 他の道場の様子を知ることができた

#### Problem
* お題が曖昧すぎて、期待していた結果に結びつけることができなかった。
* お題探し、相変わらず難しい。

#### Try
* ワークショップの準備を入念して、的外れな議論にならないようにする

### 参加者ふりかえり

#### Keep
* ディスカッションへの参加
* 気になる点を確認できた
* 学ぶ姿勢と今日ココに来たこと
* 参加し続ける
* 昔の話を聞けた
* やさしく回答できた
* 他の道場の話
* 参加者多し
* 新参者多し
* 早めのアナウンス
* 早めに来た
* 進行役を頑張った
* 発表者になる！
* 人と話をするのは楽しいね
* ワークショップ楽しい

#### Problem
* 瞬発力が足りない
* 時間管理が出来なかった
* もっと考えて喋った方が良かった
* リファクタリング
* 遅刻…
* 他の人の話をちゃんと聞いてなかった
* 本多クンをもう少し発表に引き出したかった
* 発表者時間オーバー
* 全体で時間オーバー
* Time is Money
* 本を忘れてしまって予習出来なった
* ディスカッションのペース配分。尻切れトンボ…
* 話が長かった（誰の？）
* のどが調子悪くてあまり発言できなった
* ワークショップのお題の解釈の範囲が広すぎてまとめ難しかった

#### Try
* 会話の瞬発力（気になったら発言）
* 時間管理を意識する
* 考察する
* 発言する
* 人脈を広げる
* 次回も参加する
* 質問する
* 予習してくる
* 他の人の話しをもっとよく聞く
* 発表や進行役などをチャレンジする
* 他の人が気付かない文言をピックアップする
* 早めのアナウンス
* 時間厳守！時間オーバーしたら発表は斬る！サムライだけに。
* My pen を持参。
* 高尾さんのような型にハマらない発表
* 予習して発言内容を溜めておく
* 活発な議論

### SAPA ~ ShimaneAgilityPointAverage ~
10.8 → 第12回読書会 → 12.6

[[Readingagilesamuraiinshimane20120419]] ← → [[Readingagilesamuraiinshimane20120531]]
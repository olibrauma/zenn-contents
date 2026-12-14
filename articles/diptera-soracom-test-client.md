---
title: "ソラコムサービスをお手軽に試すテストクライアントを作った"
emoji: "🪰"
type: "tech"
topics: ["soracom", "iot", "android", "wireguard"]
published: false
---

初めまして、Olibrauma です。この記事は [SORACOM Advent Calendar 2026](https://qiita.com/advent-calendar/2026/soracom) シリーズ 2 の 20 日目の記事です。ソラコムのアドカレには初参加ですが、よろしくお願いします！そして、この記事はちょっとだけ宣伝を含みます。

それにしても、やってしまいました。あろうことか [@kkimura](https://qiita.com/kkimura) さんの記事『[GPSトラッカーシミュレーターを作ってみた ～生成AIとコミュニティの力でiOS/Androidアプリをリリースするまで～](https://zenn.dev/showm001/articles/2026-12-12-01)』と、ネタがだいぶ被りましたw。幸い全く diff が無いわけでもないので、微調整だけして公開させてください。きっとお役に立てるものになっていると期待しています。

## tl;dr

- Android アプリです
- Arc で接続して、端末のセンサー値を送ります
- SORACOM への入門用途を強く意識して作りました ←きっと 🆕
- 上級者にも役立てられる便利機能もたくさん ←きっと 🆕

::::details 物語風のイントロ (個人的な動機)
これは、僕が SORACOM のサービスに初めて飛び込んでみたときの話です。そのときに苦労したのは、使い始めるまでのハードルでした。

「Harvest Data ってどんな感じだろう？」「Funk で Lambda の呼び出しを試してみよう」と思っても、すぐには始められません。SIM を買い、Raspberry Pi を買い、USB ドングルを買い、OS を入れて、接続の設定をして、...。サービスに触る前の準備がたくさんあります。

もちろん、いくらか詳しくなった今では、ソラコムには使い始めの障壁を取り除くための仕掛けがたくさんあることを知っています。このアドカレを運営する [User Group](https://soracom-ug.jp/) もその 1 つですね、ありがとうございます！

:::message
[追記] 寡聞にして @kkimura さんのアドカレを読むまで知らなかったのは、オンボーディング用のツールは意外と整備されているということでした。

- [GPS マルチユニット for SORACOM Edition 体験ページ](https://try.soracom.io/virtual-device-experience/gps-multiunit) ... クエリパラメータ `sid` が無いと使えない？[2020 年のスライド](https://speakerdeck.com/soracom/soracom-session-in-soracom-ug-explorer-2020?slide=35)から発掘
- [にせボタン](https://github.com/kenichiro-kimura/soracom-button) ... 冒頭の @kkimura さんが作られた SORACOM LTE-M Button for Enterprise のシミュレータ

そして繰り返しですが、僕の記事の内容は、こうした先行事例の yet another 再発明です🛞
:::

ただ、入門当時に僕が直面した困難に、同じようにぶつかる入門者はきっといるだろうとも思っていました。「ハードウェアの調達を待っている間や、プロトタイプを準備する間にも、SORACOM のサービスを手軽に試せる IoT テストクライアントが欲しい」。これは次第に「何らかの形で貢献したい」との思いに変わっていきました。
::::


## 作ったもの: Diptera

というわけで、作りました！Android 向けの IoT テストクライアント **[Diptera](https://diptera.olibrauma.com/ja/)** です。手元の Android 端末を、SORACOM に対応したテスト用の IoT デバイスにします。

![Harvest Data に届いたデータを並べたホーム画面](/images/diptera-soracom-test-client/home.ja.png)

使い方はシンプルです。3 つの手順で、端末のセンサーの値を、設定した間隔で SORACOM Unified Endpoint に送信できます。

1. SORACOM Arc の QR コードを読み取る
2. SORACOM 側の設定を済ませる
2. 記録ボタンをタップする

Harvest Data に保存して Lagoon でダッシュボード化したり、Funk で Lambda を呼び出したりするのも、Android 端末が 1 台あればその日のうちに始められます。SIM カード、ラズパイ、ドングルといったハードウェア一式が手元に届く前でも、SORACOM サービスのテストを始められるのです。

## 入門者目線を意識した 3 つの手順

Diptera は、第一には入門者の入門障壁を下げることを目指しています。そのために上記の 3 つの手順にはコダワリを詰め込みました。

### (1) QR コードのスキャンしかできない

多機能な SORACOM に入門するとき、何から手を付けたものやら途方に暮れる人もいると思います。そこで Diptera は、できるだけ入門者を迷わせないよう、最初に使える機能をあえて絞りました。初回の起動時、画面の中央には [スキャン] ボタン、これ 1 つだけしか表示しません。

![QR コードから vSIM を登録する画面](/images/diptera-soracom-test-client/qr.ja.png)

SORACOM Arc は vSIM を作成するとき、同時に WireGuard の構成を QR コードで表示できます。Diptera では、まずその QR コードをスキャンして、スマホを SORACOM に接続します。逆に言うと、それが済むまで Diptera では (ほぼ) 何もできません――が、する必要もないので、思い切って**迷わせない**を優先してこのような設計にしました。

![](/images/diptera-soracom-test-client/qr-code-vsim-on-screen.png)

:::message
**上級者向けの補足**

既存の Arc vSIM でも Diptera は使えます。その場合は、Diptera にお手元の WireGuard 構成を直接入力してください。あるいは構成を QR コードに変換して読み取っても良いです。
:::

### (2) 次のタスクが一目で分かるチュートリアル

Arc の QR コードを読み取ると、ホーム画面右上の⚙️に数字のバッジが付きます。SORACOM サービスを使い始める前に、SORACOM 側で必要な設定が 4 つあります。それを明示的に伝えるのが、このバッジです。⚙️ボタンを押して設定画面を開いてください。

![テレメトリの設定画面](/images/diptera-soracom-test-client/no-group.ja.png)

必要な設定は次の 4 つです。SORACOM サービスを使うなら何度も繰り返すことになるこの基本動作を、Diptera が step-by-step でガイドします。入門する人が「何が足りないのだろう？」と迷う余地を減らし、学習曲線をなだらかにします。

1. SIM をグループに所属させる
2. メタデータサービスを有効にする
3. メタデータサービスの [読み取り専用] を無効にする
4. Harvest Data を有効にする

### (3) ワンボタンでさくっと送信。すぐに到達確認

IoT テストクライアントの Diptera は、送り方も本物のデバイスに近づけました。形式は JSON、CBOR、MessagePack から、プロトコルは UDP、TCP、HTTP から選べます。どれも vSIM のトンネルを通って `uni.soracom.io` に届きます。

送ったデータが正しく届いたかを見るのは、検証初期のクライマックスです。Diptera のホーム画面には、この vSIM から Harvest Data に届いたデータが、新しい順に並びます。コンソールを開かなくても、送信と到達を端末の上で確認できます。

![テレメトリの設定画面](/images/diptera-soracom-test-client/sending.ja.png)

:::message
**上級者向けの補足**

プロトコルと形式の組み合わせに応じて、グループに設定すべきバイナリパーサー (`@cbor` など) をアプリが案内します。これは慣れていてもうっかり躓くポイントなので、Diptera でこだわった仕様です。
:::

## 慣れた人の手にも馴染む、気の利いた 4 つの機能

入門障壁を下げることを目指す Diptera ですが、SORACOM に慣れた人にこそ使いこなしてほしいオモシロ機能もあります。ここでは 4 つ紹介させてください。



### SIM の管理も Diptera から

![SIM にタグを追加するダイアログ](/images/diptera-soracom-test-client/tags.ja.png)

Harvest Data の読み取りや SIM の情報の取得には、SORACOM Air のメタデータサービスを使っています。メタデータサービスはトンネルの内側から呼べるので、API キーを端末に置く必要がありません。

同じ仕組みで、SIM の名前やタグの変更、グループの変更、セッションの切断なども、Diptera から行えます。

### 3 つのリファレンス機種を再現

![エミュレーションする機種を選ぶ画面](/images/diptera-soracom-test-client/device.ja.png)

Pro では、次の 3 機種と同じ形式のデータを送れます。

- GPS マルチユニット SORACOM Edition
- GPS + Beacon Edge Unit SORACOM Edition
- ビーコン対応 GPS トラッカー GW

値は端末のセンサーから作り、単位と範囲を機種に合わせて変換します。実機が届く前に、受け側の Lambda やダッシュボードを、実機と同じペイロードで作り始められます。

### サーバーを持たない

Diptera のためのサーバーはありません。データの送り先は利用者自身の SORACOM アカウントだけで、分析ツールや広告 SDK も入れていません。

アプリの中核は、[Diptera Core](https://github.com/olibrauma/diptera-core) としてオープンソースで公開しています。

この WireGuard トンネルを通るのは Diptera の通信だけです。端末のほかのアプリは使用できません。万が一、悪意を持った別のアプリが SIM の情報を掠め取ろうとしても、できないので安全です。

<!-- TODO: 開発で苦労した点、設計で迷った点 (例: イジェクト画面の SIM トレイの比喩、vSIM の鍵を Android Keystore で暗号化して保存する仕組み) を足すか -->

## 料金

無料プランでも、vSIM を 1 枚登録して、アプリを開いている間の定期送信を試せます。Pro は 19 米ドルの買い切りで、vSIM の保存、バックグラウンドでの送信、機種のエミュレーションが加わります。Pro の全機能は、7 日間の無料トライアルで試せます。

SORACOM の利用料金は、別にかかります。

## まとめ

- SORACOM のサービスを試したいとき、ハードウェアの準備がハードルになっていた
- Diptera は、Android 端末を SORACOM に対応した IoT テストクライアントにする
- QR コードを読むだけで Arc の vSIM に接続し、本番と同じ経路と形式で Unified Endpoint に送り、届いたデータを Harvest Data でその場で確かめられる

「あのサービス、どんな感じだろう？」と思ったその日に、手元の端末で試してみてください。

https://play.google.com/store/apps/details?id=com.olibrauma.diptera

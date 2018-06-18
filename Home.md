# これはなに？
里々改修用プロジェクトです。

里々に対して、必要な機能追加、バグ修正等を行っていきます。

そだて修正版も配布していますが、*メンテナンスのみ* で新機能追加は行う予定はありません。今から新たに環境を構築する場合は[ゴースト配布系自動化システム](http://ms.shillest.net/)をおすすめします。

SAORI関係もいくつかビルドしています。

# お知らせ

## Mc157-1の変更について

Mc157-1で実装したssu.dllのSATORI.dll内部統合ですが、挙動は一切変わりありませんし、辞書の変更も必要ありません。**ただ単に、saori/ssu.dllが要らなくなった**、というだけです。もちろん、＠SAORIの記述も変更不要です。

ssu.dllという1ファイル分の無駄を許容できるようであれば、従来の更新と同じく、**そのまんまDLLファイルを上書きすれば移行できる**ようになっています。

一応別のことに使う可能性を考えてssu.dllのメンテナンスは続けます**が、ゴースト組み込み時には要りません**。

本変更で省略・削除可能になったのは以下のものです。消してすっきりしたい方は以下のものを消してください。

* ssu.dllのファイル ただし ＠SAORI 内でssu.dllを参照したままでも大丈夫（常に内部処理になりファイルは使わない）
* ＠SAORIの記述の中で、ssu.dllを参照しているもの（全部削除しても自動的に補完される）

本変更で影響のありそうな点は以下の通りです。

* ssu内部コマンドと同じエントリ名を使用した辞書の挙動（レアケースと思われる）
* ssu.dllという全く同じファイル名を使った別のSAORIを組み込んでいた場合（激レアケースと思われる）

## ShioriEcho問題
ShioriEchoによるセキュリティ問題はMc147-4で根本的な対策を入れておりますが、同様の問題：外部からの里々スクリプトの実行、危険タグ実行は、ほかの場所でも起こりえます。ご注意下さい。

# ダウンロード

## GitHubのリリース機能を使用しています。

"Assets"のすぐ下のzipファイルをダウンロードしてください。

https://github.com/ponapalt/satoriya-shiori/releases

## 旧バージョンは下記のGoogle Driveからどうぞ。

https://drive.google.com/folderview?id=0B0yCcgxQctDAWlVKV01TaFJ1VGM&usp=drive_web#list

## さらに旧バージョンはこちら

https://code.google.com/p/satoriya-shiori/downloads/list

 * 更新履歴は [[ChangeLog]]
 * そだては [[ChangeLogSodate]]
 * httpc SAORIは [[ChangeLogHttpc]]
 * おぶ SAORIは [[ChangeLogObu]]

 * [[開発者の方へ|ForDevelopers]]

# バグ報告・機能提案
http://ssp.shillest.net/bts/?project=ms&action=top

「Issues」が日本語化されたらこっちも使おうとは思いますが、とりあえず…

# リンク
  * 里々Wiki  http://www.mac.gn.to/satori/
  * オリジナル版里々  http://www.geocities.jp/poskoma/
  * 整備班  http://ms.shillest.net/
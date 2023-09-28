プラグインについて
=======

本稿は、**Yukari 3.1.4** 準拠です。  
これ以降の更新によって、新規要素の追加や動作仕様の変更、非推奨化、削除などが行われている可能性にご注意下さい。


## Yukari で使用できるプラグインについて

Yukari では「twiccaプラグイン」「Twitter Intentプラグイン」「Pluggaloidプラグイン」に対応しています。  
それぞれについて、簡単に説明します。

#### twiccaプラグイン

[twicca](http://twicca.r246.jp/) において定義・採用され、Android では最もポピュラーなプラグインインターフェースです。  
そのため、さまざまなクライアントアプリにおいて汎用的に使用できることが特長です。  
本家仕様は[こちら](http://twicca.r246.jp/developers/)から閲覧することができます。

Yukari では以下のアクションに対応しています。

* ツイート表示 : `jp.r246.twicca.ACTION_SHOW_TWEET`
* ツイート編集 : `jp.r246.twicca.ACTION_EDIT_TWEET`

[v3.1.4.2457 (mirage 230926 cf476e2)](https://github.com/shibafu528/Yukari/wiki/Release-Notes#3142457-mirage-230926-cf476e2) までは、以下のアクションにも対応していました。

* ユーザー : `jp.r246.twicca.ACTION_SHOW_USER`  
  **※ オーナーCategoryのみ、メインメニューから呼び出す形で対応**

#### Pluggaloidプラグイン

当初 [mikutter](http://mikutter.hachune.net/) のプラグインシステムとして開発され、現在は [RubyGems](https://rubygems.org/gems/pluggaloid) にて本体とは独立して公開されているプラグインシステムです。  
プラグイン作成の手軽さと高い拡張性 ~~そしてておくれ~~ が特長です。

Yukari ではmruby 2.1.2とPluggaloidの移植版をNDKライブラリとしてビルドし、サブシステムとして動作するようになっています。  
プラグインの実装にあたっては、以下の情報を参考にして下さい。

* [[About|Plugin_About]]
* [[イベント一覧|Plugin_Events]]
* [[DSL|Plugin_DSL]]
* [[サンプル|Plugin_Samples]]
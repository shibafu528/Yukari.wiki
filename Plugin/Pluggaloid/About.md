##### mrubyビルド情報

* Android NDK r11c (gcc4.9)
    * CFlags `-std=c99`
    * LDLibs `-landroid -llog -lmruby`
    * ABI `armeabi, armeabi-v7a, arm64-v8a, x86`
* mruby 1.2 HEAD ([ea03352](https://github.com/mruby/mruby/commit/ea03352))
    * default gembox
    * shibafu528/mruby-pluggaloid
    * matsumoto-r/mruby-sleep
    * mattn/mruby-json
    * mattn/mruby-thread
    * iij/mruby-regexp-pcre
    * iij/mruby-io
    * iij/mruby-require

##### イベント

* intent  
  未実装です。Intentを飛ばせるようにする予定です。
* toast(text)  
  AndroidのToastを表示します。Toastとは、何かした時に画面下にちょこっと出てきて表示されるメッセージのことです。
    - text (String) -- 表示する文字列

##### DSL

* twicca_action(intent_action, slug, options = {}, &exec)  
  twiccaプラグインと同様のインターフェースを用いて、コマンドを定義します。  
  その名の通り、Yukariにおいてtwiccaプラグインで作用できる場所であれば、だいたい差し込むことが出来ます。
    - `intent_action` (Symbol) -- 対象のアクション (:edit_tweet, :show_tweet)
    - `slug` (Symbol) -- アクションの識別名
    - Option `:label` (String) -- アクションの表示名
    - YieldParam `extra` (Hash) -- twiccaプラグインに渡されるExtrasと同様
    - YieldReturn (Hash) -- :edit_tweetの場合、返り値としてHashが必要です。以下を参考にして下さい。  
```ruby
twicca_action(:edit_tweet, :sample, label: 'Return Sample') do |extra|
  # 返り値はAndroidのActivity#setResultを模しています。
  {
    result_code: :ok, # :ok 以外を渡した場合は編集結果は破棄されます。
    intent: {
      text: '編集結果だよ', # 編集結果の本文です。
      cursor: 0 # オプション。入力カーソルの位置を変更します。
    }
  }
end
```
* post_command(command, &exec)  
  いわゆる隠しコマンドを定義します。  
  既に存在する隠しコマンドと名称が重複している場合、プラグイン側が優先されます。
    - `command` (Symbol) -- コマンド名 (この名前で実行します)
    - YieldParam `text` (String) -- 入力からコマンド名を省いたもの (要するにこれをパースすれば引数的に使えます)

##### 参考情報

* mruby1.2 は Ruby1.9 くらいの要素が使えます。ただし、ごく最小限の実装しか持たないため使用できないクラスが多く存在することでしょう。
* mrubyに存在しない実装のいくつかは、mrbgemを組み込むことで補完しています。上記ビルド情報やそれらの依存関係を辿ることで、必要なクラスのmruby実装を見つけることができるかもしれません。
* 必要なmrbgemが組み込まれていない場合、それの有用性が説明できて問題が発生しなければ、Yukariの次回リリースから組み込まれるかもしれません。ご相談下さい。

##### サンプル
https://gist.github.com/shibafu528/78629249761eb90b029c2ea6cdade7dc
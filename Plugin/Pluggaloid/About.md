## mrubyビルド情報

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

## 参考情報

* mruby1.2 は Ruby1.9 くらいの要素が使えます。ただし、ごく最小限の実装しか持たないため使用できないクラスが多く存在することでしょう。
* mrubyに存在しない実装のいくつかは、mrbgemを組み込むことで補完しています。上記ビルド情報やそれらの依存関係を辿ることで、必要なクラスのmruby実装を見つけることができるかもしれません。
* 必要なmrbgemが組み込まれていない場合、それの有用性が説明できて問題が発生しなければ、Yukariの次回リリースから組み込まれるかもしれません。ご相談下さい。
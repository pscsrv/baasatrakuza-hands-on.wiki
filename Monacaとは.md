# Monacaとは

## スマホアプリ開発の歴史

日本で知名度のあるスマートフォン（以降スマホ）は `iPhone` と `Android端末` の二つだと思います。  
`iPhone` と `Android端末` の開発言語は大きく以下のようになっていました。

| 年 | iPhone | Android端末 |
|:--:|:--:|:--:|
| 2007年 | Objective-C | - |
| 2008年 | : | Java, C++ |
| 2014年 | Objective-C, Swift | : |
| 2017年 | : | Java, C++, Kotlin |

**ここに掲載した言語は、代表的な言語のみ記載しております。**

* Objective-C

    https://ja.wikipedia.org/wiki/Objective-C

* Swift

    https://developer.apple.com/jp/swift/

* C++

    https://ja.wikipedia.org/wiki/C%2B%2B

* Java

    https://www.java.com/ja/about/whatis_java.jsp

* Kotlin

    https://developer.android.com/kotlin?hl=ja

## Monaca

Monacaは、Web技術でアプリケーションを作成することができるプラットフォームです。  
Monacaを使えば、スマホアプリの歴史で紹介したような各種言語を使わず、Web技術だけでiPone・Androidのアプリが作成できます。

* [Monacaサイト](https://ja.monaca.io/)


## Web技術について

Web技術とは、インターネット上で文書や画像などを公開するための技術です。

* HTML

    https://ja.wikipedia.org/wiki/HyperText_Markup_Language

* Javascript

    https://developer.mozilla.org/ja/docs/Web/JavaScript


## Cordova

Monacaで利用するWeb技術から、スマホの各機能（カメラやGPS、ネットワーク機能など）を操作するためのフレームワークです。Monacaでもこのフレームワークが中核で利用されています。

* Cordova

    https://cordova.apache.org/

### Cordovaプラグイン

Cordovaでは、Javascriptから呼び出すAPI群をプラグインという形式で提供しています。  
カメラやGPSなど、スマホのデバイスへの命令もプラグインを通して行います。  
BaaS@rakuzaの機能を簡単に利用するためのプラグインも用意されています。

* Cordovaプラグイン

    https://cordova.apache.org/plugins/

* cordova-plugin-baasatrakuza

    https://github.com/pscsrv/cordova-plugin-baasatrakuza


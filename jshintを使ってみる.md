##jshintを使ってみる  

javascriptのコードをチェックしてくれる、**jshint**を使用してみましょう。

手順
  1. grunt-contrib-jshintをインストール
  1. jshintrcファイルを作成
  1. Gruntfile.jsに記述

###1.grunt-contrib-jshintをインストール

まずはgrunt-contrib-jshintをインストールしてしまいましょう。

```
$ npm install grunt-contrib-jshint --save-dev
```

###2.jshintrcファイルを作成

jshintrcとは、jshintの設定ファイルです。この設定ファイルでチェックする項目を決定します。
何はともあれコードを見てみましょう。

```
{
  "curly": true,
  "eqnull": true,
  "eqeqeq": true,
  "evil": false,
  "forin": true,
  "immed": true,
  "indent": 2,
  "latedef": true,
  "maxdepth": 5,
  "maxparams": 5,
  "maxlen": 80,
  "trailing" : true,
  "undef": true,
  "unused": true,
  "node": true,
  "jquery": true,
  "browser" : true,
  "globals": {
    "describe" : false,
    "it": false,
    "before": false,
    "after": false,
    "define": false
  }
}
```

パラメータにbooleanの値や数値を渡しています。  
詳しい設定方法などは[jshint ドキュメントページ](http://jshint.com/docs/)や[Qiita](http://qiita.com/yuku_t/items/717d636a174ec37ad967)などを見てみて下さい。  

ファイルを.jshintrcという名前で保存し、プロジェクトのルートディレクトリに設置して下さい。

###3.Gruntfile.jsに記述

Gruntfile.jsに追記してみましょう。  
面倒なので他の要素は省きます！

```
　・
　・
　・
jshint: {
      // 配列でチェックするファイルを複数指定可能
      files: [
        'Gruntfile.js',
        'routes/**/*.js',
        'package.json',
        'test/**/*.js',
        '*.js',
        '.jshintrc'
      ],
      options: {
        jshintrc: '.jshintrc' // 先ほど作った.jshintrcファイルを読み込み
      }
}
　・
　・
　・
grunt.loadNpmTasks('grunt-contrib-jshint');

```

grunt jshintで起動です。  
以上です。  


次はSASSをビルドしてくれる、grunt-contrib-sassの使い方です。  

[sassをビルドしてみる](https://github.com/official-blue-inc/grunt-curriculum/wiki/sass%E3%82%92%E3%83%93%E3%83%AB%E3%83%89%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B)
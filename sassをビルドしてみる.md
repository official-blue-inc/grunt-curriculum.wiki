##sassをビルドしてみる  

※Sassを導入していることを前提としています。  

今回はsassファイルをgruntを使ってcssにコンパイルする、grunt-contrib-sassを使用してみましょう。

手順
  1. grunt-contrib-sassをインストール
  1. Gruntfile.jsに記述

###1.grunt-contrib-sassをインストール

まずはgrunt-contrib-sassをインストール。

```
$ npm install grunt-contrib-sass --save-dev
```

###2.Gruntfile.jsに記述

コードを見てみましょう。  
既にsassを導入している方は何も迷うこともありませんね。

```
　・
　・
　・
sass: {
  dist: {
    files: {
      // コンパイルされるcssファイル名 : コンパイルもととなるsassファイル
      'css/sample_sass.css': 'css/sample_sass.scss'
    }
  }
}
　・
　・
　・
grunt.loadNpmTasks('grunt-contrib-sass');

```

grunt sassで実行です。
以上です。  


次はcompassを用いてコンパイルしてみましょう。  

[compassを使ってビルドしてみる](https://github.com/official-blue-inc/grunt-curriculum/wiki/compass%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%8B)
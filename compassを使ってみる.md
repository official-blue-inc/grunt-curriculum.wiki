##compassを使ってみる  

今回はcompassを使ってみましょう。  

手順
  1. grunt-contrib-compassをインストール
  1. config.rbを設置する
  1. Gruntfile.jsに記述

###1.grunt-contrib-compassをインストール

grunt-contrib-compassをインストール。

```
$ npm install grunt-contrib-sass --save-dev
```

###2.config.rbを設置する

config.rbをプロジェクトのルートディレクトリに設置して下さい。  
ただそれだけです。そう、ただそれだけ。  
ただ、それだけ。  

###2.config.rbを設置する

次はcompassを用いてコンパイルしてみましょう。  

###3.Gruntfile.jsに記述

ソースを見てみましょう。  

```
compass: {
  compile: {
    options: {
      config: 'config.rb' // compassの設定ファイルであるconfig.rbを読み込ませる
    }
  }
},
sass: {
  dist: {
    files: {
      // コンパイルされるcssファイル名 : コンパイルもととなるsassファイル
      'css/sample_sass.css': 'css/sample_sass.scss'
    },
    // 上で定義したcompassをタスクに指定。compassはconfig.rbに従いコンパイルします。
    tasks: ['compass']
  }
}
```

以上です。  
compassってなに？config.rbってなんなの？という方はもう一度sassについて勉強してみて下さい。  

次は独自のタスクを作ってみましょう。  

[タスクを作ってみる](https://github.com/official-blue-inc/grunt-curriculum/wiki/%E3%82%BF%E3%82%B9%E3%82%AF%E3%82%92%E4%BD%9C%E3%81%A3%E3%81%A6%E3%81%BF%E3%82%8B)
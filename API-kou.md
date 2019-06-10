# API - kou

## `Charty.new`廃止

互換性のために残していると思うけど消したい。

`.new`でレシーバーのクラス以外のオブジェクトが返ってくるのは紛らわしい。

## `Carty::PlotterAdapter`→`Charty::Backend`

`charty/backends/`にしているから。

## `Charty::PlotterAdapter::Name`→`Charty::Backend.register`

`Chartty::PlotterAdapter.inherited`で継承したら自動登録するよりも明示的に`Charty::Backend.register`を呼んで登録してもらう方がいいんじゃないかな。自動登録にすると複数のバックエンド実装で共有したいアブストラクトバックエンドみたいなやつがあったときに隠せなくなっちゃう。

```ruby
module Charty
  class Gruff < Backend
    register :gruff
  end
end
```

あと、どうせ`Name`を定義しなければいけない（継承するだけの完全自動ではない）ならメソッドを呼んでもいいと思う。

`Name`でいくならせめて`Charty::Backend::Name`→`Charty::Backend::NAME`というように全部大文字にした方がよいと思う。

## `RenderContext`→`Chart`

`RenderContext`で全部の図をサポートするんじゃなくて、`Chart`というベースクラスを作って図毎にクラスを作った方がいいんじゃないかな。

```ruby
module Charty
  class Chart
  end

  class Scatter < Chart
    def plot
      @backend.scatter(...)
    end
  end
end
```

こうすればバックエンドが`case when`しなくてもよくなる。オブジェクト指向言語なら`case when`はできるだけ避けたいところ。

`RenderContext`があってもいいけど、ユーザーには見せたくない。`RenderContext`って本当にコンテキストかな。`Data`だとプロット対象のデータと紛らわしい感じがするから`Source`とかどうかな。`Data`で`#each`でデータを返して、ラベルとかはメタデータとして`Data#x_label`で返すとかもいいかも。

`Chart#@+`を定義して図を合成できるようにしてもよさそう。

```ruby
scatter + bar
```

`Plotter`経由じゃなく、直接オブジェクトを作ってもいいかも。

```ruby
scatter = Charty::Scatter.new(data, ...)
```

## `#render`→`#save`

`plot`は描画で、`render`はファイルに保存は紛らわしいから保存は`save`がいいと思う。

## `configurator.instance_eval`をやめる

気持ちはわからなくもないけど`instance_eval`はコンテキストがわかりにくくなるのでやめた方がよいと思う。せめて、ブロック引数でインスタンスを受け付けるようにしたい。

```ruby
if block_given?
  if block.arity >= 1
    yield(configurator)
  else
    configurator.instance_eval(&block)
  end
end
```

## `to_bar`をやめる

`bar`とかだけで大丈夫。

## ...

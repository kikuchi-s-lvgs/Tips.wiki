# Resource Hints

## とは

- dns-prefetch
- preconnect
- prefetch
- prerender

の総称

要するに、リソースを事前に読み込んでおいたほうがページ遷移したときのパフォーマンス上がるよね？って話。`<link>`で使用される。

導入したページそのもののパフォーマンスが上がるわけじゃなくて、ページ遷移先の表示高速化につながる。

## dns-prefetch

名前解決を事前にしておく。

```html
<link rel="dns-prefetch" href="example.com">
```

## preconnect

オリジンサーバーへのコネクションを事前に貼る。(ハンドシェイクもしちゃう)

```html
<link rel="preconnect" href="//example.com">
<link rel="preconnect" href="//cdn.example.com" crossorigin>
```

## prefetch

事前に画像やCSSでなどのリソースをダウンロードしてキャッシュに格納する。as属性でリソースの種類を指定することで、そのリソースに最適な手段でダウンロードする。あまりにリソースのサイズが大きかったり、ネットワークが遅い場合は実行されない。

```html
<link rel="prefetch" href="//example.com/next-page.html" as="html" crossorigin="use-credentials">
<link rel="prefetch" href="/library.js" as="script">
```

## prerender

指定リンク先のページをダウンロード、DOM構築、JS実行までを事前に行う。CSSアニメーションなどがページロードとともに走る場合は、ソレが表示されないことがある。

prerenderは1つしか指定できない。

```html
<link rel=”prerender” href=”//example.com/next-page.html”>
```

### 注意点

- prefetch/prerenderは、事前に取得したリソース・ページに遷移されなかった場合、無駄な通信をしてしまうことになるのでページ遷移の導線は意識しないといけない。
- 対応しているブラウザを調べておくこと


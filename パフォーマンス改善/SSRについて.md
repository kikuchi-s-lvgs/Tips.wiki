# SSRについて

## SSRのメリット

- SEO対策
  - JSのフレームワークを使用する際は、プリレンダリングが推奨されている
  - 最近のクローラーは、JSを実行できるようになった
  - しかし、100％完全にレンダリングできるとは言えない（保証していない）
  - よって、SSRのほうが確実にJSが実行されていることが断言できてよい
- FirstViewパフォーマンス改善
  - SSRのFV改善といえば、FMPまでを指す
  - それ以降は違うアプローチ

## CSRとの違い

- CSRはFMPとTTIがほぼ同じタイミング
  - つまり、FCPからFMPまでが長い
  - ユーザーからすると、FMPの時点から操作をしようとするのでFMPまでが長いと待ちきれない
- SSRは最初からJSを実行してデータを埋め込んだ状態でHTMLを返すので、FMPまでの時間が短くて済む。

## SSRのデメリット

- HTMLコストが掛かるので、コンポーネントできれいに分割すればするほどコストが掛かる。
- HTML生成がCPUインテンシブタスク（CPU集中）になる

## どうすれば良い？

- HTMLの生成結果をキャッシュする
- FV(above the fold)だけHTMLをレンダリングして返す

ただしこれはどちらもデメリットがあるのでとりあえず採用すればOKとはならない。



## SSR採用ケース

- **FMPまでのパフォーマンスを重視したい場合**
  - 逆にFMPを捨てて、TTIまでを早くすればOKとかであればCSRでもまぁよい
- パフォーマンスに妥協したくない場合
  - 最近のGoogleの指標的にも、LCPが重視されてきているのでUX改善の指標としてはFMP（≒LCP）を捨てるのは後ろめたい
  - FMPからTTIまでが長くなってしまうとストレスを感じる
    - むしろ、まだ表示されていないほうが操作できない感があってましかも？
    - TTIまでを短くするには、CodeSplittingでJSを軽くする・HTTP/2のPushを使って次のリソースを事前にキャッシュするなどが必要。

### FirstViewまでの速度改善で考えるべきポイント

#### ~FirstPaint

- Serverレスポンス改善
- DBクエリチューニング
- ネットワーク改善

#### FirstPaint ~ FCP

- Critical Rendering CSSでの調整(FVに含まれるCSSのみ先に読み込ませるとか？)
- Loading Indicator(ローディングマスク)

#### FCP~FMP

- SSR
  - Fetchせずに最初からデータを埋め込む

#### FMP~Visually ready

- below the foldの画像の遅延読み込み
- 効率的なフォーマット選定

#### Visually ready~TTI

- JS遅延ロード
- JS Code splittingで不要なコード削除
  - 不要なJSを後から必要なときに非同期で読み込む
  - バンドルして不要なJSが混ざっている状態を避ける
  - FMPまではSSRで解決できるが、TTIまでは結局JSをブラウザで実行しなければならないので、実行するJSは小さい方が良い。よってCodeSplittingはSSRにおいても重要である。
  - CodeSplittingについては[こちら](https://qiita.com/seya/items/06b160adb7801ae9e66f)が詳しい
  - Webpack使えばそこまで難しくなさそう？
  - 要するに、すべてを1つにバンドルせずに、Page/Fold/Temporal(初期非表示のモーダルなど)ごとにチャンクを分けておいて、必要なタイミングでimportするということらしい。何でもかんでもとりまimportするのではなく、必要なタイミングで、無名関数で呼び出すのがセオリーぽい。

#### TTI~Fully Loaded

- HTTP/2
- Resource Hints
  - Dns prefetch
  - preconnect
  - prefetch
  - prerender

### 参照

https://speakerdeck.com/yosuke_furukawa/you-need-to-know-ssr
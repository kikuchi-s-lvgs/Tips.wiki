# 開発フローレクチャー

## LMCで使用しているレポジトリのprefix

- tool→開発時やインフラ構築時に使っている
- product→以前はイシュー管理用として使用していた。(zenhubを使っていた)ソースコードの管理はされていない。**今は使用されていない。**
- bootstrap→（DFしか使ってないかも）bootstrapの自社版。class名だけでCSSやJSを当てることができる。ベースのレポジトリは`bootstrap`
- project→各媒体。
- laravel→laravel系のライブラリ。(LMCの要素が強め)
- library→内製ライブラリ。



project-batch→ko/kc/dfすべて込み

Controllerはパスに対して一つ＝画面数だけコントローラーがある。app/pages配下のクラス名とControllerは必ず一致させること。Pages以下は、そのページしか使わないロジック。影響範囲は小さめなのでレビューが適当だったりする。



Models

元になるクラスは、laravel-lvmのapp\modelsにある。同じパスにあるものを継承している。

- Condition→リポジトリに近い=サービスに近い（歴史的背景から名前を変えた）中身はLaravel-lvmの中にある。クエリをクロージャでわたす。Eloquentの機能がファットすぎるので絞っているというニュアンス。
- Properties→エンティティに近い。データモデル。

Services\Models

getter→MaterGetterで呼び出せる（IFを実装している）

MaterGetter→キャッシュに格納している。

Facadeはあんまり作らないほうが良い。

LVM→拡張しがち（速度改善のためとか。）

Library

内製化したものの更なる拡張か、外部らいぶらりがある。

viewDataRegister→

MasterFacade→config/services/master当たりでキーをセット。そこ以降はキーで取得できる。



Services配下は、できるだけ範囲を狭めたいので絞ってる。Model志向か、ページ志向かで別れている。共通処理はModel。検索系はディレクトリからはみ出ている。

バッチ処理は、サーバーのCronでやっている。理由は特にないので改善して良い。→一覧化されていない。Cronの設定見ないとわからない。



hologram→使用しているか確認。Rubyとか消したいから。

updates→消して良い。

scopes→GlobalScopeServicesProvider→EventListener設定。setGlobalScopes

→GlobalScopesは事業所要件に合わせて設定されている。（出ちゃいけないデータが出ないように条件句が設定されている。）

Laravel/search

Eloquentに突っ込む、テーブルに挿入する。

object→ディレクトリはデザイナーが決めていてエンジニアは関与していない。SCSSもしかり。BPに則っている。c→component, p→projects

Datasender→Viewが呼ばれたときにXXXを呼ぶみたいな。

いろいろなページでForm使うからを共通したい→ViewDataRegister/Partial/formAutoHOGEHOGE

検索も。

Generalが全ページ。Partial→特定のページでの処理。



**※xDebugを入れて仕組みを追う**

追うために必要な外部ライブラリ
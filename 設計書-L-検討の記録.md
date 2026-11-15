> このページは [`docs/trade-mod-design.md`](https://github.com/sr2200/AkTradeExpansionMod/blob/main/docs/trade-mod-design.md) から自動で作っています。Wiki で直接編集しても、次に作り直した時に消えます。

## L. 検討の記録【v0.12 記録、すべて決定済み】

保留していた仕様の検討の経緯。どれも決まり、決まった内容は本文（D-4・M章・Q1）に移した。

### L-1. 村のレベルの条件（Q38、v0.29 で決定：採らない）

**決定**：下の案は採らず、今の仕様（D-4：ベッドと村人の数の低い方のレベル）で確定した。村人のいない拠点は村人のレベルが1なので、それ以上には育たない。

案：
- オーバーワールド：市場から半径64ブロック以内に、**村人と紐付いているベッド**（村人が使っているベッド＝ `minecraft:home` POI の占有あり）が1つ以上あることを必須にする。
- ネザー・エンド：ベッドの代わりに**職業ブロック**を使う。村人と紐付いている職業ブロックが1つ以上あることを必須にする。

検討点：
- 条件を満たさない市場の扱い（レベル1のまま／ベッドを数えない／市場として扱わない）。
- プレイヤーの拠点（村人がいない）は条件を満たせないので、D-4「プレイヤーが作った町も家を建てるほど育つ」、銀行が使えるレベル3（E-7）と食い違う。
- ネザー・エンドの測り方（Q27 の「村人の人数」）を、職業ブロックの数に置き換えるのか、人数のまま「職業ブロックが1つ以上」を条件に足すのか。

### L-2. 評判（Q39、v0.29 で決定：M章）

**決定**：作る（M章）。下は検討時の記録。

案：村（市場）ごとに信用値を持つ。

検討点：
- 何で上下するか（取引の量・依頼の達成・期間）、村ごとか「村 × プレイヤー」ごとか。
- 何に効くか。**価格の割引に使う場合**はプレイヤーごとに価格が変わるため、スナップショット（F-2）を人ごとに送る作りに変える必要がある。また割引で買値と売値の差が縮むと、B-6（同じ市場での往復で儲からない条件）が崩れることがあるので、割引に上限が必要。
- 価格以外の効果（依頼の解放、銀行・カードの手数料など）なら、今の仕組みとぶつからない。
- バニラの村人の評判（ゴシップ）とは別のものとする。

### L-3. Mod ID の変更（Q51、v0.28 で実施：C案）

表示名「AK Trade Expansion」に合わせて Mod ID を変えた（C案）。v0.25 では表示名と配布ファイル名だけを変えていた（B案、Q1）。

**決めたこと**
- 新しい Mod ID：`ak_trade_expansion`（アイテムID・ブロックID・データパックの名前空間も同じ。例：`ak_trade_expansion:copper_coin`）
- 管理コマンド：`/tradeex` → `/aktradeex`
- 設定ファイル：`config/ak_trade_expansion.json`（Mod ID から決まる）
- Java のパッケージ名 `com.akf.tradeexpansion` とクラス名は変えない（遊ぶ人には見えないため）。ログの接頭辞 `[TradeExpansion]` もそのまま
- 既存のワールド：**引き継がない**。公開前なので、古い ID のアイテム・ブロック・商人と、市場・銀行の保存データ（`trade_expansion:markets`・`trade_expansion:bank`）・古い設定ファイル `trade_expansion.json` を読み替える処理は入れない。テスト用のワールドは作り直す

**変えた所**

| 区分 | 内容 |
|---|---|
| 設定 | `fabric.mod.json` の `id`・アイコンのパス・Mixin 設定、`TradeExpansion.MOD_ID`、`build.gradle` の `loom { mods { … } }`、`settings.gradle` の `rootProject.name`、Mixin 設定ファイル名（`ak_trade_expansion.mixins.json`・`ak_trade_expansion.client.mixins.json`） |
| 登録するもの | アイテム・ブロック・ブロックエンティティ・エンティティ・メニュー・データコンポーネント・レシピの種類・読み込み条件・パケット・クリエイティブタブ（すべて `MOD_ID` から作るので自動で新しい名前になる） |
| 保存データ | `ak_trade_expansion:markets`、`ak_trade_expansion:bank` |
| リソース | `assets/ak_trade_expansion/`、`data/ak_trade_expansion/`（商品・プロファイルのフォルダも `data/<名前空間>/ak_trade_expansion/goods`・`market_profile` に変更） |
| 中身 | 翻訳のキー（`item.ak_trade_expansion.*` など）、商品定義・プロファイルの ID、タグ（`#ak_trade_expansion:consumables`・`drops_coins`）、レシピと読み込み条件、構造物NBT の中の交易所と商人の ID（`tools/structures/genstall.js` で作り直した） |
| 文書 | 設計書・商品設計書・README・投稿ページの下書き・チェックリスト・`src/dist/README.txt`・`tools/docs/goodslist.js`（改版履歴は当時の記録なので古い名前のまま） |

---

← [[K. 需要（不足品）【v0.12 追加、段階13】|設計書-K-需要]]　｜　[[目次|設計書]]　｜　[[M. 評判【v0.29 追加、Q39】|設計書-M-評判]] →

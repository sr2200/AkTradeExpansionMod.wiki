> このページは [`docs/trade-mod-design.md`](https://github.com/sr2200/AkTradeExpansionMod/blob/main/docs/trade-mod-design.md) から自動で作っています。Wiki で直接編集しても、次に作り直した時に消えます。

## F. データ保存・マルチ対応

### F-1. 永続化

- `SavedData` を **サーバー全体の SavedDataStorage**（`MinecraftServer.getDataStorage()`）に1つ。ID は `ak_trade_expansion:markets`。全次元の市場を保持（各市場が次元IDを持つ）。（確認済：付録A）
  - 定義：`new SavedDataType<>(Identifier, MarketRegistry::new, CODEC, null)`。第4引数（データ変換の種類 `DataFixTypes`）は null。バニラの読み込み処理は null だと例外になるが、Fabric API（`fabric-object-builder-api-v1` の `SavedDataStorageMixin`）が null の時は変換を飛ばすため問題ない。将来データ形式を変える時は `schemaVersion` を見て自前で移行する。
  - **1.0 でこの保存の形のまま固める**（v1.19 で決めた）。市場は RecordCodecBuilder の16項目の上限を避けて `Assortment`・`Growth` に継ぎ足してあるが、作り直すと古いワールドを読む移行が要り、壊す危険の方が大きいので整理しない。1.x の間は項目を消さず、名前と意味を変えない。足す項目は省略可能にして既定値を持たせる（`schema_version` は上げない）。
  - 保存形式は Codec（NBT）。フィールド名は snake_case（`schema_version`, `currency_ratios`, `next_id`, `markets`、市場は `id`, `dimension`, `center`, `origin`, `profile`, `level`, `last_level_check`, `stalls`, `last_update`, `goods`、v0.15 で `naming{name, namer}`（C-4）、v0.14 で `requests`, `last_request_refresh`, `next_request_id`, `shortages`（`goods`・`multiplier`・【v0.78】`sold` のリスト）, `shortage_period`、【v0.78】`vigor`・`shortages_fulfilled`・【v0.90】`vigor_time`（K-2）、商品は `item` と `state{price_factor, pressure, stock, last_trade, history, last_sample_day}`）。v0.14・v0.15 で増えた項目はどれも省略可（無ければ既定値）なので、`schema_version` は 2 のまま。`schema_version` 2（段階7）から商品は**商品ID**（`ak_trade_expansion:bread`）で記録する。フィールド名は互換のため `item` のまま。版1のデータ（アイテムIDで記録）は読み込み時に `minecraft:bread` → `ak_trade_expansion:bread` のように自動で移行する。商品は表示順を保つため Map ではなくリストで保存する。
- 構造：

```
MarketRegistry
 ├ schemaVersion: int
 ├ currencyRatios: int[4]           … E-4 用
 ├ nextId: long
 └ markets: Map<MarketId, Market>
     Market
      ├ id, dimension, center(BlockPos), profileId, origin
      ├ stallPositions: Set<BlockPos>
      ├ level: int, lastLevelCheckGameTime: long   … D-4
      ├ requests: List<Request>, lastRequestRefresh: long, nextRequestId: int   … J章（v0.12、段階13）
      ├ shortages: Map<GoodsId, multiplier>, shortagePeriod: long   … K章（v0.12、段階13）
      ├ name: String?（無ければ自動の名前）, namer: UUID?   … C-4（v0.15）
      ├ lastUpdateGameTime: long
      └ goods: Map<GoodsId, GoodState>
           GoodState { priceFactor(double), X(double), S(double), lastTradeGameTime, history: List<X>（最大14日）, lastSampleDay }   … 基準価格 B は保存せず D-1 の式で計算。history は相場グラフ用（A-4。1日1回、市場の更新時に X を記録）
```
- 【v0.48】雇い人（Q章）も同じ `ak_trade_expansion:markets` に持つ：`next_employee_id`・`employees`（項目は Q-4）。どれも省略可能。
- 【v0.62】`clock_offset`：市場の時計のずれ（tick、B-3。省略時 0）。
- 【v0.74】`signposts`：交易路の道標（次元 `dimension`・座標 `pos` の一覧、C-5。省略時は無し）。
- 【v1.04】`railways`：鉄道（次元 `dimension`・市場 `market_a`・`market_b`・最後に走った市場の時刻 `last_run` の一覧、C-6。省略時は無し）。トロッコには `ak_trade_expansion:rail_departure`（最後に通った駅の市場 `market`・ゲームの時刻 `game_time`）を Fabric のデータアタッチメントで保存する。
- 【v1.25】市場の `residents`：名前の付いた住人の一覧（Z-1。省略時は無し）。1人ごとに `entity`（村人のエンティティの UUID）・`name`（名前の番号）・`from`（引っ越してきた元の市場。省略時 -1 ＝遠くから）・`arrived`（来た市場の時計の時刻）・`cause`（`inn`・`shortage`・`moved`）・`settled`（取引をして定住した、Z-2。省略時 false）・`id`（住人そのもの。引っ越してもそのまま。省略時は `entity`、Z-3）・`favorite`（好きな品の商品 ID）・`bonds`（プレイヤーごとの仲：`player`・`points`・`since`（市場の時計の時刻）・`gift_day`（最後に贈り物をした日）・`rewarded`（お礼を渡した段階））・`request_day`（最後に頼みごとをした日）。ほかに `departed`（読み込まれていない間に出ていった村人の UUID の一覧）・`arrivals`（この市場へ向かっている住人。項目は `residents` と同じ）・`moves`（最近この市場へ引っ越してきた記録：名前 `name`・元の市場 `from`・日 `day`。7日分）・`free_beds`（最後に規模を測った時のベッドの数 − 村人の数。省略時 -1 ＝まだ測っていない）。どれも省略可能。
- 【v1.35】市場の `discovery`（村を見つけた人：`player`・`name`・`day`、AB-4）と `feats`（冒険のニュース：`kind`・`player`・`day`・`structure`、AB-5）。依頼の `adventure`（`kind`・`target`・`done`・`kills`、AB-2。【v1.38】`kind` に `relic`、持ち帰る品 `relic`、AB-10。【v1.58】`kind` に `escort`、`escort`：`destination`・`trader`・`ambushes`、AB-17。【v1.43】おまけの品 `bonus`：`item`・`quantity`・`reward`、AB-10）。【v1.36】依頼の `relief`（`given`：`player`・`name`・`count` のリスト、AB-7）。【v1.59】市場の `auction`（競り：`item`・`value`・`start_day`・`end_day`・`bid`・`bidder`・`bidder_name`・`bidders`・`guild`・`limit`・`guild_bid`・`answered_day`・`ended`・`delivered`、AE章）、`feats` の種類 `relief`（【v1.56】作業目標の完成 `work_goal`、AC-5。【v1.58】行商人の護衛 `escort`、AB-17）。【v1.40】市場の `frontier`（近くの危険な構造物の ID。調べて無かった時は空の文字列、AB-11）と `museum`（博物館に飾った品の ID のリスト、AB-12）。【v1.48】市場の `village_work`（職業の ID のパス → 村人のレベルの合計、AC-1）。【v1.49】市場の `village_skilled`（職業の ID のパス → レベル4以上の村人の数、AC-2）。【v1.50】市場の `village_people`（無職を含む村人の数、AC-3）。【v1.51】市場の `cart_day`（最後に荷車を出した日）と `cart`（最後の行き来：`day`・`partner`・`sent`・`received`、AC-4）。【v1.52】市場の `work_sites`（作業目標の ID → 作業場のレベル）と `work_goal`（今の作業目標：`id`・`level`・`posted`・`given`・`coins`・`helpers`、AC-5）。どれも省略可能。村人の側は名前（カスタム名）とエンティティのタグ `ak_trade_expansion.resident` を持つ。
- 【v1.69】市場の `feats` に種類 `survey`（`structure` は土地の次元）と、測量した新しい土地のチャンクの数 `amount`（省略可、無い時は 0）。
- 【v1.54】市場の `settlement`（開拓の許可状で作った市場：`founder`・`name`・`founded`：作った日・`rolled`：最後に旅の人を判定した日・`grown`：本当の市場になった日。まだ開拓地なら `grown` は無い、AD章）
- 【v1.08】市場の `station_blocks`：その市場の駅のブロックの座標の一覧（C-8。省略時は無し）。送り状の中身はアイテムのデータコンポーネント `ak_trade_expansion:waybill`（C-7）。
- 【v1.61】雇い人の探検家（Q-7）：`role` に `explorer`、持ち帰った品 `finds`（アイテムの一覧、省略可）。【v1.68】預かった食料 `food`（同じ形、省略可）、様子に `no_site`。
- 【v1.60】遺物の出土の記録はアイテムのデータコンポーネント `ak_trade_expansion:provenance`（`site`・`day`・`dimension`・`x`・`z`、AB-19）。
- 【v0.66 で整理】上の図より後に足した市場の項目（どれも省略可能で、`schema_version` は 2 のまま）：`measured_level`（N-3）、`shelved`（D-4）、`specials`・`special_day`（D-5）、`reputation`・`bonus_specials`（M章）、`development`・`development_since`・`contributors`・`facilities`・`facility_donations`・`markers`（N-7）、`trends`・`trend_period`（P章）、`rival_day`（O-6）、`rerolls`（D-1、v0.77。`market reroll` の回数）。ワールド全体の項目：`rival_day`・`next_campaign_id`・`campaigns`（O-6）、`next_employee_id`・`employees`（Q-4）、`clock_offset`。保存の往復は `MarketCodecTest` で確かめる。
- 書き込み：取引時に `setDirty()`。保存はバニラの自動保存に任せる。
- 【v0.9】銀行口座は別の SavedData `ak_trade_expansion:bank`（サーバー全体に1つ）：`accounts: Map<UUID, Account>`、`Account { balance: long, cardNumber: int }`。財布の残高はアイテム側（データコンポーネント）に持つので、保存データには入らない。
- 【v0.82】`rain`：オーバーワールドの最近の雨（ゲームの日 `day`・その日に降っていた tick `ticks` の一覧。今日と前の2日分だけ残す、U-1。省略時は無し）。市場には `last_visit`（O-3）と `rain_multiplier`（U-2）。どちらも省略可能。
- 【v0.96】`event_day`・`next_event_id`・`events`：市場イベント（V-3）。`event_day` は最後にイベントを選んだ市場の時計の日、`events` は1件ごとに `id`・`event`（定義の ID）・`market`（中心の市場）・`goods`（動かす商品）・`start_day`・`end_day`（この日は含まない）・`multiplier`（中心の倍率）。市場には `event_multipliers`（商品ごとのイベントの B の倍率 `goods`・`multiplier`、V-4）。どれも省略可能で、無い時はイベントなし。
- 【v0.81】商人の手帳の帳簿は別の SavedData `ak_trade_expansion:ledger`（サーバー全体に1つ）：プレイヤーごとの仕入れ値・日ごとの記録・日報を出した日・日報を止めたか・価格メモ（項目は T-5）。【v1.09】図鑑の `seen_goods`、商人の位の `volume`・`requests`・`markets`・`rank`（W-1・W-2。どれも省略可能で、無い時は残っている記録から始める）。【v1.31】店の棚の `shop_takings`・`shop_customer_items`（AA-5。省略可能、無い時は 0）。
- 【v1.62】測量した地図の買い取り（AB-20）で売った土地は別の SavedData `ak_trade_expansion:surveys`（サーバー全体に1つ）：`regions`（次元 `dimension`、32 × 32 チャンクの区画の `x`・`z`、売ったチャンクのビット `bits`（long 16個））。無い時は空。
- 【v1.71】遠征（AB-22）の記録は別の SavedData `ak_trade_expansion:expeditions`（サーバー全体に1つ）：資源ワールドの次元ごとに今の世代の番号・見つけた構造物と人・地図を渡した依頼、まだ市場に知らせていない発見。【v1.74】その世代の野営地の市場の ID（省略可能な `camp`、AB-24）。世代の番号が変わったら、その次元の前の記録は捨てる。依頼の `adventure` には省略可能な `dimension`（行き先の次元）。
- 【v1.75】資源ワールドの落とし物（AB-25）は別の SavedData `ak_trade_expansion:recoveries`（サーバー全体に1つ）：次の番号 `next_id` と、死んだ1回分ごとの `claims`（`id`・`player`・`dimension`・`generation`・`pos`・`kept`（回収屋が預かっているか）・`entities`（落ちているアイテムの UUID）・`items`・`fee`）。預かっている物はここにしか無い。
- 【v1.65】市場の `antique_day`（目利きが最後に骨董品を買った日）と `antiques_sold`（その日に買った数）。どちらも省略可能（AB-21）。
- 【v1.17】宝くじは別の SavedData `ak_trade_expansion:lottery`（サーバー全体に1つ）：今の回・次の抽選の日・1等の積み立て・今の回に売れた枚数と番号ごとの枚数・抽選した回の記録（項目は X-4）。
- 【v1.18】商会の株は別の SavedData `ak_trade_expansion:stocks`（サーバー全体に1つ）：株価を動かした最後の日・商会ごとの株価と14日の記録・見ている商会の動きの成績・株価に効かせた市場イベント（v1.24）・商会ごとの取引高（v1.24）・プレイヤーごとの持ち株（項目は Y-3）。
- 交易所ブロックエンティティは `market_id`（未割当は `-1`。自然生成品は最初の右クリックまで未割当、A-3）と `origin`（`natural`/`crafted`。v0.4.1 で追加、段階8で実装済み。割り当て直しの判定に使う。保存されていない古い屋台は A-3 のとおり補う）を保存。【v0.16、段階10】紐付いた商人NPCの UUID（`trader`）も保存する。商人NPC 側は `market_id`・紐付いた交易所の座標 `stall`（①④のみ）・`link_nearby_stall`（村の建物で置かれ、まだ紐付けていない印）を自分のエンティティデータに持つ（保存データには入らない）。
- 【v1.28】店の棚（AA章）は SavedData ではなくブロックエンティティに持つ：`Items`（9枠の品）、`listings`（枠ごとの `price`・`follow`・`ratio`・`carry`・`sold`・`priced_for`）、`owner`（UUID）・`owner_name`・`till`（売上）・`last_update`（市場の時計）・`unseen_items`・`unseen_takings`。どれも省略可能。
- データパックで定義が消えた商品は状態を残したまま「非表示」にする（再追加で復活）。

### F-2. サーバー・クライアント同期

**原則：取引の成否と状態の変更はすべてサーバー。クライアントはサーバーと同じ式でプレビューを計算して表示するだけ**（確定はサーバーの再計算で行う）。シングルでも内部サーバーで同じ処理が走るので分岐不要。

| パケット | 方向 | 内容 | 送るタイミング | 状態 |
|---|---|---|---|---|
| `VersionCheck` | S→C → C→S | 通信の版 `PROTOCOL`（パケットの形を変えた時だけ上げる番号）, Mod の版（文字、知らせる文のためだけ） | 入る時の configuration の段階（v1.19、1.0 から）。サーバーが送り、クライアントが自分のを返すまで入るのを待たせる。番号が違えば「このサーバーの AK Trade Expansion は X で、あなたのは Y です」で切断する。この通信を受けられないクライアント（Mod が無い・1.0 より前の版）は「このサーバーには AK Trade Expansion X が必要です」で切断する。文は言語ファイルに無くても出るよう英語の代わりの文を付ける | 実装済み |
| `MarketSnapshotS2C` | S→C | 【v0.29】**見ている人ごと**に作る（評判の効果を入れた商品パラメータ・評判の掘り出し物の出し分け・依頼の報酬と納品可否・評判の情報）。 市場ID、中心座標、サーバーの時刻（`recovery.clock` の時計、B-3）、全商品の（**確定済みパラメータ** B・τ・s・T・Scap・r・Vmin・Vmax・c・H（c・H は v0.14.1、B-3）, X, S, 商品ID, アイテムID, 取引単位 unit, 買える・売れる, 不足品の印（K章）, `components` を解決した付加情報と減額買取の可否（D-2・A-4）, 直近14日の X の記録（相場グラフ、A-4））、依頼の一覧（J章）と市場レベル（v0.11：銀行タブを出すかの判定に使う。画面タイトルは屋台の表示名「市場名（レベル名）」として送る、C-4）。【v0.79】学舎の見立て `OutlookView`（学舎があるか・品不足と流行の残り日数、N-4）。【v1.25】発展の情報に住人の一覧 `ResidentsView`（見ている人との仲を含む、Z-4）。【v1.40】前線の市場の構造物 `frontier`（前線でなければ空）と、商品ごとの補給品の倍率 `frontierMultiplier`（AB-11。`VersionCheck.PROTOCOL` を 7 にした）。【v1.47】商品ごとの持ち帰りの得意品の倍率 `haulMultiplier` と理由 `haulReason`（AB-16。`PROTOCOL` を 11 にした）。【v1.48】商品ごとの村人の仕事による入荷の倍率 `workMultiplier`（AC-1。`PROTOCOL` を 12 にした）。【v1.49】村の特徴 `villageTrait` と商品ごとの村人の仕事による値段の倍率 `workPriceMultiplier`（AC-2。`PROTOCOL` を 13 にした）。【v1.50】商品ごとの村人の買い物の1日の量 `shoppingPerDay` と値段の倍率 `shoppingPriceMultiplier`（AC-3。`PROTOCOL` を 14 にした）。【v1.51】最後の荷車の行き来 `cart`（相手の名前・運んだ数・持ち帰った数・何日前、AC-4。`PROTOCOL` を 15 にした）。【v1.52】発展の情報 `DevelopmentView` に今の作業目標 `goal` と作業場の一覧 `sites`（AC-5。`PROTOCOL` を 16 にした） | 画面を開いた時／その市場（と波及先）が変化した時に、その市場の画面を開いている全員へ／取引失敗時に本人へ | 実装済 |
| ~~`MarketDeltaS2C`~~ | — | — | — | 作らない（Q19。全体スナップショットの再送で十分） |
| `TradeRequestC2S` | C→S | 市場ID, 商品ID, 方向（buy=true/false）, 数量（取引単位の数）, 期待合計額, カード払いか（v0.11）, Shift で全数か（v0.14。true の時だけ数量の上限が `trade.maxPerTransaction` ではなく 2,304） | 購入/売却ボタン | 実装済 |
| `SellAllC2S` | C→S | 市場ID, 商品ごとの（商品ID・単位の数）, 確認の枠に出した合計, カード払いか | 「まとめて売る」の確定（v0.32、A-4）。結果は `TradeResultS2C`（数量はアイテムの個数の合計） | 実装済 |
| `TradeResultS2C` | S→C | 結果コード（B-5）, 方向, 数量, 合計額（成功時は取引額、`PRICE_CHANGED` 時はサーバーの再計算額、その他の失敗時は 0） | 取引処理後 | 実装済 |
| `ExchangeRequestC2S` / `ExchangeResultS2C` | C→S / S→C | 市場ID, 下側のコイン種, 方向（まとめる／崩す）, 枚数（上位のコインの枚数） ／ 結果コード | 両替タブのボタン | 実装済（段階11） |
| `MintRequestC2S` / `MintResultS2C`（v0.74） | C→S / S→C | 市場ID, 金属（0 銅ブロック・1 鉄ブロック）, 回数（1〜64、1回9個） ／ 結果コード, 鋳造した価値 | 両替タブの鋳造所の「9個」「全部」（N-4）。スナップショットの `MintView`（鋳造所があるか・金属ごとのブロック・1回の価値・使えるか）で表示する | 実装済 |
| `BankRequestC2S` | C→S | 市場ID, 操作（預け入れ／引き出し／カード発行／【v1.17】定期くじを買う／スクラッチを買う／【v1.42】古い金貨を換金する）, 金額（くじは枚数、換金は枚数で 0 なら全部） | 銀行タブのボタン | 実装済 |
| `LotteryS2C`（v1.17） | S→C | 宝くじが ON か, 2種類の値段, 今の回, 抽選まであと何日, 1等の積み立て, 2等・3等の賞金, スクラッチの賞金, 前の回の当選番号・1等の賞金と本数 | 画面を開いた時／銀行タブの操作の後に本人へ（X-4） | 実装済 |
| `StocksS2C` / `StockRequestC2S`（v1.18） | S→C / C→S | 株が使えるか, 手数料, 上限, 商会ごとの株価・前の日の株価・14日の株価・持ち株・買った代金・進んでいる動き・株価に効いているイベント（v1.24）・今日とふだんの取引高（v1.24） ／ 市場ID, 商会ID, 買うか売るか, 数（売る 0 は全部） | 画面を開いた時・株の操作の後に本人へ ／ 銀行タブの株のボタン（Y-3） | 実装済 |
| `CoachS2C` / `CoachRideC2S`（v1.08） | S→C / C→S | 開くか, 閉じるか, 結果コード, 乗り場の市場 ID と名前, 行き先（市場 ID・名前・中心の差 dx/dz・距離・鉄道か・運賃）, 持っている商品の値段と運賃の上乗せ, 荷箱を持っているか, あと何秒で乗れるか, 有効なカードがあるか ／ 行き先の市場 ID, 画面の運賃, カード払いか | 駅のブロックの右クリック ／ 乗合馬車の画面の「乗る」（乗り場から 8 ブロック以内、C-8）。断られた時は新しい `CoachS2C`、乗れた時は閉じる `CoachS2C` | 実装済 |
| `ShopBuyS2C` / `ShopBuyC2S`（v1.29） | S→C / C→S | 棚の座標, 店が ON か, 有効なカードを持っているか, 口座の残高, ここでのカード手数料の割合, 売り物（枠・品（数が在庫）・1個の値段）, 前の買い物の結果の文と成功か ／ 棚の座標, 枠, 品の ID, 数, 1個の値段, カードで払うか | 買う画面を開いている間、棚が変わるたびと買った後（AA-4）／画面のボタン。サーバーは開いている買う画面の棚か・持ち主でないか・距離・枠と数の範囲・品と値段が画面と同じかを確かめる。`VersionCheck.PROTOCOL` を 3 にした | 実装済 |
| `ShopS2C` / `ShopRequestC2S`（v1.28） | S→C / C→S | 棚の座標, 店が ON か, 市場の中か, 市場名, 市場のレベル, `shop.dailyBudget`・`feeRate`・`maxPriceRatio`, 売上, 枠ごとの（値段・相場に合わせるか・割合・1個の相場（0 は分からない）・市場で扱う品か・売れた数） ／ 棚の座標, 操作（値段を決める・売上を受け取る）, 枠, 値段, 相場に合わせるか | 店の画面を開いている間、棚が変わるたびに（AA-3）／画面のボタン。サーバーは開いている画面の棚か・持ち主か・距離・枠と値段の範囲を確かめる。`VersionCheck.PROTOCOL` を 2 にした | 実装済 |
| `NotebookS2C` / `NotebookRequestC2S`（v0.81） | S→C / C→S | 開くか, 日報を受け取るか, サーバーで日報が有効か, 今日, 日ごとの記録, 価格メモ ／ 操作（日報を受け取る・受け取らない） | 商人の手帳を使った時／手帳の日報のボタン（インベントリに手帳がある時だけ受け付ける）。【v0.85】書見台から開いたか ／ 書見台から取る（書見台の近くなら手帳が無くても受け付ける）。【v1.09】商人の位（有効か・位・今の数・位ごとの条件と特典の文）と図鑑（分類ごとの品・記録したか・見かける市場）、W-1・W-2。T-5。【v1.69】地図（AB-20）：地図を買い取るか・今いる次元・真ん中の位置・売られたチャンクの数・周りの 32 × 32 チャンクの区画（横 13 × 縦 7 区画まで、売られた土地のある所だけ）。【v1.70】開拓地におすすめの場所（位置と理由。許可状を持っている時だけ、AD-4） | 実装済 |
| `AccountS2C` | S→C | 銀行残高, 有効なカードを持っているか, 直前の銀行操作の結果 | 画面を開いた時／取引・銀行操作の後に本人へ | 実装済 |
| `WalletWithdrawC2S` | C→S | どちらの手か, コイン種, 枚数 | 財布の画面で取り出す | 実装済 |
| `VillagerPricesS2C` | S→C | 村人の取引画面のID, 取引ごとのコインの代金（コイン化しない取引は -1）, 【v1.15】取引ごとにコインの代わりに払えるエメラルドの数（0 はコインだけ）, カードで使える口座の残高（有効なカードが無ければ -1、v1.14）, カードの手数料が無いか（近くに銀行の建物、v1.14） | 村人・行商人の取引一覧を送る時（v0.20、段階14a、H-3） | 実装済 |
| `ConfigSyncS2C` | S→C | G章「クライアントに同期する値」（v0.11：財布の容量・銀行タブの市場レベル・カード手数料も。v0.29.1：預金の利率と上限も。v0.59：両替の手数料も。v0.62：市場の時計のずれも。【v1.42】銀行の古い金貨の引き取り値も。【v1.63】遺跡の品をその遺跡の物だけ数えるか（`adventure.relicProvenance`・`relicProvenanceRadius`、AB-10）も） | ログイン時／`/aktradeex reload` 時／`/aktradeex clock advance` 時 | 実装済 |
| `BoardRequestC2S` / `BoardS2C` | C→S / S→C | 市場ID ／ 近くの市場ごとの（ID・表示名「名前（レベル名）」（v0.15、C-4）・相対座標 dx/dz（方角と距離はクライアントで計算）・中心座標（v0.34、地図への登録用）・商品の価格と在庫・不足の印・お買い得の割合（v0.24、今いる市場と比べて安く買える％・高く売れる％）・交易路（v1.07、省略可能：鉄道か・連動の割合・あと何日・弱まっているか））・実際に使った半径（v0.59、`board.radius` × 酒場の倍率。市場が無い時の案内に出す）・【v1.25】住人の引っ越しの一覧（名前・元の市場名・行き先の市場名・行き先の ID と相対座標・何日前、Z-2）・【v1.35】冒険のニュースの一覧（種類・名前・構造物の名前・市場名・市場 ID・相対座標・何日前、AB-5） | 掲示板タブを開いた時 | 実装済（段階13） |
| `TradableItemsS2C`（v0.47） | S→C | 市場で扱う品の ID の一覧（どれかの商品定義が買う・売る品） | 参加した時・データパックの再読み込みの後・`/aktradeex reload` の後 | 実装済（I章） |
| `PriceLookupC2S` / `PriceLookupS2C`（v0.47） | C→S / S→C | 品の ID ／ 品の ID・半径（`board.radius`）・市場ごとの（ID・表示名・距離・プレイヤーからの dx/dz・単位・買値・売値（-1 は不可）・在庫・品不足の印）。近い順に最大5つの市場 | レシピ表示 Mod の「市場の相場」のページを表示している間（5秒ごと） | 実装済（I章） |
| `StaffRequestC2S` / `StaffS2C`（v0.48） | C→S / S→C | 市場ID・操作（一覧・行き先・雇う・設定・休ませる・お金と品の出し入れ・解雇）・雇い人の番号・品・行き先・数・買値の上限・売値の下限・金額・カード払い ／ 操作の結果・雇う条件と費用・自分の雇い人の一覧（様子・所持金・荷・合計・最近のできごと）・ここで雇える品・行き先の一覧（名前・方角・距離・今の売値）。行き先と雇い人ごとに、港による移動時間の倍率と見張り塔による事故の確率の倍率（v0.59、目安の表示に使う。移動時間は `StaffMath.travelTicks` をサーバーと共通で使う）。【v0.79】学舎のある市場では、品を決めた運び屋の行き先ごとに学舎の見立て `Outlook`（その品の品不足・流行・商会の動きと残り日数、N-4。【v1.05】市場イベントの名前・倍率・残り日数も、V-5）。【v1.61】操作に `HIRE_EXPLORER`（品に遺跡の構造物 ID）、`StaffS2C` に遺跡の一覧 `sites` と条件に探検家の契約金・1日の食料・休む日数・持てる数（Q-7） | 「雇い人」タブを開いた時・開いている間5秒ごと・操作した時 | 実装済（Q章） |
| `QuestDeliverC2S` / `QuestResultS2C` | C→S / S→C | 市場ID, 依頼の番号, カード払いか,【v1.43】おまけの品も納めるか（AB-10） ／ 結果コード, 種類（納品・荷箱の受け取り・荷箱の届け、v0.35。【v1.35】冒険の依頼の報告。【v1.36】救援の依頼に届けた）, 金額（報酬・払った保証金・受け取った報酬＋保証金）, 届けた荷箱の数（【v1.36】救援では届けた数） | 依頼タブの「納品する」（【v1.35】冒険の依頼では「報告する」、AB-2。`VersionCheck.PROTOCOL` を 4 にした。【v1.36】救援の依頼では持っている分だけ届ける、AB-7。依頼に `relief` を足し、`PROTOCOL` を 5 にした。【v1.38】遺跡の品の依頼では持っている品を取って報告する、AB-10。冒険の依頼に `relic` を足し、`PROTOCOL` を 6 にした。【v1.43】探検の依頼のおまけの品、`PROTOCOL` を 9 にした。【v1.44】種類に地図屋で地図を買った `BUY_MAP`、AB-14） | 実装済（段階13） |
| `QuestAcceptC2S` | C→S | 市場ID, 依頼の番号, カード払いか（v0.35） | 「依頼を受ける」（v0.29、J章・M章）。輸送依頼では「荷箱を受け取る」（保証金を払う、v0.35、J-2）。結果は輸送依頼の時だけ `QuestResultS2C` で返す | 実装済 |
| `MapBuyC2S`（v1.44） | C→S | 市場ID, 構造物の ID, 画面に出ていた値段, カード払いか | 依頼タブの地図屋の「地図を買う」（AB-14）。値段が変わっていれば `PRICE_CHANGED`、売れてしまった・日が変わった品は `NOT_AVAILABLE`。結果は `QuestResultS2C`（種類 `BUY_MAP`、金額は払った値段）。スナップショットに `maps` を足したのと合わせて `VersionCheck.PROTOCOL` を 10 にした | 実装済 |
| `MapSellC2S`（v1.62） | C→S | 市場ID, 売るか（false は見積もり）, 画面に出ていた合計, カードで受け取るか | 依頼タブの「測量した地図の買い取り」（AB-20）。見積もりは `MapAppraisalS2C` で答える。売る時、合計が変わっていれば `PRICE_CHANGED`、製図家がいない・売れる地図が無い時は `NOT_AVAILABLE`。結果は `QuestResultS2C`（種類 `SELL_MAP`、金額は受け取った額、数は枚数）と、もう一度の見積もり。スナップショットに `survey` を足したのと合わせて `VersionCheck.PROTOCOL` を 22 にした | 実装済 |
| `MapAppraisalS2C`（v1.62） | S→C | 市場ID, 地図の枚数, 新しい土地のチャンク, 合計, 【v1.69】遠さと次元の倍率（チャンクで平均した値、合計に入っている） | 持っている地図の見積もり（AB-20） | 実装済 |
| `AntiqueSellC2S`（v1.65） | C→S | 市場ID, 売るか（false は鑑定）, 画面に出ていた合計, カードで受け取るか | 依頼タブの「骨董品の鑑定」（AB-21）。鑑定は `AntiqueAppraisalS2C`、売った結果は `QuestResultS2C`（種類 `SELL_ANTIQUES`）で答える | 実装済 |
| `RecoverC2S`（v1.75） | C→S | 市場ID, 預かっている物か（false は落ちている物の回収を頼む）, 画面に出ていた手数料, カード払いか | 依頼タブの「落とし物」（AB-25）。手数料か状態が変わっていれば `PRICE_CHANGED`、何も無い・探している間は `NOT_AVAILABLE`。結果は `QuestResultS2C`（種類 `RECOVER`、金額は払った手数料、数は受け取った個数。回収を頼んだ時は 0）。スナップショットに `recovery`（預かり中か・探しているか・個数・手数料・始めの4種）を足したのと合わせて `VersionCheck.PROTOCOL` を 29 にした | 実装済 |
| `AntiqueAppraisalS2C`（v1.65） | S→C | 市場ID, 買い取る数, そろいの数, 合計, 今日あと何個買うか | 持っている骨董品の鑑定（AB-21） | 実装済 |
| `AuctionBidC2S`（v1.59） | C→S | 市場ID, 競りの市場, 画面に出ていた最高値, 入札額, カード払いか | 掲示板の競りの「入札」「上乗せ」（AE章）。入札額は次の最低額〜その2倍。値が変わっていれば `PRICE_CHANGED`、自分がいちばん高ければ `AUCTION_LEADING`、半径の外・終わった競りは `NOT_AVAILABLE`。結果は `QuestResultS2C`（種類 `BID`）と新しい `BoardS2C`（`lots` を足した）。`VersionCheck.PROTOCOL` を 20 にした | 実装済 |
| `CargoDeliverC2S` | C→S | 市場ID, カード払いか | 依頼タブの「荷箱を届ける」（v0.35、J-2）。インベントリにあるこの市場あての荷箱をすべて届ける。結果は `QuestResultS2C` | 実装済 |
| `DevelopmentRequestC2S` / `DevelopmentResultS2C` | C→S / S→C | 市場ID, 操作（コインの寄付・資材の寄付・建てる・杭をもらう・【v0.86】段階を上げる（金額が方向）、N-11・【v1.52】作業目標に資材を入れる `GOAL_ITEMS`・コインを入れる `GOAL_COINS`、AC-5）, 金額, 建物のID, カード払いか ／ 結果コード, 操作, 金額または個数, 増えた・使った発展度 | 「発展」タブ（v0.37、N-6）。スナップショットには発展度・寄付した人・建物の一覧など（`DevelopmentView`、N-7）を足した | 実装済 |

- 【v0.9】`TradeRequestC2S` に支払い方法（カード／現金）を追加した（段階12、実装済）。カードを選んだのに有効なカードが無い時は新しい結果コード `CARD_INVALID`。

- **価格はクライアントでも計算する**（v0.4 で変更）：スナップショットは価格そのものではなく、計算に必要な値を送る。クライアントは共通コードの `PriceModel` で買値・売値・合計・最大数量を計算し、時間による回復も「スナップショットのゲーム時刻 → 自分のゲーム時刻」の差で計算する。これによりプレビュー額とサーバーの計算額が一致する（境目のずれについては A-4）。
- 画面は `AbstractContainerMenu` ＋ `ExtendedMenuType`（`fabric-menu-api-v1`。開く時に `OpenData(市場ID, 屋台の座標, 商人のエンティティID)` を渡す。交易所から開いた時は商人のIDが -1。【v0.16、段階10】商人NPCから開く場合は画面の有効性を商人で判定する（商人が生きていて `trade.maxDistance` 以内、A-5）。メニューはプレイヤーインベントリと売却スロット1枠を持つ（v0.14、A-4）。（確認済：付録A）
- サーバー側で必ず検証：プレイヤーが開いている画面の市場IDが要求と一致、屋台が存在し `trade.maxDistance`（既定8）以内、数量が 1〜`trade.maxPerTransaction`（Shift で全数の時は 2,304）、アイテム実在（B-5 の結果コード参照）。
- 同時取引：サーバーのメインスレッドで処理するので排他は不要。Fabric の `ServerPlayNetworking` の受信処理は最初からサーバースレッドで呼ばれるため、`server.execute()` は不要（Fabric の仕様からの判断で、実機では未確認）。
- 経済ログ：`[TradeExpansion] Steve SELL minecraft:diamond_sword x10 @market#12 total=5,517c`（設定 `log.trades`。金額は3桁区切り。カード払いの時は末尾に ` (card)`）。

---

← [[E. 通貨|設計書-E-通貨]]　｜　[[目次|設計書]]　｜　[[G. 設定項目一覧|設計書-G-設定項目一覧]] →

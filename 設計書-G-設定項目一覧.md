> このページは [`docs/trade-mod-design.md`](https://github.com/sr2200/AkTradeExpansionMod/blob/main/docs/trade-mod-design.md) から自動で作っています。Wiki で直接編集しても、次に作り直した時に消えます。

## G. 設定項目一覧

ファイル：`config/ak_trade_expansion.json`（サーバー側。クライアントには表示用に必要な値のみ同期）。`/aktradeex reload` で再読込。

**設定画面（v0.10、Q35）**：Mod Menu の Mod 一覧で AK Trade Expansion の「設定」ボタンを押すと、YetAnotherConfigLib（YACL）で作った設定画面が開く。

- 画面はカテゴリごとのタブに分ける：「通貨」「価格」「商品」（v0.27：「追加の商品と消耗品」画面を開くボタン）「回復」「距離」「市場」「財布」「銀行」「取引」「掲示板・依頼・需要」（v0.14。商人・村人の項目もここに置く）「評判」（v0.29）「村の発展」（v0.36）「雇い人」（v0.48）「その他」（生成・ログ・管理・バニラをまとめる）「表示」。消耗品の一覧（`consumables.*`）は「商品」タブから開く画面で編集する（v0.14.2 は「回復」タブ、v0.27 で移動）。各項目に説明文と範囲を出す。範囲外の値は入力できないようにする（YACL の入力欄の範囲指定）。
- 保存すると `config/ak_trade_expansion.json` に書き込む。**シングルプレイ**では内部サーバーが同じファイルを使うので、保存した時点で反映する（`/aktradeex reload` と同じ処理を呼ぶ）。
- **マルチプレイに接続中**は、サーバー側の項目を「サーバーの値（変更不可）」として灰色で表示し、クライアント側の項目（`client.*`）だけ変更できる。サーバーの設定を変えるには、サーバーの `config/ak_trade_expansion.json` を編集して `/aktradeex reload` を実行する。
- **依存関係**：Mod Menu と YACL は任意の依存（`fabric.mod.json` の `suggests`）。入っていない環境でも Mod は動き、設定画面の代わりに設定ファイルを直接編集する。コードは Mod Menu の `modmenu` エントリーポイント（`ModMenuApi`）から YACL を呼ぶ形にし、YACL が無い時はクラスを読み込まないようにする（読み込むとクラッシュするため）。
- **対応版**：YACL `3.9.7+26.3-fabric`（maven.isxander.dev）、Mod Menu `21.0.0`（maven.terraformersmc.com）。どちらも公式の Maven で 26.3 向けを確認済み（段階8）。`build.gradle` では `compileOnly` ＋ `localRuntime`（開発時だけ読み込み、配布物には含めない）。
- 価格・相場など一部の項目は、変えると既存の市場の価格がすぐ変わる。設定画面の説明文でその旨を示す。

> **実装状況**：設定ファイルは段階8で実装済み。JSON はカテゴリごとのオブジェクトで、キーは下表のとおり（例：`{"recovery": {"halfLifeDays": 2.0}, "trade": {"allowCreative": false}}`）。初回起動時に全項目を既定値で書き出す。書かれていない項目は既定値、範囲外の値は範囲内に直して警告ログを出す（ファイル全体を捨てない）。【v0.67】ファイルは保存するまで書き直さないので、前の版の**既定値**が残っていることがある。既定を変えた項目のうち必要なものは、読み込む時に古いファイルを見分けて新しい既定に読み替える（`ConfigManager.migrate`。今は `development.siteSearchLimit` だけ：`siteRadiusPerLevel` が無いファイルで 256 なら 4096 にして情報ログを出す）。`/aktradeex reload` か設定画面の保存で読み直す。表の中の項目はすべて実装済み（v0.31。初回支給とネザー連動を実装して、値だけの項目は無くなった）。掲示板・依頼・需要・商人・村人（`board.*`・`quest.*`・`demand.*`・`trader.*`・`villager.*`）の項目は v0.14 で設定ファイルと設定画面（「掲示板・依頼・需要」タブ）に追加した。v0.27 で「商品」タブを追加し、「追加の商品と消耗品」画面（Q53）を開けるようにした。この画面はアイテムのアイコン一覧（名前・IDで検索）・選んだアイテム・基準価格の入力欄・登録済みの一覧からなり、「追加の商品」「消耗品に追加」「消耗品から除外」の3つを切り替える。「完了」で `goods`・`consumables` だけを設定ファイルに書いてすぐ読み直す（ほかのタブの未保存の変更は書かない）。リモートのサーバーにつないでいる間は開けない。【v0.71】タイトル画面（ワールドに入っていない時）も開けない（アイコンを描くアイテムのデータがワールドを読み込むまで無く、開くとゲームが落ちていた）。`trade.bulkDiscounts` は設定ファイルにある段階の数だけ「取引」タブに出る（段階の追加・削除は設定ファイルで行う）。

**クライアントに同期する値（段階8で実装）**：クライアントはプレビューを自分で計算する（F-2）ため、次の値がサーバーと違うとプレビュー額がずれて取引が `PRICE_CHANGED` で中止され続ける。ログイン時と `/aktradeex reload` 時に同期する。

| キー | クライアントでの用途 |
|---|---|
| `currency.ratios` | 所持金の計算、コインのツールチップ |
| `currency.sneakUseExchange` | ツールチップの案内表示、使用時の判定 |
| `recovery.restockMultiplier` / `recovery.clock` | 時間回復の計算（プレビュー額・入荷までの時間）。時計の種類が違うと経過時間がずれる。半減期 H と消費量 c は v0.14.1 から商品ごとに解決してスナップショットで送る（`recovery.halfLifeDays` も同期は続けている） |
| `trade.maxPerTransaction` | 数量の上限・「最大」ボタン |
| `trade.allowShiftAll` | Shift で全数の案内と確定時の数量（v0.14） |
| `trade.maxDistance` | メニューの有効性チェック（`stillValid` はクライアントでも呼ばれる） |
| `wallet.capacity` | 財布に入るかの予測（重ねて入れる操作はクライアントでも動く）・ツールチップ |
| `bank.minMarketLevel` | 銀行タブを出すか |
| `bank.cardFee` / `bank.cardTransactionFee` | カード発行ボタンの表示・カード払いの最大数量 |
| `bank.interestRatePerDay` / `bank.interestMaxBalance` | 銀行タブの利率の表示（v0.29.1） |
| `currency.exchangeFee` | 両替タブの手数料の表示（v0.59） |
| 時計のずれ（設定ではない） | 【v0.62】市場の時計（B-3）。`/aktradeex clock advance` の後は全員に送り直す。依頼・建設・雇い人の残り時間、プレビューの時間による回復に使う |

※ 商品ごとのパラメータ（`price.*` から決まる B・τ・s・Vmin・Vmax 等）はスナップショットに含めて送るので同期不要。

**優先順位**：商品ごとの項目（`elasticity`, `spread`, `max_stock`, `accept_damaged` など）は **商品定義（D-2） ＞ この設定の既定値** の順で決まる。この表の `price.default*` や `trade.acceptDamaged` は「商品定義に書かれていない時の既定値」。

| カテゴリ | キー | 既定値 | 範囲 | 説明 |
|---|---|---|---|---|
| 通貨 | `currency.ratios` | `[10,10,10,10]` | 各 2〜100 | 銅→鉄→金→ダイヤ→ネザライト |
| 通貨 | `currency.ratioLocked` | true | bool | ワールド作成後の比率変更を拒否 |
| 通貨 | `currency.allowMinting` | true | bool | ブロック→コインの鋳造（銅貨・鉄貨のみ、E-2） |
| 通貨 | `currency.allowIronMinting` | false | bool | 【v0.27.3】鉄ブロック→鉄貨の鋳造。アイアンゴーレムトラップ対策で既定 OFF。`allowMinting` も ON の時だけ有効（E-2） |
| 通貨 | `currency.changeOwnerOnly` | false | bool | 【v0.29】インベントリに入りきらずに落ちたお釣りを、取引した本人だけが拾える（E-3、Q16） |
| 通貨 | `currency.emeraldCoinFixedPrice` | true | bool | 【v0.30】エメラルド貨の値段を固定（売っても下がらず、どの市場でも 10枚で 4c。E-5） |
| 通貨 | `currency.emeraldCoinUnlimited` | true | bool | 【v0.30】エメラルド貨をいくらでも売れる（買取停止にならない。E-5） |
| 通貨 | `currency.exchangeFee` | 0.0 | 0〜0.5 | 両替手数料 |
| 通貨 | `currency.startingMoney` | 240 | 0〜1e9 | 【v0.31 で実装】初回支給（c）。既定はパン10個分（E-2） |
| 通貨 | `currency.mobDropCoins` | true | bool | 敵モブがコインを落とす（E-2。v0.5 で宝箱の `currency.lootTableCoins` から置き換え） |
| 通貨 | `currency.sneakUseExchange` | true | bool | スニーク+右クリックでコインを崩す |
| 通貨 | `currency.emeraldCoinsPerBlock` | 1 | 0〜64 | エメラルドブロック1個から石切台で作れるエメラルド貨の枚数（0 でレシピ無効、E-5。反映はサーバー再起動か `/reload` の後） |
| 価格 | `price.defaultSpread` | 0.4 | 0.05〜0.9 | 売買スプレッド |
| 価格 | `price.defaultElasticity` | 32 | 3〜10000 | τ |
| 価格 | `price.minMultiplier` | 0.25 | 0.01〜1 | Vmin |
| 価格 | `price.maxMultiplier` | 3.0 | 1〜100 | Vmax |
| 価格 | `price.jitter` | 0.15 | 0〜0.5 | 市場ごとの基準価格ばらつき |
| 価格 | `price.defaultMaxStockMultiplier` | 2.0 | 1〜10 | `max_stock` 未指定時の在庫上限 = T × この値 |
| 価格 | `price.globalMultiplier` | 1.0 | 0.01〜100 | 全価格倍率 |
| 回復 | `recovery.halfLifeDays` | 2.0 | 0.05〜100 | H（Q11） |
| 回復 | `recovery.restockMultiplier` | 1.0 | 0〜100 | r と c の全体倍率 |
| 回復 | `recovery.consumableMultiplier` | 1.0 | 0〜10 | 【v0.14.1】消耗品の消費量 c ＝ T × この値（B-3） |
| 回復 | `recovery.consumableHalfLifeDays` | 1.0 | 0.05〜100 | 【v0.14.1】消耗品の半減期（B-3） |
| 回復 | `recovery.clock` | `GAME_TIME` | `GAME_TIME`/`DAY_TIME` | 回復の時計 |
| 消耗品 | `consumables.add` | `[]` | アイテムIDの一覧 | 【v0.14.2】タグ `#ak_trade_expansion:consumables` に無くても消耗品にするアイテム（B-3）。書式の誤った ID は警告して捨て、`carrot` は `minecraft:carrot` に直す |
| 消耗品 | `consumables.remove` | `[]` | アイテムIDの一覧 | 【v0.14.2】タグや `add` にあっても消耗品にしないアイテム（B-3） |
| 商品 | `goods` | `{}` | 商品ID → 値 | 【v0.17】商品ごとの値で商品定義を上書きする（D-2）。例：`{"ak_trade_expansion:dandelion": {"base_price": 5, "sell": false}}`。【v0.27】データパックに無い商品IDに `item` と `base_price` を書くと商品を追加する（D-2、Q53） |
| 距離 | `distance.mergeRadius` | 64 | 8〜512 | 同一市場の半径 |
| 距離 | `distance.nearRadius` | 128 | mergeRadius〜 | 相場100%共通 |
| 距離 | `distance.farRadius` | 1536 | nearRadius+1〜100000 | 影響0 |
| 距離 | `distance.falloffExponent` | 2.0 | 0.5〜5 | p |
| 距離 | `distance.linkNetherToOverworld` | true | bool | 【v0.31 で実装、既定を ON に】ネザー×8 でオーバーワールドと相場を連動（C-2・C-3） |
| 距離 | `distance.minNewMarketDistance` | 256 | 0〜10000 | クラフト屋台で新規市場を作れる最小距離（C-1） |
| 市場 | `market.minGoods` | 10 | 1〜100 | 1市場の商品数の下限（レベル1、D-4） |
| 市場 | `market.maxGoods` | 20 | minGoods〜100 | 1市場の商品数の上限（最大レベル、D-4） |
| 市場 | `market.levelThresholds` | `[5,10,20,40]` | 昇順の整数4つ | レベル2〜5になるベッド数（オーバーワールド・他Modの次元、D-4） |
| 市場 | `market.villagerThresholds` | `[3,6,12,24]` | 昇順の整数4つ | レベル2〜5になる村人の人数（ネザー・エンド。【v0.27.5】`levelUsesVillagers` が ON ならオーバーワールドでも、D-4） |
| 市場 | `market.levelUsesVillagers` | true | bool | 【v0.27.5】オーバーワールドのレベルを、ベッドで測ったレベルと村人で測ったレベルの低い方にする。OFF でベッドだけ（D-4） |
| 市場 | `market.levelRadius` | 64 | 16〜256 | ベッドを数える水平半径（D-4） |
| 市場 | `market.levelCheckIntervalDays` | 1.0 | 0〜100 | レベルを測り直す最短間隔（ゲーム内日、D-4） |
| 市場 | `market.shrinkOnLevelDown` | true | bool | 【v0.27】レベルが下がった時に品揃えを減らす（D-4、Q21）。OFF でレベルは最高到達値のまま |
| 市場 | `market.specialGoods` | `[1,1,2,2,2]` | 0〜10 の整数5つ | 【v0.27】レベル1〜5の市場に毎日並ぶ「本日の掘り出し物」の数（D-5） |
| 市場 | `market.specialPriceMultiplier` | 1.2 | 0.5〜5 | 【v0.27】掘り出し物の基準価格の倍率（D-5） |
| 市場 | `market.specialStockRatio` | 0.5 | 0.01〜1 | 【v0.27】掘り出し物の最初の在庫（目標在庫に対する割合、最低1個、D-5） |
| 市場 | `market.specialUseGrade` | true | true / false | 【v0.57】掘り出し物を、商品のグレードが市場のレベル以下のものから選ぶ（D-5） |
| 市場 | `market.specialPriceExponent` | 0.3 | 0〜2 | 【v0.57】高い掘り出し物の出にくさ。重みは (B ÷ 20)^(−この値)。0 で全候補が同じ確率（D-5） |
| 市場 | `market.renamePermission` | `NAMER_OR_OP` | `ANYONE` / `NAMER_OR_OP` / `OP_ONLY` | 【v0.15】市場名を変えられる人（C-4） |
| 市場 | `market.newMarketRequires` | `BEDS_AND_VILLAGERS` | `VILLAGE` / `BEDS` / `VILLAGERS` / `BEDS_AND_VILLAGERS` | 【v0.18】クラフトした屋台で新しい市場を作れる場所（C-1、Q48） |
| 市場 | `market.newMarketMinBeds` | 3 | 0〜1000 | 【v0.18】新しい市場に必要なベッドの数 |
| 市場 | `market.newMarketMinVillagers` | 3 | 0〜1000 | 【v0.18】新しい市場に必要な村人の数 |
| 市場 | `market.newMarketEnoughBeds` | 5 | 0〜1000 | 【v0.27.1】`BEDS_AND_VILLAGERS` の時、ベッドがこの数以上あれば「ベッド ≧ 村人」を問わない（C-1）。0 で常に必要 |
| 取引 | `trade.maxDistance` | 8 | 2〜32 | 交易所から操作可能な距離 |
| 取引 | `trade.acceptDamaged` | false | bool | 耐久減少品の買取 |
| 取引 | `trade.priceTolerance` | 0.0 | 0〜0.2 | 確定時の価格ずれ許容 |
| 取引 | `trade.maxPerTransaction` | 64 | 1〜2304 | 通常操作1回の最大数量 |
| 取引 | `trade.allowShiftAll` | true | bool | Shift操作で「可能な最大数量」まで一括取引 |
| 取引 | `trade.allowCreative` | false | bool | クリエイティブモードのプレイヤーの取引を許可（無限アイテムでの経済破壊を防ぐため既定OFF。シングルで試す時はON） |
| 取引 | `trade.showPlacementHint` | true | bool | 【v0.19】交易所を手に持っている間、置いた時の結果をアクションバーに出す（C-1） |
| 取引 | `trade.bulkDiscounts` | `[{"minQuantity":16,"rate":0.05},{"minQuantity":64,"rate":0.1}]` | minQuantity 2〜2304、rate 0〜0.5 | 【v0.27】まとめ買い割引の段階（B-5、Q52）。購入だけ。商品ごとに安全上限あり。`[]` で割引なし |
| 生成 | `worldgen.spawnStallsInVillages` | true | bool | 村に交易所生成 |
| 生成 | `worldgen.protectNaturalStalls` | false | bool | 自然生成品を破壊不可 |
| 生成 | `worldgen.spawnTraderNpc` | true | bool | 村の生成時に交易所の前に商人NPCを出す（A-5 出し方④、段階10） |
| 商人 | `trader.spawnOnOpen` | true | bool | 交易所を開いた時、紐付いた商人がいなければ正面に出す（A-5、段階10） |
| 財布 | `wallet.capacity` | 20000 | 1000〜1e9 | 財布1つに入る金額（c、E-6） |
| 財布 | `wallet.autoCollect` | true | bool | 財布を持っている間、コインを自動で財布に入れる |
| 銀行 | `bank.minMarketLevel` | 3 | 1〜5 | 銀行タブが出る市場レベル（E-7） |
| 銀行 | `bank.interestRatePerDay` | 0.0003 | 0〜0.01 | 【v0.29.1】預金の利率（ゲーム内1日あたり、毎日複利。0.0003＝0.03%、10日で約 0.3%。0 で利息なし、E-7） |
| 銀行 | `bank.interestMaxBalance` | 100000 | 0〜1e12 | 【v0.29.1】利息が付く残高の上限（超えた分には付かない。0 で上限なし、E-7） |
| 銀行 | `bank.cardFee` | 100 | 0〜1e6 | カード発行手数料（c、E-8） |
| 銀行 | `bank.cardTransactionFee` | 0.0 | 0〜0.1 | カード払い1回の手数料（割合） |
| ログ | `log.trades` | true | bool | 取引ログ（v0.9：銀行の預け入れ・引き出しも出す） |
| 管理 | `command.permissionLevel` | 2 | 0〜4 | `/aktradeex` 管理系サブコマンドに必要な権限レベル（2＝OP）。26.3 の権限判定は数値ではなく定数なので、0→`Commands.LEVEL_ALL`、1→`LEVEL_MODERATORS`、2→`LEVEL_GAMEMASTERS`、3→`LEVEL_ADMINS`、4→`LEVEL_OWNERS` に変換して `Commands.hasPermission(...)` に渡す（判定のたびに設定を読むので `/aktradeex reload` で反映） |
| バニラ | `vanilla.disableVillagerTrades` | false | bool | バニラ村人の交易を無効化（フェーズ3） |
| 掲示板 | `board.radius` | 512 | 64〜4096 | 掲示板に出す市場の水平距離（I章） |
| 掲示板 | `board.maxMarkets` | 20 | 1〜100 | 掲示板に出す市場の最大数 |
| 掲示板 | `board.dealThreshold` | 0.1 | 0.01〜1 | 【v0.24】お買い得とみなす差（今いる市場よりこの割合以上安い・高い、I章） |
| 依頼 | `quest.maxPerMarket` | 3 | 0〜10 | 1市場の依頼の最大数（0 で依頼なし、J章） |
| 依頼 | `quest.refreshDays` | 1.0 | 0.1〜30 | 依頼の枠を埋め直す間隔（ゲーム内日） |
| 依頼 | `quest.durationDays` | 3.0 | 0.5〜30 | 依頼の期限（ゲーム内日） |
| 依頼 | `quest.rewardMultipliers` | `[1.2, 1.5, 2.0]` | 各 0.1〜10 | ★1〜3 の報酬倍率 |
| 依頼 | `quest.difficultyThresholds` | `[200, 1000]` | 昇順の整数2つ | ★2・★3 になる依頼の金額（c） |
| 依頼 | `quest.transportPerMarket` | 1 | 0〜5 | 【v0.35】1市場の輸送依頼の最大数（普通の依頼とは別に数える。0 で輸送依頼なし、J-2） |
| 依頼 | `quest.transportMinDistance` | 300 | 0〜100000 | 【v0.35】届け先の市場までの最短距離（ブロック、J-2） |
| 依頼 | `quest.transportMaxDistance` | 2000 | 0〜100000 | 【v0.35】届け先の市場までの最長距離（最短より小さい時は最短に合わせる、J-2） |
| 依頼 | `quest.transportBaseMultiplier` | 0.2 | 0〜10 | 【v0.35】輸送依頼の報酬倍率の基本（J-2） |
| 依頼 | `quest.transportPerThousandBlocks` | 0.8 | 0〜10 | 【v0.35】距離1000ブロックごとに報酬倍率へ足す値（J-2） |
| 依頼 | `quest.transportMaxMultiplier` | 2.0 | 0〜10 | 【v0.35】輸送依頼の報酬倍率の上限（J-2） |
| 評判 | `reputation.enabled` | true | bool | 【v0.29】評判を使う。OFF で全員レベル0、評判は上下しない（M章） |
| 評判 | `reputation.levelThresholds` | `[50,150,400,1000,2500]` | 昇順の整数5つ | 【v0.29】レベル1〜5に必要なポイント（M章） |
| 評判 | `reputation.halfLifeDays` | 30.0 | 0〜1000 | 【v0.29】ポイントが半分になる日数（ゲーム内。0 で減らない）（M章） |
| 評判 | `reputation.pointsPerCoin` | 0.01 | 0〜10 | 【v0.29】取引1cあたりのポイント（100c で1ポイント）（M章） |
| 評判 | `reputation.shortageMultiplier` | 2.0 | 1〜10 | 【v0.29】品不足の商品を売った時の倍率（M章） |
| 評判 | `reputation.questPoints` | `[10,25,50]` | 整数3つ | 【v0.29】★1〜3の依頼を納めた時のポイント（M章） |
| 評判 | `reputation.acceptedQuestMultiplier` | 1.5 | 1〜10 | 【v0.29】自分が受けた依頼を納めた時の倍率（M章） |
| 評判 | `reputation.villagerTradePoints` | 1.0 | 0〜1000 | 【v0.29】市場の近くの村人との取引1回のポイント（M章） |
| 評判 | `reputation.attackPenalty` | 20.0 | 0〜100000 | 【v0.29】市場の近くの村人・商人に1回ダメージを与えると減るポイント（M章） |
| 評判 | `reputation.killPenalty` | 100.0 | 0〜100000 | 【v0.29】市場の近くの村人・商人を倒すと減るポイント（M章） |
| 評判 | `reputation.questFailPenalty` | 10.0 | 0〜100000 | 【v0.29】受けた依頼が期限切れになった時、★1つあたりに減るポイント（M章） |
| 評判 | `reputation.priceBonusPerLevel` | 0.01 | 0〜0.05 | 【v0.29】レベルごとの値段の有利さ（買値 ×(1−d)、売値 ×(1+d)。商品ごとに上限）（M章） |
| 評判 | `reputation.rewardBonusPerLevel` | 0.04 | 0〜1 | 【v0.29】レベルごとの依頼の報酬アップ（M章） |
| 評判 | `reputation.hardQuestLevel` | 3 | 0〜5 | 【v0.29】★★★の依頼を納めるのに必要なレベル（0 で誰でも）（M章） |
| 評判 | `reputation.specialBonusLevel` | 4 | 0〜5 | 【v0.29】評判の掘り出し物が見えるレベル（M章） |
| 評判 | `reputation.specialBonusCount` | 1 | 0〜5 | 【v0.29】評判の掘り出し物の数（M章） |
| 発展 | `development.*` | — | — | 【v0.36】村の発展の設定 39 項目（一覧は N-7。v0.50・v0.51 の建物の設定を含む）。設定画面の「村の発展」タブ |
| 需要 | `demand.maxShortages` | 2 | 0〜10 | 1市場の不足品の最大数（0 で不足なし、K章） |
| 需要 | `demand.durationDays` | 3.0 | 0.5〜30 | 不足品を選び直す間隔（ゲーム内日） |
| 需要 | `demand.minMultiplier` / `demand.maxMultiplier` | 1.5 / 2.0 | 1〜5 | 不足品の基準価格に掛ける倍率の範囲 |
| 商会 | `rivals.enabled` | true | bool | 【v0.46】商会の動き（O章）。OFF で新しく始まらず、進んでいるものも効かない |
| 商会 | `rivals.chancePerDay` | 0.5 | 0〜1 | 【v0.46】1日に新しい動きが始まる確率 |
| 商会 | `rivals.maxActive` | 3 | 0〜20 | 【v0.46】同時に進む動きの最大数（全次元で） |
| 商会 | `rivals.minDays` / `rivals.maxDays` | 2 / 4 | 1〜30 | 【v0.46】1件の期間（日） |
| 商会 | `rivals.minImpact` / `rivals.maxImpact` | 0.15 / 0.35 | 0〜2 | 【v0.46】最終日に中心の市場の価格が ×(1+m)・÷(1+m) になる強さ m の範囲 |
| 商会 | `rivals.nearRadius` / `rivals.farRadius` | 128 / 640 | 0〜100000 | 【v0.46】中心の市場から、全部効く距離・効かなくなる距離（ブロック） |
| 流行 | `trend.durationDays` | 5.0 | 0.5〜60 | 【v0.46】村の流行（P章）を選び直す間隔（ゲーム内日、市場ごとにずらす） |
| 流行 | `trend.popularCount` / `trend.unpopularCount` | 1 / 1 | 0〜5 | 【v0.46】人気・不人気の商品グループの数（両方 0 で流行なし） |
| 流行 | `trend.popularMin` / `trend.popularMax` | 1.15 / 1.30 | 1〜5 | 【v0.46】人気のグループの基準価格に掛ける倍率の範囲 |
| 流行 | `trend.unpopularMin` / `trend.unpopularMax` | 0.80 / 0.90 | 0.1〜1 | 【v0.46】不人気のグループの基準価格に掛ける倍率の範囲 |
| 流行 | `trend.minGoods` | 2 | 1〜20 | 【v0.46】流行の候補になるのに、その市場が扱うグループの商品が何品以上必要か |
| 雇い人 | `staff.enabled` | true | bool | 【v0.48】雇い人（Q章）。OFF で雇えず、雇い人は止まる（所持金・品の受け取りと解雇はできる） |
| 雇い人 | `staff.maxPerPlayer` | 3 | 0〜50 | 【v0.48】1人が同時に雇える人数（辞めた雇い人は数えない） |
| 雇い人 | `staff.minReputationLevel` | 2 | 0〜5 | 【v0.48】雇うのに必要な、その市場での評判のレベル（M章。評判 OFF の時は条件なし） |
| 雇い人 | `staff.carrierHireFee` / `staff.clerkHireFee` | 300 / 300 | 0〜1億 | 【v0.48、v0.48.1 で運び屋を 500→300】契約金（c）。番頭は最初の1日の給金を含む |
| 雇い人 | `staff.carrierWagePerDay` / `staff.clerkWagePerDay` | 0 / 30 | 0〜1億 | 【v0.48、v0.48.1 で運び屋を 60→0】働いている日ごとの固定の給金（c、雇い人の所持金から） |
| 雇い人 | `staff.carrierCommission` | 0.2 | 0〜1 | 【v0.48.1】運び屋の歩合：往復ごとの利益（売上 − 売った品の仕入れ値）のこの割合を払う。利益が無い往復は払わない |
| 雇い人 | `staff.carrierSpreadMultiplier` | 0.5 | 0〜1 | 【v0.48.1】運び屋の問屋値：買値と売値の差（スプレッド）をこの倍率にした値段で取引する |
| 雇い人 | `staff.carrierPriceImpact` | 0.25 | 0.05〜1 | 【v0.48.1】運び屋が1単位売り買いするごとに動く相場 X（プレイヤーは 1） |
| 雇い人 | `staff.carrierCapacity` / `staff.clerkCapacity` | 64 / 640 | 1〜2304 / 1〜100000 | 【v0.48】運び屋が1回に運ぶ数・番頭が預かる数の上限（取引の単位） |
| 雇い人 | `staff.carrierBlocksPerDay` | 2000 | 10〜100万 | 【v0.48】運び屋がゲーム内1日に進むブロック数 |
| 雇い人 | `staff.carrierMaxDistance` | 2000 | 0〜100万 | 【v0.48】運び屋の行き先にできる距離（ネザーは8倍で測る） |
| 雇い人 | `staff.carrierMaxWaitDays` | 1.0 | 0〜30 | 【v0.48】行き先で売れ残りを待つ日数（過ぎたら持ち帰る） |
| 雇い人 | `staff.accidentBase` / `staff.accidentPerThousandBlocks` / `staff.accidentMax` | 0.01 / 0 / 0.20 | 0〜1 | 【v0.48、v0.48.1 で 0.03 / 0.04 から変更】荷を運ぶ片道ごとの事故の確率 ＝ min(上限, 基本 ＋ 1000ブロックごと × 距離 ÷ 1000) |
| 雇い人 | `staff.accidentLossMin` / `staff.accidentLossMax` | 0.1 / 0.3 | 0〜1 | 【v0.48、v0.48.1 で 0.25 / 1.0 から変更】事故で失う荷の割合の範囲 |
| 雇い人 | `staff.accidentRestDays` | 0.5 | 0〜30 | 【v0.48】事故のあと休む日数 |
| 雇い人 | `staff.quitChance` | 0 | 0〜1 | 【v0.48、v0.48.1 で 0.2 から変更】事故のあと運び屋が辞める確率（残りの荷も失う） |
| 雇い人 | `staff.notifyChat` | true | bool | 【v0.48】事故・辞めた・給金不足・売り切れを雇った人のチャットで知らせる |
| 雇い人 | `staff.carrierBackhaul` | true | bool | 【v0.54】運び屋の帰り荷：行き先で雇った市場で高く売れる品を自動で選んで仕入れ、戻ってから売る（Q-1） |
| 村人 | `villager.coinTrades` | true | bool | 村人から買う時の代金をコインにする（H章、14a） |
| 村人 | `villager.wanderingTraderCoins` | true | bool | 【v0.21】行商人から買う時の代金もコインにする（`coinTrades` が ON の時だけ、14b） |
| 村人 | `villager.minGoodsPriceMultiplier` | 1.4 | 0〜10 | 【v0.22】村人・行商人が商品と同じ品を売る時の代金の下限＝基準価格 × この値 × 個数（0 で無効、H-3・14c） |
| 村人 | `villager.emeraldPrice` | 30 | 1〜10000 | エメラルド1個を何cとして換算するか（H-2、今後調整） |
| 表示 | `client.showDebugTooltip` | false | bool | 【v0.29 で実装】交易画面のツールチップに基準価格・今の倍率・在庫・回復予測を出す（A-4）。クライアント側の設定（各クライアントの同名ファイルから読み、サーバーからは同期しない） |
| 表示 | `client.balancePosition` | `INVENTORY_RIGHT` | `INVENTORY_RIGHT` / `BELOW_SELL_SLOT` / `TOP_RIGHT` | 【v0.14.3】交易画面の所持金の表示位置（A-4）。クライアント側の設定で、マルチプレイ中でも変更できる |
| 表示 | `client.trendPosition` | `AFTER_REPUTATION` | `AFTER_REPUTATION` / `TITLE_RIGHT` / `STATUS_ROW` | 【v0.65】交易画面の「│ 流行」の表示位置（P章）：タイトルの行の評判のすぐ後ろ／タイトルの行の右端（v0.63 までの位置）／一覧の下の状態表示の行の右端（状態の文はその分短く切る。「まとめて売る」の枠を開いている間は出さない）。クライアント側の設定 |
| 表示 | `client.sellAllExclude` | `[]` | アイテムIDの一覧 | 【v0.32】「まとめて売る」で売らないアイテム（確認の枠で行をクリックして切り替える。A-4） |
| 表示 | `client.sellAllInclude` | `[]` | アイテムIDの一覧 | 【v0.32】道具・防具（最初から除外）のうち、「まとめて売る」で売るアイテム |

---

← [[F. データ保存・マルチ対応|設計書-F-データ保存-マルチ対応]]　｜　[[目次|設計書]]　｜　[[H. 村人交易のコイン化【v0.12 追加、段階14】|設計書-H-村人交易のコイン化]] →

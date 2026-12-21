> このページは [`docs/trade-mod-design.md`](https://github.com/sr2200/AkTradeExpansionMod/blob/main/docs/trade-mod-design.md) から自動で作っています。Wiki で直接編集しても、次に作り直した時に消えます。

## G. 設定項目一覧

ファイル：`config/ak_trade_expansion.json`（サーバー側。クライアントには表示用に必要な値のみ同期）。`/aktradeex reload` で再読込。

**設定画面（v0.10、Q35）**：Mod Menu の Mod 一覧で AK Trade Expansion の「設定」ボタンを押すと、YetAnotherConfigLib（YACL）で作った設定画面が開く。

- 画面はカテゴリごとのタブに分ける：「通貨」「価格」「商品」（v0.27：「追加の商品と消耗品」画面を開くボタン）「回復」「距離」「市場」「財布」「銀行」「取引」「掲示板・依頼・需要」（v0.14。商人・村人の項目もここに置く）「評判」（v0.29）「村の発展」（v0.36）「雇い人」（v0.48）「その他」（生成・ログ・管理・バニラをまとめる）「表示」。消耗品の一覧（`consumables.*`）は「商品」タブから開く画面で編集する（v0.14.2 は「回復」タブ、v0.27 で移動）。各項目に説明文と範囲を出す。範囲外の値は入力できないようにする（YACL の入力欄の範囲指定）。
- 保存すると `config/ak_trade_expansion.json` に書き込む。**シングルプレイ**では内部サーバーが同じファイルを使うので、保存した時点で反映する（`/aktradeex reload` と同じ処理を呼ぶ）。
- **マルチプレイに接続中**は、サーバー側の項目を「サーバーの値（変更不可）」として灰色で表示し、クライアント側の項目（`client.*`）だけ変更できる。サーバーの設定を変えるには、サーバーの `config/ak_trade_expansion.json` を編集して `/aktradeex reload` を実行する。
- **依存関係**：Mod Menu と YACL は任意の依存（`fabric.mod.json` の `suggests`）。入っていない環境でも Mod は動き、設定画面の代わりに設定ファイルを直接編集する。コードは Mod Menu の `modmenu` エントリーポイント（`ModMenuApi`）から YACL を呼ぶ形にし、YACL が無い時はクラスを読み込まないようにする（読み込むとクラッシュするため）。
- **対応版**：YACL `3.9.12+26.4-fabric`（maven.isxander.dev）、Mod Menu `22.0.0-rc.1`（maven.terraformersmc.com）。【v1.02】26.4 正式版向けの YACL 3.9.12 と Mod Menu rc.1 に上げた（v1.01 は 26.4-pre-1 向けの YACL 3.9.11 と Mod Menu beta.2）。v1.00 までは 26.3 向けの YACL `3.9.7+26.3-fabric`・Mod Menu `21.0.0`（段階8）。Mod Menu はまだ正式版の前（rc）なので、正式版が出たら上げる。`build.gradle` では `compileOnly` ＋ `localRuntime`（開発時だけ読み込み、配布物には含めない）。
- 価格・相場など一部の項目は、変えると既存の市場の価格がすぐ変わる。設定画面の説明文でその旨を示す。

> **実装状況**：設定ファイルは段階8で実装済み。JSON はカテゴリごとのオブジェクトで、キーは下表のとおり（例：`{"recovery": {"halfLifeDays": 2.0}, "trade": {"allowCreative": false}}`）。初回起動時に全項目を既定値で書き出す。書かれていない項目は既定値、範囲外の値は範囲内に直して警告ログを出す（ファイル全体を捨てない）。【v0.67】ファイルは保存するまで書き直さないので、前の版の**既定値**が残っていることがある。既定を変えた項目のうち必要なものは、読み込む時に古いファイルを見分けて新しい既定に読み替える（`ConfigManager.migrate`。今は `development.siteSearchLimit` だけ：`siteRadiusPerLevel` が無いファイルで 256 なら 4096 にして情報ログを出す）。`/aktradeex reload` か設定画面の保存で読み直す。表の中の項目はすべて実装済み（v0.31。初回支給とネザー連動を実装して、値だけの項目は無くなった）。掲示板・依頼・需要・商人・村人（`board.*`・`quest.*`・`demand.*`・`trader.*`・`villager.*`）の項目は v0.14 で設定ファイルと設定画面（「掲示板・依頼・需要」タブ）に追加した。v0.27 で「商品」タブを追加し、「追加の商品と消耗品」画面（Q53）を開けるようにした。この画面はアイテムのアイコン一覧（名前・IDで検索）・選んだアイテム・基準価格の入力欄・登録済みの一覧からなり、「追加の商品」「消耗品に追加」「消耗品から除外」の3つを切り替える。「完了」で `goods`・`consumables` だけを設定ファイルに書いてすぐ読み直す（ほかのタブの未保存の変更は書かない）。【v0.92】アイテムの一覧（9列×7行）と登録済みの一覧（8列×4行）の右に、交易画面と同じスクロールバー（A-4。ホイール・つまみのドラッグ・溝のクリックで1ページ）を出す。「追加」した品は登録済みの一覧の見える所までスクロールする。「追加の商品」でアイコンを選ぶと、基準価格の欄に**推奨の基準価格**を入れ、下の行に「推奨 Nc（レシピと材料の値段から）」か「（アイテムの性質からの目安）」と出す（入れた値は直してから「追加」できる）。推奨の値は `data/PriceSuggester`（計算は `core/PriceEstimate`、テスト `PriceEstimateTest`）：ワールドのレシピ（特殊なレシピを除くすべての種類：作業台・かまど類・石切台・鍛冶台）のうち、選んだアイテムを作るものについて、材料それぞれの1個の値段（商品なら基準価格 ÷ 取引単位。`components` のある商品は使わない。商品でない材料はそのレシピから、4段まで）の合計 ÷ できる数。2種類以上の材料を組み合わせる時は ×1.25（商品設計書 1-1 の加工品。合計の1割に満たない材料、例えば道具の棒は種類に数えない）。材料に選べる品が複数ある時はいちばん安いもの、レシピが複数ある時はいちばん安いものを使う。どのレシピも値段が出ない時は、アイテムの性質からの目安：スタック 1 なら 40c、16 まで 10c、それ以外 4c。食べ物は「満腹度 × 2.5 ＋ 隠し満腹度 × 1.5」と比べて高い方、耐久値があれば耐久値 × 0.25 を足し、レア度で ×1・×3・×8・×20。10c 以上は1c単位、それより下は 0.1c 単位に丸める（0.01c 未満にしない）。この画面は1人用のワールド（LAN で公開している人を含む）でしか開けないので、レシピはそのワールドのサーバーから読む。リモートのサーバーにつないでいる間は開けない。【v0.71】タイトル画面（ワールドに入っていない時）も開けない（アイコンを描くアイテムのデータがワールドを読み込むまで無く、開くとゲームが落ちていた）。`trade.bulkDiscounts` は設定ファイルにある段階の数だけ「取引」タブに出る（段階の追加・削除は設定ファイルで行う）。

**クライアントに同期する値（段階8で実装）**：クライアントはプレビューを自分で計算する（F-2）ため、次の値がサーバーと違うとプレビュー額がずれて取引が `PRICE_CHANGED` で中止され続ける。ログイン時と `/aktradeex reload` 時に同期する。

| キー | クライアントでの用途 |
|---|---|
| コインの比率（ワールドの `currency_ratios`、E-4） | 所持金の計算、コインのツールチップ |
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
| 通貨 | `currency.allowMinting` | true | bool | ブロック→コインの鋳造（銅貨・鉄貨のみ、E-2） |
| 通貨 | `currency.allowIronMinting` | false | bool | 【v0.27.3】鉄ブロック→鉄貨の鋳造。アイアンゴーレムトラップ対策で既定 OFF。`allowMinting` も ON の時だけ有効（E-2） |
| 通貨 | `currency.changeOwnerOnly` | false | bool | 【v0.29】インベントリに入りきらずに落ちたお釣りを、取引した本人だけが拾える（E-3、Q16） |
| 通貨 | `currency.emeraldCoinFixedPrice` | true | bool | 【v0.30】エメラルド貨の値段を固定し（売っても下がらず、どの市場でも 10枚で 4c）、いくらでも売れる（買取停止にならない。E-5。v1.19 で `emeraldCoinUnlimited` をまとめた） |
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
| 距離 | `route.enabled` | true | bool | 【v0.74】交易路（C-5）。OFF で道標は置けるが何もつながらない |
| 距離 | `route.signpostSpacing` | 64 | 16〜256 | 【v0.74】同じ道になる道標どうしの距離（水平） |
| 距離 | `route.roadWeight` | 0.5 | 0〜1 | 【v0.74】交易路でつながった市場の波及の重みの最小値 |
| 距離 | `route.maxRoutesPerMarket` | 4 | 0〜16 | 【v0.74】1つの市場の交易路の数（短い順に残す。0 で交易路なし）。【v1.04】鉄道も数える（鉄道を先に残す） |
| 距離 | `route.signpostHintRange` | 128 | 0〜1024 | 【v1.10】道標を手に持った時に、いちばん近い道標までの距離を出す範囲（水平。0 で出さない、C-5） |
| 距離 | `route.railWeight` | 0.85 | 0〜1 | 【v1.04】鉄道（C-6）でつながった市場の波及の重みの最小値 |
| 距離 | `route.railFadeDays` | 7 | 0〜365 | 【v1.04】最後に走ってから鉄道が弱まり始めるまでの日数 |
| 距離 | `route.railExpireDays` | 14 | 1〜365 | 【v1.04】最後に走ってから鉄道が無くなるまでの日数 |
| 距離 | `route.railMinSpeed` | 2.0 | 0〜8 | 【v1.04】鉄道の走行として数える平均の速さの下限（ブロック／秒。0 で見ない） |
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
| 商人の手帳 | `notebook.dailyReport` | true | bool | 【v0.81】朝に前の日の売上・利益などをチャットで知らせる（T-2。各プレイヤーは手帳で止められる） |
| 商人の手帳 | `notebook.keepDays` | 7 | 1〜30 | 【v0.81】帳簿を残す日数（休んでいた後の日報もこの日数までまとめる、T-1） |
| 商人の手帳 | `notebook.priceNotes` | 16 | 0〜64 | 【v0.81】価格メモに残す市場の数（最近交易画面を開いた順。0 で記録しない、T-4） |
| 銀行 | `bank.minMarketLevel` | 3 | 1〜5 | 銀行タブが出る市場レベル（E-7） |
| 銀行 | `bank.interestRatePerDay` | 0.0003 | 0〜0.01 | 【v0.29.1】預金の利率（ゲーム内1日あたり、毎日複利。0.0003＝0.03%、10日で約 0.3%。0 で利息なし、E-7） |
| 銀行 | `bank.interestMaxBalance` | 100000 | 0〜1e12 | 【v0.29.1】利息が付く残高の上限（超えた分には付かない。0 で上限なし、E-7） |
| 銀行 | `bank.cardFee` | 100 | 0〜1e6 | カード発行手数料（c、E-8） |
| 銀行 | `bank.cardTransactionFee` | 0.0 | 0〜0.1 | カード払い1回の手数料（割合） |
| ログ | `log.trades` | true | bool | 取引ログ（v0.9：銀行の預け入れ・引き出しも出す） |
| 管理 | `command.permissionLevel` | 2 | 0〜4 | `/aktradeex` 管理系サブコマンドに必要な権限レベル（2＝OP）。権限判定は数値ではなく定数なので、0→`CommandPermissionLevels.LEVEL_ALL`、1→`LEVEL_MODERATORS`、2→`LEVEL_GAMEMASTERS`、3→`LEVEL_ADMINS`、4→`LEVEL_OWNERS` に変換する。26.4 ではコマンドの `requires` にバニラの権限判定しか渡せないので、判定のたびに設定を読む `PermissionCheck` を作って `Commands.hasPermission(...)` に渡す（`/aktradeex reload` で反映） |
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
| 発展 | `development.*` | — | — | 【v0.36】村の発展の設定 57 項目（一覧は N-7。v0.50・v0.51・v0.74・v0.79 の建物の設定と、v0.86 の建物の段階の設定を含む）。設定画面の「村の発展」タブ |
| 需要 | `demand.maxShortages` | 2 | 0〜10 | 1市場の不足品の最大数（0 で不足なし、K章） |
| 需要 | `demand.durationDays` | 3.0 | 0.5〜30 | 不足品を選び直す間隔（ゲーム内日） |
| 需要 | `demand.minMultiplier` / `demand.maxMultiplier` | 1.5 / 2.0 | 1〜5 | 不足品の基準価格に掛ける倍率の範囲 |
| 需要 | `demand.fulfillCount` | 16 | 0〜1000 | 【v0.78】品不足を満たす数（K-2）。0 で満たせない |
| 需要 | `demand.fulfillPointsRatio` | 1.0 | 0〜100 | 【v0.78】満たした時の発展度：B × 満たす数 × この値 |
| 需要 | `demand.villagersEvery` | 3 | 0〜100 | 【v0.78】この回数満たすごとに村人が1人来る（空いたベッドがある時。0 で来ない） |
| 需要 | `demand.vigorGain` / `demand.vigorLoss` | 10 / 5 | 0〜100 | 【v0.78】満たした時に上がる元気／満たされずに終わった品不足1つで下がる元気 |
| 需要 | `demand.vigorPenalty` | 0.1 | 0〜1 | 【v0.78】元気 0 の時に発展度を減らす割合（元気 50 以上は減らない。0 で罰なし） |
| 需要 | `demand.vigorPerPoint` | 0.05 | 0〜10 | 【v0.90】その市場での取引・依頼の納品で貯まる発展度1につき上がる元気（0 で上がらない） |
| 需要 | `demand.vigorRecoverPerDay` | 2 | 0〜100 | 【v0.90】元気が 50 より低い時、1日に 50 へ向けて戻る量（0 で戻らない） |
| 商会 | `rivals.enabled` | true | bool | 【v0.46】商会の動き（O章）。OFF で新しく始まらず、進んでいるものも効かない |
| 商会 | `rivals.chancePerDay` | 0.5 | 0〜1 | 【v0.46】1日に新しい動きが始まる確率 |
| 商会 | `rivals.maxActive` | 3 | 0〜20 | 【v0.46】同時に進む動きの最大数（全次元で） |
| 商会 | `rivals.minDays` / `rivals.maxDays` | 2 / 4 | 1〜30 | 【v0.46】1件の期間（日） |
| 商会 | `rivals.minImpact` / `rivals.maxImpact` | 0.15 / 0.35 | 0〜2 | 【v0.46】最終日に中心の市場の価格が ×(1+m)・÷(1+m) になる強さ m の範囲 |
| 商会 | `rivals.nearRadius` / `rivals.farRadius` | 128 / 640 | 0〜100000 | 【v0.46】中心の市場から、全部効く距離・効かなくなる距離（ブロック） |
| 天気 | `weather.enabled` | true | bool | 【v0.82】天気で相場が動く（U章）。OFF で雨続きの値下がりも雷雨の配達の上乗せも無い |
| 天気 | `weather.rainDays` | 1.0 | 0.1〜3 | 【v0.82】今日と前の2日に降った雨の合計（日。1 ＝ 24,000 tick）がこれ以上で雨続きになる（U-1） |
| 天気 | `weather.rainMultiplier` | 0.85 | 0.3〜1 | 【v0.82】雨続きの間、作物（`rain_goods`）の B に掛ける倍率（U-2） |
| 天気 | `weather.stormRewardMultiplier` | 1.5 | 1〜5 | 【v0.82】雷雨の間にオーバーワールドの市場へ荷箱を届けた時の、輸送の報酬の倍率（保証金には掛けない。1 で上乗せなし、U-3） |
| 天気 | `weather.notifyChat` | true | bool | 【v0.82】雨続きの始まり・終わり、雷雨の始まり（荷箱を持っている人だけ）をチャットで知らせる（U-4） |
| 荷物と乗合馬車 | `freight.waybill` | true | bool | 【v1.08】送り状（C-7）：チェスト付きトロッコが駅で荷箱を届け、行き先で品を売る |
| 荷物と乗合馬車 | `freight.sellFee` | 0.05 | 0〜0.5 | 【v1.08】送り状のトロッコが品を売った時に代金から引く割合 |
| 荷物と乗合馬車 | `freight.coach` | true | bool | 【v1.08】乗合馬車（C-8） |
| 荷物と乗合馬車 | `freight.coachBaseFare` | 20 | 0〜1,000,000 | 【v1.08】1回ごとの運賃（c） |
| 荷物と乗合馬車 | `freight.coachFarePer100Blocks` | 10 | 0〜10,000 | 【v1.08】市場の中心どうしの距離 100 ブロックごとに足す運賃（c） |
| 荷物と乗合馬車 | `freight.coachRailMultiplier` | 0.5 | 0〜1 | 【v1.08】鉄道でつながった市場へ行く時の距離の運賃の倍率 |
| 荷物と乗合馬車 | `freight.coachCargoRate` | 0.1 | 0〜1 | 【v1.08】持っている商品の値段のうち運賃に足す割合 |
| 荷物と乗合馬車 | `freight.coachCooldownSeconds` | 10 | 0〜3600 | 【v1.08】乗ってから次に乗れるまでの秒数 |
| 商人の位と名産品 | `merchant.ranks` | true | bool | 【v1.09】商人の位と特典（W-1） |
| 商人の位と名産品 | `merchant.rankRequirementMultiplier` | 1.0 | 0.01〜100 | 【v1.09】位の条件（取引高・依頼・市場・図鑑）すべてに掛ける倍率 |
| 商人の位と名産品 | `merchant.cargoRewardBonus` | 0.1 | 0〜10 | 【v1.09】行商人から：荷箱を届けた報酬に足す割合 |
| 商人の位と名産品 | `merchant.extraStaff` | 1 | 0〜50 | 【v1.09】商人から：雇い人の上限に足す人数 |
| 商人の位と名産品 | `merchant.requestRewardBonus` | 0.1 | 0〜10 | 【v1.09】豪商から：納品依頼の報酬に足す割合 |
| 商人の位と名産品 | `merchant.interestCapMultiplier` | 1.5 | 1〜100 | 【v1.09】大商人：利息がつく残高の上限の倍率 |
| 商人の位と名産品 | `merchant.specialtyBonusPer1000` | 0.3 | 0〜10 | 【v1.09】名産品を産地から 1,000 ブロック離れた市場で売る時に値段に足す割合（W-3） |
| 商人の位と名産品 | `merchant.specialtyMaxMultiplier` | 2.0 | 1〜10 | 【v1.09】名産品の距離の倍率の上限 |
| 宝くじ | `lottery.enabled` | true | bool | 【v1.17】宝くじ（X章）。OFF で銀行タブに出ず、買えない（持っている券の引き換えとスクラッチは使える） |
| 宝くじ | `lottery.ticketPrice` | 100 | 1〜1,000,000 | 【v1.17】定期くじ1枚の値段（c） |
| 宝くじ | `lottery.scratchPrice` | 100 | 1〜1,000,000 | 【v1.17】スクラッチ1枚の値段（c） |
| 宝くじ | `lottery.payoutRate` | 0.5 | 0.05〜1 | 【v1.17】売上のうち賞金に回す割合（定期くじの賞金と積み立て、スクラッチの賞金がこれに比例する） |
| 宝くじ | `lottery.drawIntervalDays` | 7 | 1〜100 | 【v1.17】定期くじの抽選の間隔（日） |
| 宝くじ | `lottery.jackpotSeed` | 10000 | 0〜100,000,000 | 【v1.17】定期くじの1等の賞金の最初の額（c）。1等が出た後もここから積み直す |
| 商会の株 | `stocks.enabled` | true | bool | 【v1.18】商会の株（Y章）。OFF で銀行タブの「株」が出ず買えない（持っている株は売れる）。`rivals.enabled` が OFF の時も同じ |
| 商会の株 | `stocks.initialPrice` | 100 | 1〜1,000,000 | 【v1.18】株価の最初の値段（c）。株価はこの 0.1〜10 倍に収まる |
| 商会の株 | `stocks.tradeFee` | 0.02 | 0〜0.5 | 【v1.18】売り買いのたびの手数料の割合 |
| 商会の株 | `stocks.maxSharesPerGuild` | 100 | 1〜100,000 | 【v1.18】1人が1つの商会の株を持てる数 |
| 商会の株 | `stocks.campaignSensitivity` | 1.0 | 0〜10 | 【v1.18】商会の動きの成績を株価に効かせる強さ |
| 商会の株 | `stocks.maxCampaignMove` | 0.3 | 0〜2 | 【v1.18】1つの動きの成績の上限（対数。0.3 で株価が約 ±30% まで） |
| 商会の株 | `stocks.dailyVolatility` | 0.02 | 0〜0.5 | 【v1.18】毎日の株価のゆらぎ（対数の標準偏差） |
| 商会の株 | `stocks.eventSensitivity` | 1.0 | 0〜10 | 【v1.24】市場イベントの定義の `stocks` を株価に効かせる強さ（Y-4。0 で効かない） |
| 商会の株 | `stocks.volumeSensitivity` | 0.05 | 0〜1 | 【v1.24】取引高がふだんより多い・少ない日に株価が動く最大の大きさ（Y-5。対数。0.05 で1日に約 ±5% まで、0 で動かない） |
| 村の住人 | `residents.enabled` | true | bool | 【v1.25】市場にやって来た村人（宿屋・品不足）に名前を付けて住人として覚え、来た時に知らせる（Z-1）。OFF で名前を付けず、引っ越しもしない（覚えた住人はそのまま） |
| 村の住人 | `residents.moving` | true | bool | 【v1.25】名前の付いた住人が、にぎやかな村へ引っ越す（Z-2） |
| 村の住人 | `residents.moveChancePerDay` | 0.25 | 0〜1 | 【v1.25】1日に、世界のどこかで住人が1人引っ越す確率（Z-2） |
| 村の住人 | `residents.moveRadius` | 512 | 64〜10,000 | 【v1.25】引っ越し先の市場までの最大の距離（市場の中心どうしの水平距離、Z-2） |
| 村の住人 | `residents.friendship` | true | bool | 【v1.25】なじみの村人（Z-3）：住人に好きな品を渡して仲良くなる。OFF でしゃがんで右クリックは今までどおり（取引画面）、ごほうびも無し |
| 村の住人 | `residents.giftPoints` | 10 | 0〜100 | 【v1.25】好きな品を1回渡した時・頼みごとを1回届けた時の仲の点（Z-3） |
| 村の住人 | `residents.friendshipHalfLifeDays` | 30 | 0〜1000 | 【v1.25】仲の点が半分に減る日数（0 で減らない、Z-3） |
| 村の住人 | `residents.tradeDiscountPerLevel` | 0.05 | 0〜0.3 | 【v1.25】仲の段階1つにつき、その住人との取引（コインの値段）が安くなる割合（市場の商品は除く、Z-3） |
| 村の住人 | `residents.stallBonusPerLevel` | 0.01 | 0〜0.1 | 【v1.25】仲の段階1つにつき、その住人の市場で評判の値引き（M）に足す割合（Z-3） |
| プレイヤーの店 | `shop.enabled` | true | bool | 【v1.28】店の棚を使えるようにし、村人の客が買いに来る（AA章）。OFF でも棚は開けて品と売上はそのまま（客は来ない） |
| プレイヤーの店 | `shop.dailyBudget` | 100 | 0〜1,000,000 | 【v1.28】相場の値段の品1枠に、客が1日に使う額（c、レベル2の市場。AA-2） |
| プレイヤーの店 | `shop.feeRate` | 0.05 | 0〜0.9 | 【v1.28】売れた額のうち手数料として引かれる割合（引いた分は消える、AA-2） |
| プレイヤーの店 | `shop.maxPriceRatio` | 1.5 | 1.05〜10 | 【v1.28】相場のこの倍率以上の値段だと、村人の客は買わない（AA-2） |
| 市場イベント | `events.enabled` | true | bool | 【v0.96】市場イベント（V章）。OFF で新しく起きず、進んでいるものも効かない |
| 市場イベント | `events.priceUp` / `events.priceDown` | true / true | bool | 【v0.96】値上がり・値下がりのイベントをそれぞれ起こす。両方 OFF で何も起きない（`events start` のコマンドは別） |
| 市場イベント | `events.forecast` | true | bool | 【v0.96】始まる前の日に、掲示板のニュースとチャットで予報を出す（イベントはいつも前の日に選ぶ。OFF でも始まる日は同じ） |
| 市場イベント | `events.notifyChat` | true | bool | 【v0.96】予報と始まりを、中心の市場から `board.radius` 以内にいるプレイヤーへチャットで知らせる |
| 市場イベント | `events.otherDimensions` | true | bool | 【v0.96】ネザー・エンドの市場も中心になれる。OFF でネザーだけのイベント（砦の崩落）は起きない |
| 市場イベント | `events.chancePerDay` | 0.4 | 0〜1 | 【v0.96】1日に新しいイベントが選ばれる確率 |
| 市場イベント | `events.maxActive` | 2 | 0〜20 | 【v0.96】同じ日に進むイベントの最大数（全次元で） |
| 市場イベント | `events.nearRadius` / `events.farRadius` | 128 / 640 | 0〜100000 | 【v0.96】中心の市場から、全部効く距離・効かなくなる距離（ブロック）。同じ品のイベント・商会の動きを重ねない距離も `farRadius` |
| 市場イベント | `events.strength` | 1.0 | 0〜2 | 【v0.96】イベントの倍率のずれ（m − 1）に掛ける強さ。0.5 で半分の効き |
| 市場イベント | `events.requestChance` | 0.5 | 0〜1 | 【v1.07】値上がりのイベントが届いている市場が、依頼を埋める時にイベントの品の依頼を出す確率（V-7）。0 で出さない |
| 流行 | `trend.durationDays` | 5.0 | 0.5〜60 | 【v0.46】村の流行（P章）を選び直す間隔（ゲーム内日、市場ごとにずらす） |
| 流行 | `trend.popularCount` / `trend.unpopularCount` | 1 / 1 | 0〜5 | 【v0.46】人気・不人気の商品グループの数（両方 0 で流行なし） |
| 流行 | `trend.popularMin` / `trend.popularMax` | 1.15 / 1.30 | 1〜5 | 【v0.46】人気のグループの基準価格に掛ける倍率の範囲 |
| 流行 | `trend.unpopularMin` / `trend.unpopularMax` | 0.80 / 0.90 | 0.1〜1 | 【v0.46】不人気のグループの基準価格に掛ける倍率の範囲 |
| 流行 | `trend.minGoods` | 2 | 1〜20 | 【v0.46】流行の候補になるのに、その市場が扱うグループの商品が何品以上必要か |
| 雇い人 | `staff.enabled` | true | bool | 【v0.48】雇い人（Q章）。OFF で雇えず、雇い人は止まる（所持金・品の受け取りと解雇はできる） |
| 雇い人 | `staff.maxPerPlayer` | 3 | 0〜50 | 【v0.48】1人が同時に雇える人数（辞めた雇い人は数えない） |
| 雇い人 | `staff.minReputationLevel` | 2 | 0〜5 | 【v0.48】雇うのに必要な、その市場での評判のレベル（M章。評判 OFF の時は条件なし） |
| 雇い人 | `staff.carrierHireFee` / `staff.clerkHireFee` | 300 / 300 | 0〜1億 | 【v0.48、v0.48.1 で運び屋を 500→300】契約金（c）。固定の給金がある時は最初の1日の分を含む |
| 雇い人 | `staff.carrierWagePerDay` / `staff.clerkWagePerDay` | 0 / 0 | 0〜1億 | 【v0.48、v0.48.1 で運び屋を 60→0、v0.83 で番頭を 30→0】働いている日ごとの固定の給金（c、雇い人の所持金から）。番頭の給金は v0.83 から売上の歩合（`staff.clerkCommission`） |
| 雇い人 | `staff.carrierCommission` | 0.2 | 0〜1 | 【v0.48.1】運び屋の歩合：往復ごとの利益（売上 − 売った品の仕入れ値）のこの割合を払う。利益が無い往復は払わない |
| 雇い人 | `staff.carrierSpreadMultiplier` | 0.6 | 0〜1 | 【v0.48.1、v0.83 で 0.5→0.6】運び屋の問屋値：買値と売値の差（スプレッド）をこの倍率にした値段で取引する |
| 雇い人 | `staff.carrierPriceImpact` | 0.35 | 0.05〜1 | 【v0.48.1、v0.83 で 0.25→0.35】運び屋が1単位売り買いするごとに動く相場 X（プレイヤーは 1） |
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
| 雇い人 | `staff.clerkCommission` | 0.10 | 0〜1 | 【v0.83】番頭の給金：売るたびに売上のこの割合を取る（残りが所持金に入る）。商人組合の会館があると × `development.guildHallClerkWageMultiplier`（Q-2） |
| 雇い人 | `staff.clerkPriceImpact` | 0.5 | 0.05〜1 | 【v0.83】番頭が1個売るごとに動く相場 X（プレイヤーは 1）。会館があるとさらに ÷ `development.guildHallClerkSpeedMultiplier`（Q-2） |
| 雇い人 | `staff.carrierRoamChoices` | 4 | 1〜30 | 【v0.83】行き先を「毎回選ぶ」運び屋が、出かけるたびに比べる近くの市場の数（Q-1） |
| 雇い人 | `staff.marketDailyUnits` | 2048 | 0〜100万 | 【v0.83】1つの市場で全員の雇い人が1日に売り買いできる数の合計（取引の単位）。超えると「混雑」で翌日まで待つ。0 で上限なし（Q-4） |
| 雇い人 | `staff.noMarginNoticeDays` | 1.0 | 0〜30 | 【v0.83】品を決めた運び屋が、この日数のあいだ儲からないと一度知らせる。0 で知らせない（Q-1） |
| 雇い人 | `staff.clerkOrders` | 3 | 0〜10 | 【v1.11】番頭1人が受けられる本日の掘り出し物の注文の数。0 で注文できない（Q-2） |
| 雇い人 | `staff.showEmployees` | true | bool | 【v0.83】番頭と雇った村にいる運び屋を、市場の近くに村人として立たせる（Q-6） |
| 村人 | `villager.coinTrades` | true | bool | 村人から買う時の代金をコインにする（H章、14a） |
| 村人 | `villager.wanderingTraderCoins` | true | bool | 【v0.21】行商人から買う時の代金もコインにする（`coinTrades` が ON の時だけ、14b） |
| 村人 | `villager.minGoodsPriceMultiplier` | 1.4 | 0〜10 | 【v0.22】村人・行商人が商品と同じ品を売る時の代金の下限＝基準価格 × この値 × 個数（0 で無効、H-3・14c） |
| 村人 | `villager.emeraldMultiplier` | 10 | 1〜64 | 【v1.16】村人・行商人にエメラルドで払う時の数＝バニラのエメラルドの数 × この値（H-3、Q62）。コインの代金は変わらない |
| 村人 | `villager.acceptEmeralds` | true | bool | 【v1.15】コインで取引する村人・行商人にも、支払い欄に置いたエメラルドで払えるようにする（市場の商品と同じ品はコインだけ。H-3、Q61） |
| 村人 | `villager.emeraldPrice` | 30 | 1〜10000 | エメラルド1個を何cとして換算するか（H-2、今後調整） |
| 表示 | `client.showDebugTooltip` | false | bool | 【v0.29 で実装】交易画面のツールチップに基準価格・今の倍率・在庫・回復予測を出す（A-4）。クライアント側の設定（各クライアントの同名ファイルから読み、サーバーからは同期しない） |
| 表示 | `client.balancePosition` | `INVENTORY_RIGHT` | `INVENTORY_RIGHT` / `BELOW_SELL_SLOT` / `TOP_RIGHT` | 【v0.14.3】交易画面の所持金の表示位置（A-4）。クライアント側の設定で、マルチプレイ中でも変更できる |
| 表示 | `client.trendPosition` | `AFTER_REPUTATION` | `AFTER_REPUTATION` / `TITLE_RIGHT` / `STATUS_ROW` | 【v0.65】交易画面の「│ 流行」の表示位置（P章）：タイトルの行の評判のすぐ後ろ／タイトルの行の右端（v0.63 までの位置）／一覧の下の状態表示の行の右端（状態の文はその分短く切る。「まとめて売る」の枠を開いている間は出さない）。クライアント側の設定 |
| 表示 | `client.sellAllExclude` | `[]` | アイテムIDの一覧 | 【v0.32】「まとめて売る」で売らないアイテム（確認の枠で行をクリックして切り替える。A-4） |
| 表示 | `client.sellAllInclude` | `[]` | アイテムIDの一覧 | 【v0.32】道具・防具（最初から除外）のうち、「まとめて売る」で売るアイテム |

---

← [[F. データ保存・マルチ対応|設計書-F-データ保存-マルチ対応]]　｜　[[目次|設計書]]　｜　[[H. 村人交易のコイン化【v0.12 追加、段階14】|設計書-H-村人交易のコイン化]] →

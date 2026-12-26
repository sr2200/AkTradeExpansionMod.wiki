> このページは [`docs/trade-mod-design.md`](https://github.com/sr2200/AkTradeExpansionMod/blob/main/docs/trade-mod-design.md) から自動で作っています。Wiki で直接編集しても、次に作り直した時に消えます。

## D. 地域ごとの品揃え

### D-1. 決定ロジック

市場が**作られた時に**決定し、保存する。その後は**市場のレベルが変わった時だけ**商品を足す・休止する（D-4。下がった時に減らすのは v0.27 から、Q21）。後でデータパックを変えたら `/aktradeex market reroll` で再抽選。

1. 市場位置の情報を集める：次元、バイオーム（タグ）、含まれる構造物（村・前哨基地など）、村タイプ（バイオームから `VillagerType` 相当を導出：plains/desert/savanna/snow/taiga/jungle/swamp）、生成元（自然生成 or クラフト設置）、**市場レベル**（D-4）。
2. 全 `market_profile` の `conditions` を評価し、合致したものから `priority` が最も高いものを採用（同点は `weight` で抽選）。プロファイルは一度決めたら保存し、レベルが上がっても変えない。
3. 商品を選ぶ。目標の商品数 `N` は市場レベルから決まる（D-4。`market.minGoods`〜`market.maxGoods`、既定 10〜20）。
   0. 商品定義に `auto_add` 条件がある商品（例：エメラルド貨）は、プロファイルに関係なく、条件に合う市場に入れる。これは `N` に数えない別枠。
   1. `always` の商品を入れる。
   2. 各 `pools` から `rolls` 回抽選する。候補は `min_level` ≤ 市場レベル の項目だけで、選ばれた商品は候補から外す（重複なし）。
   3. 数を `N` に合わせる：足りなければ、全プールの候補から重みに従って重複なしで追加抽選する。多ければ、`always` 以外からランダムに外す。候補が尽きて `N` に届かない場合は、ある分だけで作り、警告ログを出す。
   - 乱数のシードは `ワールドシード ^ 市場中心座標のハッシュ` → **同じ場所なら同じ品揃え**（再現性あり）。レベルが上がって商品を追加する時（D-4）は、シードに新しいレベルを混ぜる（`… ^ レベル`）。【v0.77】`market reroll` の回数（市場に保存する `rerolls`、無ければ 0）も混ぜる（`… ^ (回数 × 定数)`）。reroll するたびに別の品揃えになる。回数が 0 の市場（一度も reroll していない市場）のシードは今までと同じ。
4. 各商品について、ばらつき係数 `priceFactor = 1 + 乱数(−price.jitter 〜 +price.jitter)`（既定 ±15%）を抽選して**保存する**。
5. 基準価格は保存せず、使うたびに次の式で計算する：
   ```
   B = goods定義の base_price × プロファイルの倍率（base_price_multiplier × price_modifiers） × priceFactor × price.globalMultiplier
       × 不足品の倍率（K章。不足品でなければ 1） × 流行の倍率（P章） × 掘り出し物の倍率（D-5。`market.specialPriceMultiplier`）
   ```
   この B に、評判の効果（M章、見る人ごとに B と s を調整）を入れる。建物（N-4）の倉庫は Scap と r、時計塔は H を変える（B は変えない）。商会（O章）は B ではなく X を動かす。実装は `Market.params`。
   こうすることで、データパックで `base_price` を変えて `/reload` すると、既存市場にも反映される。

### D-2. データパック形式

配置：`data/<namespace>/ak_trade_expansion/market_profile/<name>.json` と `data/<namespace>/ak_trade_expansion/goods/<name>.json`

**商品定義（goods）**：商品のデフォルト値

```json
// data/ak_trade_expansion/ak_trade_expansion/goods/diamond_sword.json
{
  "item": "minecraft:diamond_sword",
  "base_price": 900,
  "elasticity": 16,
  "target_stock": 8,
  "max_stock": 24,
  "restock_per_day": 4,
  "spread": 0.4,
  "buy": true,
  "sell": true,
  "accept_damaged": false
}
```

- `buy` / `sell` は**プレイヤー視点**（`buy`=プレイヤーが買える、`sell`=プレイヤーが売れる）。
- 【v0.6】任意項目 `unit`（取引単位、既定1）：この数をまとめて1単位として売買する（B-5）。1個あたりの価値を 1c 未満にしたい商品に使う。
- 【v0.57】任意項目 `grade`（1〜5、既定 1）：その商品が本日の掘り出し物（D-5）になれる最低の市場レベル。同梱の商品は別紙 1-3 のグレード（表に無いネザー・エンドの品は、プロファイルの `min_level`）。設定で追加した商品は 1。
- 【v0.14.1】任意項目 `consume_per_day`（在庫が目標より多い時に1日に減る数）と `half_life_days`（相場のずれの半減期）：省略時は B-3 の消耗品の扱いに従う。
- 【v0.17】**設定ファイルで上書きできる**：設定の `goods`（商品ID → 値）に書いた値が、商品定義の同じ項目より優先される。書ける項目は `base_price`・`elasticity`・`target_stock`・`max_stock`・`restock_per_day`・`consume_per_day`・`half_life_days`・`spread`・`buy`・`sell`（範囲は商品定義と同じ。`buy` と `sell` を両方 false にすると、その商品を扱わなくなる）。商品ID の名前空間を省くと `ak_trade_expansion:` とみなす。管理コマンド `/aktradeex goods set <商品> <項目> <値>`・`/aktradeex goods reset <商品> [項目]`・`/aktradeex goods info <商品>`（データパックの値と設定の値を並べて表示）でも変えられ、変更は設定ファイルに保存してすぐ全市場に反映する。どの市場に並ぶか（プロファイル）はデータパックで変える。
- 【v0.27】**設定ファイルで商品を追加できる**（Q53）：設定の `goods` に、データパックに無い商品IDで `item`（アイテムID）と `base_price` を書くと、新しい商品になる。ほかの項目は省略時の既定値（`target_stock` 16 など）。例：`{"ak_trade_expansion:melon": {"item": "minecraft:melon", "base_price": 12}}`。存在しないアイテムは警告して無視する。追加した商品はどのプロファイルにも入らないが、どの市場でも「本日の掘り出し物」（D-5）として並ぶことがある。設定画面の「追加の商品と消耗品」画面でアイコンから選んで追加できる（商品IDは `ak_trade_expansion:<アイテムのパス>`、他Modのアイテムは `ak_trade_expansion:<名前空間>_<パス>`）。
- 【v0.6】任意項目 `auto_add`（条件のリスト。書式は market_profile の `conditions` と同じ）：書いてあれば、プロファイルに関係なく条件に合う市場がこの商品を扱う（D-1 手順0。商品数 `N` とは別枠）。空のリスト `[]` なら全市場。省略時は自動追加しない。条件は市場を作った時と `market reroll` の時に評価する。
- 省略可能な項目（`elasticity`, `max_stock`, `spread`, `accept_damaged` など）は省略すると全体設定（G章）の既定値を使う。**商品定義に書いてあればそちらが優先**。
- 付加情報（データコンポーネント）で区別が必要な商品は、任意項目 `components` で絞り込む。指定した付加情報が一致するアイテムだけを同じ商品として扱い、購入時はその付加情報を付けたアイテムを渡す。

```json
// data/ak_trade_expansion/ak_trade_expansion/goods/potion_healing.json
{
  "item": "minecraft:potion",
  "components": { "minecraft:potion_contents": { "potion": "minecraft:healing" } },
  "base_price": 120
}
```
※付加情報の書式は 26.3 のアイテムコンポーネントの JSON 形式（`/give` のコンポーネントと同じ、バニラのコーデックで読む）。同梱データには `components` 付きの商品はまだ無い（【v0.72】読み込み・市場の一覧に並ぶこと・付加情報の一致する品だけ売れることは、ワールドのデータパックに書いた治癒のポーションで、サーバーのゲーム内の自動テスト `goods_with_components` が確かめている）。`components` 未指定の商品は「付加情報なし（通常品）」のみ一致する（名前付き・エンチャント付きは別物として扱い、買い取らない。耐久減少品だけは減額買取が有効な時に例外として一致する、A-4）。

- 【v0.14】`components`・減額買取（`accept_damaged`）の取引処理と、C-2 の連動係数 `link`（任意項目、既定 1.0、0〜10）を段階11で実装した。`components` はサーバーの登録情報で解決してキャッシュし（`/reload` で作り直す）、購入時はその付加情報を付けて渡す。減額買取は耐久だけが減った品を残り耐久の割合で買い取る（売却額 = floor(通常の売値 × 残り耐久の割合)、最低1c。まず無傷の品から使う）。

**市場プロファイル（market_profile）**

```json
// data/ak_trade_expansion/ak_trade_expansion/market_profile/desert_village.json
{
  "display_name": { "translate": "ak_trade_expansion.profile.desert_village" },
  "priority": 10,
  "weight": 1,
  "conditions": [
    { "type": "ak_trade_expansion:structure", "structure": "#minecraft:village" },
    { "type": "ak_trade_expansion:villager_type", "villager_type": "minecraft:desert" }
  ],
  "pools": [
    {
      "rolls": { "min": 4, "max": 6 },
      "entries": [
        { "goods": "ak_trade_expansion:bread",  "weight": 10 },
        { "goods": "ak_trade_expansion:cactus", "weight": 8, "base_price_multiplier": 0.5 },
        { "goods": "ak_trade_expansion:water_bucket", "weight": 5, "base_price_multiplier": 2.0 }
      ]
    },
    {
      "rolls": 1,
      "entries": [
        { "goods": "ak_trade_expansion:diamond_sword", "weight": 1, "min_level": 4 },
        { "goods": "ak_trade_expansion:golden_apple",  "weight": 2, "min_level": 3 }
      ]
    }
  ],
  "always": ["ak_trade_expansion:wheat"],
  "price_modifiers": [
    { "item_tag": "#minecraft:sand", "multiplier": 0.5 },
    { "item": "minecraft:cactus", "multiplier": 0.7 }
  ]
}
```
※形式を示すための例（`water_bucket` のように同梱していない商品や、同梱データと違う値を含む）。同梱のプロファイルは別紙 3-5 と `market_profile/*.json`。実際のプロファイルは候補を最大レベルの商品数（既定20）以上用意する（D-3）。

- 【v0.7】`price_modifiers` は、タグで指定する `item_tag` と、1品だけ指定する `item` のどちらでも書ける。【v0.91】商品 ID で指定する `goods` も書ける（同じアイテムで `components` だけ違う商品に別の倍率を付ける、S-4）。ほかの Mod は、既存のプロファイルに `market_profile_addition`（S-4）で品と倍率を足せる。1つの商品に複数当てはまる場合は掛け合わせる。
- 【v0.5】各項目の任意項目 `min_level`（既定 1）：市場レベル（D-4）がこの値以上の時だけ候補になる。高級品ほど大きな町でしか扱わない、という表現に使う。

**条件の種類（段階7で実装済み）**

| type | 引数 | 意味 |
|---|---|---|
| `ak_trade_expansion:dimension` | `dimension` | 次元一致 |
| `ak_trade_expansion:biome` | `biome`（ID or `#タグ`） | 中心座標のバイオーム |
| `ak_trade_expansion:structure` | `structure`（ID or `#タグ`） | 中心がその構造物内 |
| `ak_trade_expansion:villager_type` | `villager_type`（例：`minecraft:plains`） | 村タイプ（v0.7：引数名を `type` から変更。条件の種類を表す `type` と重なるため） |
| `ak_trade_expansion:origin` | `natural` / `crafted` / `camp`（【v1.74】遠征の野営地、AB-24） | 生成元 |
| `ak_trade_expansion:distance_from_spawn` | `min`/`max` | スポーンからの距離（遠いほど高級品、等） |
| `ak_trade_expansion:expeditions` | — | 【v1.71】AK Spare Earth への遠征ができる時（その Mod があり、`adventure.expeditions` が ON）。遠征の許可証の `auto_add` に使う（AB-22） |
| `ak_trade_expansion:expedition_recovery` | — | 【v1.75】遠征の落とし物を預かる・回収する時（遠征ができて、`adventure.recovery` が ON）。遠征の保険証の `auto_add` に使う（AB-25） |
| `ak_trade_expansion:all_of` / `any_of` / `not` | 子条件 | 論理演算 |

- **ディメンションごとに扱う商品を変える**（Q10）：プロファイルは原則 `ak_trade_expansion:dimension` 条件で対象の次元を指定する。何も合致しない場合は、次元ごとの既定プロファイル `ak_trade_expansion:default_overworld` / `default_the_nether` / `default_the_end` を使う（他Modの次元は `ak_trade_expansion:default`）。いずれも `priority: 0`、条件なし。
- データパックは `/reload` で再読込。既存市場の**商品構成は変えない**が、`base_price`・`τ` 等の定義値は再読込値を使う（保存している状態 `X`, `S`, `priceFactor` は保持。`B` は D-1 の式で再計算）。

### D-3. 同梱する初期データ（目安）

> 具体的な商品一覧（155種の価格・弾力性・在庫）と各プロファイルの候補・重み・`min_level` は別紙 [goods-design.md](%E5%95%86%E5%93%81%E8%A8%AD%E8%A8%88%E6%9B%B8)（商品・品揃え設計書）にまとめる。別紙は v0.7 で採用し、その検討事項 G1〜G3 を本書に反映済み。

既定プロファイル：

- オーバーワールド：平原の村・砂漠の村・サバンナの村・雪原の村・タイガの村（`plains_village` 等）、ジャングル・沼地（`jungle`・`swamp`）、海辺（`coast`、v0.52。浜辺・海のバイオーム）、クラフト屋台（`crafted_stall`）、`default_overworld`
  - バニラの村は平原・砂漠・サバンナ・雪原・タイガの5種類だけで、**ジャングルと沼地には村が生成されない**。そのため `jungle`・`swamp` は村の条件を付けず、そのバイオームにプレイヤーが作った市場向けのプロファイルにする（v0.7 で修正）。海辺（`coast`）も同じく村の条件を付けない（v0.52）。
- ネザー：ピグリン風（金・ネザー素材）＝`default_the_nether`
- エンド：エンダーパール・シュルカー殻など＝`default_the_end`
- 他Modの次元：`default`
- 【v1.74】遠征の野営地：`expedition_camp`（生成元 `camp` の市場だけ。抽選せず、いつも同じ29種、AB-24）

商品数：155種（ネザー15種・エンド9種・花20種・海の品6種・原木10種・鉄とダイヤの装備と道具を含む。別紙 2章。花は v0.17、肉を生に切り替え・魚の追加は v0.26、原木5種とダイヤの防具・道具8種の追加は v0.27、ネザー・エンドの品・鉄の道具と防具・食料と作物・海の品・矢とモブの素材など50種の追加は v0.52、砂糖を外したのは v0.55、茶色の卵・青い卵の追加は v0.56、Minecraft 26.4 の氷玉の追加は v1.06、名産品8種（W-3）の追加は v1.09）。ほかに、すべての市場が扱うエメラルド貨（E-5。v0.29 までは村の市場だけ）と、【v1.37】古い金貨（AB-9、売るだけ）。【v1.41】遺物72種（AB-13、売るだけ、条件に合う市場が別枠で扱う）と【v1.45】骨董品4種（AB-15、遺物と同じ扱い）も 155種には数えない。エメラルドそのもの（`minecraft:emerald`）は商品にしない（Q24）。1市場が扱うのはそのうち 10〜20種（D-4）なので、各プロファイルの候補は最大レベルの商品数（20）以上を用意する。

### D-4. 市場の規模（レベル）【v0.5 追加】

村・町の規模に応じて市場のレベルが決まり、**レベルが高いほど扱う商品が多く、高級品も並ぶ**。

**規模の測り方**：次元によって測るものが違う。

- **オーバーワールド・他Modの次元**：市場の中心から水平半径 `market.levelRadius`（既定 64）以内にある**ベッドの数**（村人やプレイヤーの家を表す `minecraft:home` POI。`PoiManager` で水平距離を見て数える。高さは問わない）。村は家が多いほどベッドが多く、プレイヤーが作った町も家を建てるほど育つ（【v0.27.5】ただし `market.levelUsesVillagers` が ON の既定では、村人も必要。村人のいない拠点はレベル1のまま）。【v0.27.5】設定 `market.levelUsesVillagers`（既定 ON）の時は、同じ範囲の**村人の人数**でも測り（数え方は下のネザー・エンドと同じ）、ベッドで測ったレベルと村人で測ったレベルの**低い方**を市場のレベルにする（両方そろって初めてレベルが上がる。例：ベッド8個＝レベル2、村人13人＝レベル4 → レベル2）。OFF の時はベッドの数だけで測る。
- **ネザー・エンド**（v0.7、Q27）：ベッドが使えない（爆発する）ため、同じ水平半径・上下 ±32 ブロック以内にいる**村人（`minecraft:villager`）の人数**。行商人・ゾンビ村人は数えない。村人はネザー・エンドでは増やせないので、プレイヤーがポータルで連れて来た人数が市場の規模になる。村人はエンティティなので、周りのチャンクが読み込まれている必要があるが、測るのは誰かが画面を開いた時なので通常は問題にならない。

| レベル | 名前 | ベッド数（既定） | 村人の人数（ネザー・エンド、既定） | 商品数 N（既定 10〜20 の場合） |
|---|---|---|---|---|
| 1 | 集落 | 0〜4 | 0〜2 | 10 |
| 2 | 村 | 5〜9 | 3〜5 | 13 |
| 3 | 大きな村 | 10〜19 | 6〜11 | 15 |
| 4 | 町 | 20〜39 | 12〜23 | 18 |
| 5 | 都市 | 40〜 | 24〜 | 20 |

- 境目は設定 `market.levelThresholds = [5, 10, 20, 40]`（ベッド数）と `market.villagerThresholds = [3, 6, 12, 24]`（村人の人数。連れて来るのはベッドを置くより大変なので低めにする）。村人の境目は、ネザー・エンドと、`market.levelUsesVillagers` が ON の時のオーバーワールドで使う。
- 【v0.27.5】村人はエンティティなので、家の中で寝ている・畑に出ているなどで範囲の外にいると数えられない。そのためレベルが日によって上下することがある（`market.shrinkOnLevelDown` が ON なら、そのたびに商品が休止・再開する。D-4 の「レベルが下がった時」）。
- 商品数 `N = round(minGoods + (maxGoods − minGoods) × (レベル − 1) / 4)`。
- **測るタイミング**：市場を作った時と、誰かが画面を開いた時（ただし前回からゲーム内 `market.levelCheckIntervalDays`＝既定1日以上たっている場合だけ。POI の検索は重いため）。
- **レベルが上がった時**：新しい `N` になるまで、D-1 手順3と同じ方法（新しいレベルで候補になった `min_level` の商品を含む）で商品を追加する。追加した商品の `X` は C-1 の新規市場の初期相場と同じ計算、在庫 `S` は `T` から始める。画面を開いたプレイヤーに「市場が『町』に成長しました」のように知らせる。
- **レベルが下がった時**（ベッドが壊された、村人が死んだ等）【v0.27 で変更、Q21】：レベルを測った値まで下げ、新しい `N` になるまで、最後に並んだ商品から順に外す（`always` の商品・`auto_add` の商品・本日の掘り出し物は数えない・外さない）。外した商品は相場 `X`・在庫 `S`・相場の記録を保存しておき（休止中）、画面には出さない。外した商品の不足品（K章）も解除する。画面を開いたプレイヤーに「市場が『村』に縮小し、品揃えが減りました」のように知らせる。設定 `market.shrinkOnLevelDown` が OFF の時は v0.26 までどおり、レベルは最高到達値を保持し商品は減らさない。
- **レベルが戻った時**（v0.27）：まず休止中の商品を、最後に外したものから順に戻す。戻した商品は、休止していた間の回復（B-3）を済ませた状態から再開する。それでも `N` に足りない時だけ、上の「レベルが上がった時」の方法で新しい商品を選ぶ。
- 画面のタイトルにレベル名を出す（例：「平原の村 #12（町）」。市場名は C-4）。`/aktradeex market info` でもレベルとベッド数（ネザー・エンドは村人の人数）を表示する。
- `/aktradeex market reset` はレベルと商品構成を保持し、`market reroll` は現在のレベルで商品を選び直す（v0.27：休止中の商品と本日の掘り出し物も捨てる。v0.77：回数を数えて抽選の乱数に混ぜるので、同じ市場でも reroll のたびに品揃えが変わる。D-1）。
- 割り切り：ベッドを大量に置けばレベルを上げられる。どちらも手間に見合う程度の効果なので許容する。v0.27 からは、村人を一時的に連れて来て上げたレベルも、いなくなれば下がる（`market.shrinkOnLevelDown` が ON の時）。
- 保存（F-1）：休止中の商品は市場の `shelved`（商品ID・状態・外した時刻）に入れる。

### D-5. 本日の掘り出し物【v0.27 追加、Q54】

市場の規模に応じて、ふだんその市場が扱わない商品を1日だけ並べる。

- **選び直すタイミング**：ゲーム内の日付（`floor(時刻 ÷ 24000)`、時計は B-3 の `recovery.clock`）が変わってから、最初に誰かが画面を開いた時か取引した時。前日の掘り出し物はその時に外す（相場・在庫は捨てる）。
- **数**：設定 `market.specialGoods`（レベル1〜5ごと、既定 `[1, 1, 2, 2, 2]`）。0 で並ばない。
- 【v0.29】**評判の掘り出し物**：上の数に加えて `reputation.specialBonusCount`（既定1）品を選び、評判のレベルが `reputation.specialBonusLevel`（既定4）以上のプレイヤーにだけ見せる（画面・掲示板に出ず、買えない）。保存は市場の `bonus_specials`（M章）。
- **候補**：すべての商品定義（データパックと、設定で追加した商品、D-2）のうち、購入できる（`buy`）・取引単位1・`auto_add` でない・その市場が今扱っていない・休止中（D-4）でない商品。プロファイルは問わない（ネザーの品が村に並ぶこともある）。商品として定義されていないアイテムは並べない。
- 【v0.57】**市場の規模に合わせる**：`market.specialUseGrade`（既定 ON）の時は、商品の `grade`（D-2）が市場のレベル以下のものだけを候補にする（ダイヤの防具はレベル5から、など）。v0.56 までは規模を問わず、小さな集落にもエリトラやダイヤの防具が並んでいた。
- **抽選**：シードは `市場のシード ^ (日付 × 定数)`。同じ市場・同じ日なら同じ品になる。【v0.57】候補ごとの重みは `(B ÷ 20)^(−market.specialPriceExponent)`（B は商品定義の基準価格、既定 0.3。パン 20c が 1、500c の品は約 0.38、4,800c の品は約 0.19）で、高い品ほど出にくい。0 にすると v0.56 までと同じく全候補が同じ確率。既定では、1品あたり 500c 以上の品が選ばれる確率はレベル5で約2.4%、レベル4で約1%（v0.56 までは規模によらず約10%）、100c 以上はレベル5で約7%（同 約20%）。
- **価格と在庫**：ばらつき係数 `priceFactor` は通常の商品と同じく抽選し、基準価格に `market.specialPriceMultiplier`（既定 1.2）を掛ける（D-1 の式の倍率に入る）。`X` は 0 から、在庫は `max(1, floor(T × market.specialStockRatio))`（既定は目標在庫の半分）から始める。その後の回復（B-3）は通常の商品と同じ。売却もできる（売った分はその日の終わりに消える）。
- **扱い**：商品数 `N`（D-4）に数えない。不足品（K章）には選ばない。掲示板（I章）には他の商品と同じく出る。画面では名前の前に★を付けて水色で表示し、マウスを乗せると「本日の掘り出し物（ゲーム内で1日たつと入れ替わります）」。
- **レベルが上がった時**に、その日の掘り出し物が通常の商品として選ばれた場合は、掘り出し物の印を外して通常の商品にする（価格の上乗せは消え、在庫はそのまま）。
- 保存（F-1）：市場の `specials`（商品IDの一覧）と `special_day`（選んだ日付）。
- 【v0.79】**目利きの店**（N-4）のある市場は、掘り出し物の数が `development.appraiserExtraSpecials`（既定 1）品増え（評判の掘り出し物は別）、基準価格に `market.specialPriceMultiplier` の代わりに `development.appraiserSpecialPriceMultiplier`（既定 1.0＝上乗せなし）を掛ける。数は次の日の選び直しから、値段はすぐに変わる。

---

← [[C. 距離による影響|設計書-C-距離による影響]]　｜　[[目次|設計書]]　｜　[[E. 通貨|設計書-E-通貨]] →

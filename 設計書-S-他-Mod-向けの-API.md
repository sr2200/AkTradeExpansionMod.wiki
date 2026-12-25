> このページは [`docs/trade-mod-design.md`](https://github.com/sr2200/AkTradeExpansionMod/blob/main/docs/trade-mod-design.md) から自動で作っています。Wiki で直接編集しても、次に作り直した時に消えます。

## S. 他 Mod 向けの API【v0.62 追加、v0.91 で書き換えとお金・データの拡張を追加、v0.93 で品の値付けを追加、v0.97 で依頼の種類を追加】

ほかの Mod が、取引や相場の変化を受け取ったり、市場と値段を読んだり、決まった形で相場とお金を動かしたりできるようにする。パッケージ `com.akf.tradeexpansion.api` のクラス（`TradeExpansionApi`・`TradeExpansionEvents`・`ItemValuation`【v0.93】）と、S-4 のデータパックの形式だけを公開の API とし、それ以外のクラスは版ごとに変わってよい。互換を壊す変更をしたら `TradeExpansionApi.VERSION`（今は 1）を上げる。イベントの種類・メソッド・記録の項目を足すのは互換を壊さない変更とする（v0.91 の追加でも 1 のまま）。

使う側の Mod は、この Mod を compileOnly で依存し、入っている時だけ（`FabricLoader.isModLoaded("ak_trade_expansion")`、またはこの Mod 用の entrypoint から）API のクラスを読み込む。こうすると、この Mod が無くても動く。

**1.0 からの約束（v1.19 で決めた）**：パッケージ `com.akf.tradeexpansion.api` にある公開のクラス・メソッド・イベント・レコード（S-1〜S-3・S-7〜S-9、データでの拡張の形 S-4）はすべて約束する。1.x の間は消さず、引数や意味を変えない（足すのはよい。足したものには javadoc に `@since` を書く）。変える時は大の版上げ（2.0）にする。`api` の外のクラスは約束しない（ほかの Mod は使わない）。

### S-1. イベント（`TradeExpansionEvents`）

Fabric API の `Event` で作る。どれもサーバーのスレッドで、変更が終わった後に呼ぶ。

| イベント | 呼ぶ時 | 渡すもの |
|---|---|---|
| `TRADE` | プレイヤーの取引が成立した後。交易画面の売買（`Source.SCREEN`）と、まとめて売る（`Source.SELL_ALL`、商品ごとに1回） | `Trade`：プレイヤー、市場 ID、商品 ID、アイテム ID、買ったか、取引単位の数、アイテムの数、合計（銅貨換算）、カード払いか、`Source` |
| `STAFF_TRADE`【v0.91】 | 雇い人（Q章）が市場で売り買いした後（商品と市場ごとに1回）。運び屋の仕入れ・売り・帰りの荷、番頭の売り | `StaffTrade`：サーバー、持ち主の UUID と名前（持ち主はオフラインのこともある）、雇い人の番号、役（`StaffRole.CARRIER`／`CLERK`／【v1.61】`EXPLORER`）、市場 ID、商品 ID、アイテム ID、買ったか、取引単位の数、アイテムの数、合計 |
| `REQUEST_COMPLETED`【v0.91】 | プレイヤーが依頼を納品した後（依頼ごとに1回。荷箱をまとめて配った時は1箱ごと） | `RequestCompleted`：プレイヤー、種類（`RequestKind.GOODS`：品の依頼 J-1／`CARGO`：運送の依頼 J-2／`ADVENTURE`：冒険の依頼 AB-2（1.1.0 から。商品 ID は構造物の ID、アイテム ID は `minecraft:filled_map`）／`RELIEF`：救援の依頼が集まった AB-7（1.1.0 から。最後に届けた人に1回、数は依頼の全部の数、報酬はその人の最後の届けの分））、納品した市場 ID、元の市場 ID（CARGO は荷箱を受け取った市場、GOODS は納品した市場と同じ）、商品 ID、アイテム ID、数、報酬（CARGO は戻ってくる保証金を入れない。嵐の割り増し U-3 は入れる）、カードの口座に入ったか |
| `MARKETS_CHANGED` | 市場の状態が変わった後（その市場の画面を開いている人に新しいスナップショットを送る時、`TradeService.broadcast`）。取引と波及先・まとめて売る・雇い人・依頼・発展・商会・管理コマンド・`clock advance`（全市場）・`recordExternalTrade`（S-3） | サーバー、変わった市場の ID の集合 |

- `STAFF_TRADE` は、雇い人の売買で相場が動いた時に呼ぶ（その後で `MARKETS_CHANGED` も来る）。雇い人の所持金・ログが更新されるのはこのイベントの後。
- 村人との取引は、どのイベントにも入れない。
- 時間による回復では `MARKETS_CHANGED` は来ない（遅延評価、B-3）。値段が要る時に読む。

### S-2. 読み取り（`TradeExpansionApi`）

サーバー側で、サーバーのスレッドから呼ぶ。値段は市場そのものの値段（評判の効果・まとめ買い割引は入れない）で、読む時に市場の時計（B-3）まで時間による回復を進める（プレイヤーが画面を開いた時と同じ）。

| メソッド | 内容 |
|---|---|
| `markets(server)` / `market(server, id)` | 市場の一覧／1つ（`MarketInfo`：ID・次元・中心・名前・レベル・扱う商品 ID） |
| `nearestMarket(level, pos, radius)` / `marketsWithin(level, pos, radius)` | 一番近い市場／半径内の市場（C-2 の索引で探す） |
| `quote(server, marketId, goods)` | 値段（`Quote`：1取引単位の買値・売値、在庫、取引単位）。扱っていなければ空 |
| `goodsOf(item)` | そのアイテムの商品 ID（同じアイテムで `components` が違う商品があるので複数） |
| `marketTime(level)` | 市場の時計の今の時刻（tick） |
| `bankBalance(server, uuid)`【v0.91】 | 口座の残高（銅貨換算）。プレイヤーがオンラインなら利息（E-7）を今まで進めてから読む。オフラインなら次に口座に触れた時に進む |
| `cash(player)`【v0.91】 | 持っている現金（財布と硬貨、E-6） |

### S-3. 書き換え（`TradeExpansionApi`、v0.91）

「プレイヤーに取引させる」ことは API に入れない（距離・評判・カード・品不足・進捗などの確認を通らない抜け道になるため）。決まった目的のものだけを入れる。どれもサーバーのスレッドから呼ぶ。

| メソッド | 内容 |
|---|---|
| `recordExternalTrade(server, marketId, goods, buy, units)` | ほかの Mod の店などで売り買いがあったことを相場に反映する。`units` 取引単位を買った（`buy`）／売ったことにして、圧力 X と在庫 S をプレイヤーの取引（`PriceModel.applyBuy`／`applySell`）と同じだけ動かし、周りの市場に波及させ（C-2）、画面を開いている人に送り直して `MARKETS_CHANGED` を呼ぶ。買いは在庫まで、売りは在庫の上限までで止め、実際に反映した数を返す（市場や商品が無い・その向きを扱っていない・在庫が無いなら 0）。`units` は 1〜`MAX_EXTERNAL_UNITS`（2304）で、外なら例外。アイテムとお金は呼んだ側が動かし、評判・発展度・品不足・依頼・手帳・進捗は動かない。`TRADE` は呼ばない |
| `deposit(server, uuid, amount)` | 口座に入れる（オフラインの人にも入れられる）。オンラインなら利息を進めてから入れ、銀行タブの残高を送り直す |
| `withdraw(server, uuid, amount)` | 口座から引く。残高が足りなければ `false` で何も変えない |
| `giveCash(player, amount)` | 現金で渡す。財布に入る分は財布に、残りは一番少ない枚数の硬貨で。入らない硬貨は足元に落とす（E-3） |
| `takeCash(player, amount)` | 現金で受け取る（財布 → 硬貨の順、お釣りは返す。E-6）。足りなければ `false` で何も変えない |

- 金額は銅貨換算の `long`。負の金額は例外。
- 使い道の例：品評会の賞金（AK Garden Breeding、S-6）、クエスト Mod の報酬、ほかの Mod の店の売上を相場に反映する。

### S-4. データでの拡張（v0.91）

ほかの Mod やデータパックが、この Mod の同梱データを上書きせずに足せるようにする。この Mod が入っていない時に読まれないよう、ほかの Mod の jar に入れる時は `"fabric:load_conditions": [{"condition": "fabric:all_mods_loaded", "values": ["ak_trade_expansion"]}]` を付ける。

**市場プロファイルへの追加（`market_profile_addition`）**

配置：`data/<namespace>/ak_trade_expansion/market_profile_addition/<name>.json`

```json
{
  "profiles": ["ak_trade_expansion:snowy_village", "ak_trade_expansion:taiga_village"],
  "pools": [
    { "rolls": 1, "entries": [ { "goods": "ak_garden:cut_flower_frost", "weight": 3, "base_price_multiplier": 1.2 } ] }
  ],
  "always": [],
  "price_modifiers": [ { "goods": "ak_garden:cut_flower_frost", "multiplier": 1.3 } ]
}
```

- `profiles` に書いたプロファイル（D-2）の後ろに、`pools`（別の抽選として足す）・`always`（同じ ID は1つにする）・`price_modifiers` を足す。`profiles` のほかは省略できる。
- 読み込みはプロファイルの後。ファイルは ID の順に重ねる。無いプロファイルを指定したら、ログに警告を出してそのプロファイルだけ飛ばす。
- プロファイルと同じく、すでにある市場の商品構成は変えない（新しくできた市場と `market reroll` から効く。価格倍率は `/reload` からすぐ効く）。

**価格倍率を商品で指定する（`price_modifiers` の `goods`）**

- `price_modifiers` の項目に、`item_tag`・`item` に加えて `goods`（商品 ID）を書けるようにする（どれか1つ）。同じアイテムで付加情報（`components`）だけが違う商品（例：品種ごとの切り花）に、別々の倍率を付けるのに使う。プロファイルそのもの（D-2）にも書ける。

### S-5. 配り方（v0.91）

- `gradlew build` で、Mod の jar・sources の jar に加えて、API だけの jar（`ak_trade_expansion-<版>-api.jar`、`com.akf.tradeexpansion.api` のクラスだけ）と javadoc の jar（API だけ）を作る。配布用 zip（`releaseZip`）には Mod の jar だけを入れる。
- `gradlew publishToMavenLocal` で、自分のパソコンの Maven（`~/.m2`）に `com.akf.tradeexpansion:ak_trade_expansion:<版>` として入れる（Mod の jar・api・sources・javadoc）。自作の Mod（AK Garden Breeding など）は `mavenLocal()` から依存する。
- 公開の Maven は、ほかの作者が使いたくなってから考える（Modrinth に公開すれば `maven.modrinth:<slug>:<版>` でも依存できる。GitHub Packages は取る側にもログインが要るので向かない）。

### S-6. AK Garden Breeding との連携の計画

別の Mod「AK Garden Breeding（庭と品種）」（Mod ID `ak_garden`、設計中。案は `../NextMod案/案９.md`）との連携のための計画。Garden 側は、この Mod が入っている時だけ連携する（無くても全部遊べる）。

| Garden のやりたいこと | この Mod の仕組み | 状況 |
|---|---|---|
| 名前付き品種の切り花を売る | 商品データ（D-2）の `components` に `ak_garden:variety` を指定し、`fabric:load_conditions` 付きで Garden の jar に入れる | 今のままでできる。`components` は「書いた付加情報がすべて同じで、ほかの付加情報が無い」時だけ一致する（D-2）ので、切り花には品種名だけを持たせる（作った人などを付加情報に入れると売れなくなる） |
| 村ごとに好まれる品種 | S-4 の `market_profile_addition` と、`price_modifiers` の `goods` | v0.91 で追加 |
| 決まった遺伝子の種を市場で売る | 商品データの `components` に遺伝子を書いて、売るだけにする（`sell: false`） | 今のままでできる（買い取りは遺伝子が1つずつ違うので一致しない） |
| 品評会の賞金をコインで払う | S-3 の `deposit`・`giveCash` | v0.91 で追加 |
| どの切り花・株・種も売る（珍しい品種・登録品種・世代の進んだ株ほど高く） | 品の値付けの仕組み（`ItemValuation`、S-7）と、`auto_add: []` の商品（どの市場にも並ぶ、D-1 手順0） | v0.93 で追加 |
| 「寒さに強い赤い八重」のような性質で決める依頼 | 依頼の種類を足す仕組み（`RequestProvider`、S-8）：何がほしいか（題・絵・数・値打ち）と、どの品を受け付けるかをほかの Mod が決める。依頼の保存に省略可能な項目 `custom` を足した（F-1） | v0.97 で追加 |
| 花屋の建物 | 建物の種類（`FacilityKind`）を ID にし、ほかの Mod が建物の定義（`kind` に名前空間つきの ID）・構造物・データの効果（`bonus`）で建物を足せるようにした（N-12） | v0.98 で追加 |

- 検証：読み取りは中身が既存の処理（`MarketRegistry`・`PriceModel`）を呼ぶだけなので単体テストは無い。S-4 の重ね方と `goods` の価格倍率は単体テスト `MarketProfileAdditionTest`、イベント・`recordExternalTrade`・お金はゲーム内の自動テスト（`ServerApiCases`、チェックリスト 46章）。

### S-7. 品の値付け（`ItemValuation`、v0.93）

付加情報が1つずつ違う品（遺伝子を持つ株・種など）は、`components`（D-2）の全部一致では商品にできない。そこで、ほかの Mod が「この商品として、この品を何倍の値段で買い取るか」をコードで決められるようにする。

```java
// 共通の初期化（ModInitializer）で。サーバーとクライアントの両方で同じ登録をする
ItemValuation.register(Identifier.parse("ak_garden:any_cut_flower"), stack -> stack.is(CUT_FLOWER) ? 1.0 + 0.3 * rarity(stack) : -1);
```

| 決まり | 内容 |
|---|---|
| 登録 | `ItemValuation.register(goods, valuation)`。商品1つに1つ（同じ商品にもう一度登録したら置き換え、ログに警告）。商品の定義（D-2）は別にデータで作る。売るだけの商品（`buy: false`）にする |
| 答え | `ratio(stack)`：1個あたりの売値に掛ける倍率（0 より大きく 100 以下。上は 100 で切る）。その商品として買い取らない品なら 0 以下を返す。1個の値段は B-5 の逐次価格 × 倍率の切り捨て（最低1c、減額買取 A-4 と同じ）。`X`・`S` の変化は普通の品と同じ（1個につき +1） |
| 同じ答え | 値段はクライアントのプレビュー（A-4）でも同じ計算をする。登録は共通のコード（`src/main`）で、サーバーとクライアントの両方で同じ答えを返すこと。違うと確定の時に `PRICE_CHANGED` になる。例外を投げたら、その品は買い取らない |
| ほかの商品が先 | その市場がほかに扱っている商品（売れて、そのプレイヤーに見えるもの）にぴったり一致する品（`components` の全部一致と、減額買取の品）は、値付けの商品では買い取らない。例：名前付き品種の切り花の商品がある市場では、その切り花はその商品で売る。無い市場では値付けの商品で売る。まとめて売る（A-4）で同じ品を2回数えないため |
| 売る順 | 値付けの商品は、倍率の高い品から売る（プレビューと確定で同じ順） |
| 使う所 | 交易画面の売り・まとめて売る・売却スロット（置いた品の商品を選ぶ）。依頼の納品（J章）・雇い人（Q章）・品不足の数（K章）の品の数え方は今のまま（全部一致だけ） |

- 値付けの商品の行の単価は、倍率 1 の値段を出す。実際の値段は数量を選んだ時のプレビューに出る。
- 商品の名前は、`components` の `minecraft:item_name`（と `minecraft:lore`）で付けるとよい（行と右パネルの名前はアイテムの名前を出すため）。付加情報が違うので、全部一致で同じ品とみなされることもない。
- どの市場にも並べるには、商品に `"auto_add": []`（D-1 手順0。商品の数 N に入らず、前からある市場にも開いた時に足される）を付ける。

### S-8. 依頼の種類（`RequestProvider`、v0.97）

依頼（J章）は「商品を何個」の形で、付加情報が1つずつ違う品（遺伝子を持つ株など）や、性質で決める依頼（「寒さに強い赤い八重」）は出せない。そこで、ほかの Mod が依頼の種類を足せるようにする。種類は「何がほしいか」（題・絵のアイテム・数・値打ち）と「どの品なら受け付けるか」だけを決め、報酬・難易度・期限・評判・発展度などは普通の依頼と同じに計算する。

```java
// 共通の初期化（ModInitializer）で。サーバーとクライアントの両方で同じ登録をする
RequestProvider.register(Identifier.parse("ak_garden:flower"), new RequestProvider() {
	public double chance(TradeExpansionApi.MarketInfo market) { return 0.35; }
	public Optional<Offer> create(TradeExpansionApi.MarketInfo market, RandomSource random) {
		return Optional.of(new Offer("color=red;form=double;adapt=cold", Component.translatable("..."), TULIP_PLANT_ID, 2, 240));
	}
	public boolean accepts(String data, ItemStack stack) { return /* data に合う株か */; }
});
```

| 決まり | 内容 |
|---|---|
| 登録 | `RequestProvider.register(kind, provider)`。種類の ID 1つに1つ（もう一度登録したら置き換え、ログに警告）。共通のコード（`src/main`）で登録する（クライアントも持っている数を数えるのに使う） |
| 出る時 | 依頼の枠（`quest.maxPerMarket`・依頼所の分）を埋める時、まだその市場にその種類の依頼が無ければ、登録の順に `chance(市場)`（0〜1）の確率で、その種類の依頼を作る（`create`）。空なら普通の依頼にする。1つの市場に、同じ種類の依頼は同時に1つまで（普通の依頼の「同じ品は2件出さない」と同じ） |
| 中身（`Offer`） | `data`（種類が自分で読む文字。依頼と一緒に保存し、`accepts` に渡す）、`title`（依頼の一覧に品の名前の代わりに出す）、`icon`（一覧の絵のアイテム）、`quantity`（納める数、1 以上）、`value`（納める品の全部のその市場での値打ち、銅貨） |
| 報酬と難易度 | `value × price.globalMultiplier` を普通の依頼の金額（J章の `B × 数量`）として、同じ式で難易度（★1〜3）と報酬を出す。期限・評判（★★★の制限・受けた依頼の評判）・発展度・手帳の記録（仕入れ値は 0）・進捗も同じ |
| 納品 | 「納品する」で、持ち物と売却スロットから `accepts(data, 品)` が true の品を数だけ取る（S-7 の値付けと同じ数え方。種類が例外を投げたら、その品は受け付けない）。`REQUEST_COMPLETED`（S-1）は `kind = GOODS`、`goods` は種類の ID、`item` は絵のアイテム |
| 保存 | 依頼（F-1 の `requests`）に省略可能な項目 `custom`（`data`・`title`・`icon`）を足す。このとき依頼の `goods` は種類の ID。前の版の保存はそのまま読める |
| 種類が無い時 | その Mod を外して種類が登録されていなければ、その種類の依頼は次に依頼を見直した時（交易画面を開いた時など）に消える。消えた依頼を受けていた人の評判は下げない |
| 交易画面 | 依頼タブの一覧と右パネルに、題・絵・数を出す。「持っている数」は `accepts` で数える。絵のアイテムの上のツールチップは題 |

- 輸送依頼（J-2）・品不足（K章）・雇い人（Q章）には使わない。

### S-9. 建物の見た目（`FacilityLook`、v1.13）

村の建物（N章）を、ほかの Mod の品の見た目で建てられるようにする（遊び方は N-13）。

```java
// 共通の初期化（ModInitializer）で。クライアントもボタンの説明に accepts を使う
FacilityLook.register(Identifier.parse("ak_blueprints:blueprint"), new FacilityLook() {
	public boolean accepts(ItemStack stack) { return /* 設計図か */; }
	public Optional<Component> refuse(MinecraftServer server, TradeExpansionApi.MarketInfo market, Identifier kind, ItemStack stack) {
		return /* 使えない理由、使えるなら空 */;
	}
	public Optional<CompoundTag> save(ItemStack stack) { return /* 建物と一緒に保存するもの */; }
	public Optional<StructureTemplate> template(MinecraftServer server, CompoundTag data) { return /* 構造物 */; }
});
```

| 決まり | 内容 |
|---|---|
| 登録 | `FacilityLook.register(id, look)`。ID 1つに1つ（もう一度登録したら置き換え、ログに警告）。共通のコード（`src/main`）で登録する |
| `accepts` | 品がこの見た目の品か。サーバーとクライアントの両方で呼ぶので、速く・副作用なく |
| `refuse` | サーバー。その市場・その建物の種類（`kind`）に使えない理由。空なら使える |
| `save` | サーバー。建物と一緒に保存する NBT。空なら使えない |
| `template` | サーバー。保存した NBT から構造物を作る。同梱の建物と同じく北向き（正面が `z = 0`、扉が `x = 幅 / 2`）。作れない時（データが消えた）は空。答えは 16 個まで覚えておき、データパックを読み直した時に忘れる |
| 例外 | 見た目が例外を投げたら、その品は使えない（ログに警告）。完成の時に作れなければ、同梱の見た目で建てる |

---

← [[R. 進捗【v0.49 追加】|設計書-R-進捗]]　｜　[[目次|設計書]]　｜　[[T. 商人の手帳と朝の日報【v0.81 追加】|設計書-T-商人の手帳と朝の日報]] →

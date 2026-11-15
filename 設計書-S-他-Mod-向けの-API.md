> このページは [`docs/trade-mod-design.md`](https://github.com/sr2200/AkTradeExpansionMod/blob/main/docs/trade-mod-design.md) から自動で作っています。Wiki で直接編集しても、次に作り直した時に消えます。

## S. 他 Mod 向けの API【v0.62 追加】

ほかの Mod が、取引や相場の変化を受け取ったり、市場と値段を読んだりできるようにする。パッケージ `com.akf.tradeexpansion.api` の2つのクラスだけを公開の API とし、それ以外のクラスは版ごとに変わってよい。互換を壊す変更をしたら `TradeExpansionApi.VERSION`（今は 1）を上げる。

### S-1. イベント（`TradeExpansionEvents`）

Fabric API の `Event` で作る。どれもサーバーのスレッドで、変更が終わった後に呼ぶ。

| イベント | 呼ぶ時 | 渡すもの |
|---|---|---|
| `TRADE` | プレイヤーの取引が成立した後。交易画面の売買（`Source.SCREEN`）と、まとめて売る（`Source.SELL_ALL`、商品ごとに1回） | `Trade`：プレイヤー、市場 ID、商品 ID、アイテム ID、買ったか、取引単位の数、アイテムの数、合計（銅貨換算）、カード払いか、`Source` |
| `MARKETS_CHANGED` | 市場の状態が変わった後（その市場の画面を開いている人に新しいスナップショットを送る時、`TradeService.broadcast`）。取引と波及先・まとめて売る・雇い人・依頼・発展・商会・管理コマンド・`clock advance`（全市場） | サーバー、変わった市場の ID の集合 |

- 雇い人の売買・村人との取引は `TRADE` に入れない（雇い人の売買で相場が動いた時は `MARKETS_CHANGED` が来る）。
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

- 書き換え（取引・相場の変更）は API に入れない（取引の確認や評判などの処理を通らなくなるため）。必要になったら別に考える。
- 検証：純粋な計算ではないので単体テストは無い。中身は既存の処理（`MarketRegistry`・`PriceModel`）を呼ぶだけ。

---

← [[R. 進捗【v0.49 追加】|設計書-R-進捗]]　｜　[[目次|設計書]]　｜　[[3. 数値例|設計書-3-数値例]] →

> このページは [`docs/trade-mod-design.md`](https://github.com/sr2200/AkTradeExpansionMod/blob/main/docs/trade-mod-design.md) から自動で作っています。Wiki で直接編集しても、次に作り直した時に消えます。

## 0. ローダー選定：Fabric を推奨

| 観点 | Fabric | NeoForge |
|---|---|---|
| 最新版への追従 | 速い（スナップショットから追従） | やや遅れることがある |
| 本Modに必要な機能（アイテム/ブロック/画面/通信/SavedData/データパック/コマンド） | すべて Fabric API で可 | すべて可 |
| 設定ファイル | 標準機能なし（自作 or ライブラリ） | `ModConfigSpec` が標準 |
| 学習資料 | 公式Docsが整理されている、軽量で全体像を掴みやすい | Docs充実、ただし仕組み（イベントバス/Capability等）が多い |
| ビルドの軽さ | 軽い | やや重い |

**結論：Fabric のままでよい。** 本Modはバニラのクラスに深く手を入れず（Mixin は必要な所だけに使う：財布の自動収納（E-6）、村のテンプレートプールへの建物の追加（段階9）、村人交易のコイン化（H章）など）、独自ブロック・独自画面・独自データで完結する設計にするため、NeoForge の強み（Capability、標準Config、大型Mod連携）がほとんど効きません。唯一の不足は Config ですが、JSON + Codec で自作します（G章）。
NeoForge を選ぶべきなのは「Create 等の NeoForge 専用大型Modと同じModパックに入れたい」場合のみです（Q4）。

---

[[目次|設計書]]　｜　[[1. 確認事項（質問リスト）|設計書-1-確認事項]] →

> このページは [`docs/trade-mod-design.md`](https://github.com/sr2200/AkTradeExpansionMod/blob/main/docs/trade-mod-design.md) から自動で作っています。Wiki で直接編集しても、次に作り直した時に消えます。

## 付録C：開発を始めた時の記録

開発を始めた頃（v0.3〜v0.4）に決めたこと・分かったこと。今の仕様ではなく、経緯として残す。

### C-1. ローダーの選定：Fabric（旧 0章）

| 観点 | Fabric | NeoForge |
|---|---|---|
| 最新版への追従 | 速い（スナップショットから追従） | やや遅れることがある |
| 本Modに必要な機能（アイテム/ブロック/画面/通信/SavedData/データパック/コマンド） | すべて Fabric API で可 | すべて可 |
| 設定ファイル | 標準機能なし（自作 or ライブラリ） | `ModConfigSpec` が標準 |
| 学習資料 | 公式Docsが整理されている、軽量で全体像を掴みやすい | Docs充実、ただし仕組み（イベントバス/Capability等）が多い |
| ビルドの軽さ | 軽い | やや重い |

**結論：Fabric のままでよい。** 本Modはバニラのクラスに深く手を入れず（Mixin は必要な所だけに使う：財布の自動収納（E-6）、村のテンプレートプールへの建物の追加（段階9）、村人交易のコイン化（H章）など）、独自ブロック・独自画面・独自データで完結する設計にするため、NeoForge の強み（Capability、標準Config、大型Mod連携）がほとんど効きません。唯一の不足は Config ですが、JSON + Codec で自作します（G章）。
NeoForge を選ぶべきなのは「Create 等の NeoForge 専用大型Modと同じModパックに入れたい」場合のみです（Q4）。

### C-2. 最初の目標と、書き始めた時の注意

- 最初の目標は段階3（MVP、5-1）にした。ここまでで Mod 開発の基本（登録・画面・通信）をひと通り経験できる。
- 書き始めた時の注意（v1.26 まで先頭にあった）：26.x 系は難読化が撤廃され、Fabric でも Mojang 公式名（`Item`, `AbstractContainerMenu`, `SavedData` など）で開発する前提で書いています。Fabric API の各モジュール名・クラス名はバージョンごとに改名されることがあるため、実装着手時に [Fabric 公式 Docs](https://docs.fabricmc.net/) と テンプレートジェネレーター（fabricmc.net/develop/template）で最新版を確認してください。実装で確認できた API は **付録A（26.3 API 確認結果）** にまとめ、本文の「（要確認）」はすべて「（確認済：付録A）」に改めた（v0.66 で残りも解消）。
- **開発環境の注意（v0.4 で判明）**：プロジェクトを OneDrive の同期フォルダに置くと、Gradle が古いビルド成果物を消せずに `Failed to clean up stale outputs` で失敗することがある（Loom も警告を出す）。その場合は `build` フォルダを削除して再実行する。根本的には OneDrive の外（例：`C:\dev\`）に置くのが望ましい。（今の手順は CLAUDE.md）

### C-3. JUnit の追加

**JUnit の追加**（テンプレートには含まれていない）：`build.gradle` に以下を追記し、テストは `src/test/java` に置く。`core/` パッケージは Minecraft に依存しないので、ゲームを起動せずに `gradlew test` で実行できる。

```groovy
dependencies {
	testImplementation platform("org.junit:junit-bom:5.12.2")   // v0.4 でこの版で動作確認済み
	testImplementation "org.junit.jupiter:junit-jupiter"
	testRuntimeOnly "org.junit.platform:junit-platform-launcher"
}

test {
	useJUnitPlatform()
}
```

---

← [[付録B：改版履歴|設計書-付録B-改版履歴]]　｜　[[目次|設計書]]

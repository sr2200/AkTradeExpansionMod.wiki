> このページは [`docs/trade-mod-design.md`](https://github.com/sr2200/AkTradeExpansionMod/blob/main/docs/trade-mod-design.md) から自動で作っています。Wiki で直接編集しても、次に作り直した時に消えます。

## 付録A：26.3 API 確認結果（v0.4〜v0.15）

段階0〜9・11〜13の実装時に、Minecraft 26.3 と Fabric API 0.165.0+26.3 の実物で確認した内容。

| 用途 | 26.3 での書き方 | 備考 |
|---|---|---|
| アイテム登録 | `ResourceKey.create(Registries.ITEM, id)` → `new Item.Properties().setId(key)` → `Registry.register(BuiltInRegistries.ITEM, key, item)` | Properties に ID を先に設定しないと起動時に失敗する |
| ブロック登録 | `BlockBehaviour.Properties.of().setId(blockKey)`、ブロックアイテムは `new Item.Properties().setId(itemKey).useBlockDescriptionPrefix()` | 26.3 では `Block.codec()` の実装は不要 |
| 向き付きブロック | `HorizontalDirectionalBlock` ＋ `EntityBlock`。右クリックは `useWithoutItem(...)`、設置者は `setPlacedBy(...)` | |
| ブロックエンティティ | `FabricBlockEntityTypeBuilder.create(Factory, blocks...).build()`。保存は `loadAdditional(ValueInput)` / `saveAdditional(ValueOutput)` | 破壊時の後処理は `BlockEntity.preRemoveSideEffects(pos, state)` |
| アイテムモデル | `assets/<ns>/items/<id>.json`（`{"model":{"type":"minecraft:model","model":...}}`）＋ `models/item/<id>.json` | |
| クリエイティブタブ | `fabric-creative-tab-api-v1` の `FabricCreativeModeTab.builder()` | 旧 ItemGroup API の後継 |
| ツールチップ | `Item.appendHoverText(...)` は非推奨。v0.14 から Fabric の `ItemTooltipCallback.EVENT`（クライアント側）で行を足す | E-1 参照 |
| コマンド | `CommandRegistrationCallback.EVENT`（`fabric-command-api-v2`）。権限は `Commands.hasPermission(Commands.LEVEL_GAMEMASTERS)` | 権限は数値ではなく定数（G章 `command.permissionLevel`） |
| メニュー | `fabric-menu-api-v1` の `ExtendedMenuType<Menu, Data>(factory, StreamCodec)`、`ExtendedMenuProvider<Data>`（`getScreenOpeningData`） | 旧 ExtendedScreenHandler の後継 |
| 画面の登録 | `MenuScreens.register(menuType, Screen::new)` | 本来 private だが Fabric API のアクセス拡張で呼べる |
| 画面の描画 | `GuiGraphicsExtractor` に描く方式。`extractBackground`（絶対座標）、`extractLabels`（画面左上基準の相対座標）。文字色は ARGB（不透明度を含める） | 旧 `GuiGraphics` / `render*` から改名。マウスクリックは `mouseClicked(MouseButtonEvent, boolean)` |
| 現在の画面 | `Minecraft.getInstance().gui.screen()` | `minecraft.screen` フィールドは無い |
| 通信 | `PayloadTypeRegistry.clientboundPlay()/serverboundPlay().register(type, codec)`、`ServerPlayNetworking` / `ClientPlayNetworking` | 受信処理はメイン（サーバー／描画）スレッドで呼ばれる |
| 保存（SavedData） | `MinecraftServer.getDataStorage().computeIfAbsent(SavedDataType)`、`new SavedDataType<>(Identifier, Supplier, Codec, DataFixTypes)` | DataFixTypes は null 可（Fabric API が対処）。F-1 参照 |
| インベントリ | `Inventory.INVENTORY_SIZE = 36`、`placeItemBackInInventory(stack, Prediction.SERVER_ONLY)`（入らない分は自動でドロップ） | |
| 付加情報なし判定 | `stack.getComponentsPatch().isEmpty()` | D-2 の「通常品のみ一致」に使用 |
| ゲーム時刻 | `level.getGameTime()`（寝ても進まない）、`level.getOverworldClockTime()`（昼夜の時計。`recovery.clock = DAY_TIME` で使用） | v0.11 |
| データパック読み込み | `ResourceLoader.get(PackType.SERVER_DATA).registerReloadListener(id, listener)`（`fabric-resource-loader-v1`）＋ バニラの `SimpleJsonResourceReloadListener(Codec, FileToIdConverter.json(パス))` | 段階7 |
| 構造物の判定 | `level.structureManager().getStructureAt(pos, HolderSet)`。タグは `registryAccess().lookupOrThrow(Registries.STRUCTURE).get(TagKey)` | 段階7 |
| POI（ベッド） | `level.getPoiManager().getInSquare(h -> h.is(PoiTypes.HOME), pos, r, Occupancy.ANY)` | 段階7 |
| 村タイプ | `VillagerType.BY_BIOME`（バイオームの ResourceKey → 村タイプ。無ければ平原） | 段階7 |
| 読み込み条件 | `ResourceConditionType.create(id, MapCodec)` ＋ `ResourceConditions.register`、JSON は `"fabric:load_conditions"` | 段階8 |
| レシピ | `RecipeSerializer(MapCodec, StreamCodec)` を `BuiltInRegistries.RECIPE_SERIALIZER` に登録。石切台は `StonecutterRecipe`（`SingleItemRecipe.simpleMapCodec`）、完成品は `ItemStackTemplate` | 段階8 |
| データコンポーネント | `DataComponentType.<T>builder().persistent(Codec).networkSynchronized(StreamCodec).build()` を `BuiltInRegistries.DATA_COMPONENT_TYPE` に登録 | 段階12 |
| 拾う処理 | `ItemEntity.playerTouch(Player)` に Mixin（`target`・`hasPickUpDelay()` を確認）、演出は `player.take(entity, count)` | 段階12 |
| 権限 | `Commands.hasPermission(PermissionCheck)`。定数は `LEVEL_ALL`〜`LEVEL_OWNERS` | 段階8 |
| Mod Menu・YACL | `ModMenuApi.getModConfigScreenFactory()`、`YetAnotherConfigLib.createBuilder()`（YACL `3.9.7+26.3-fabric`、Mod Menu `21.0.0`）。一覧の編集は `ListOption` を `category.group(...)` に入れる | 段階8 |
| ルートの追加 | `LootTableEvents.MODIFY_DROPS`（テーブルのキー・`LootContext`・結果のリスト）。倒した人は `LootContextParams.LAST_DAMAGE_PLAYER` | 段階11（E-2） |
| 村の建物の追加 | `StructureTemplatePool` の private フィールド `templates`（重みの数だけ並ぶ）・`rawTemplates` を Accessor Mixin で書き換え。要素は `StructurePoolElement.single(id, processors).apply(Projection.RIGID)`（【v0.73】`legacy` から変更。`legacy` は構造物の空気を置かないので、先に生えていた草が床の上に残った）。`ServerLifecycleEvents.SERVER_STARTING` でサーバーの登録情報から取る | 段階9 |
| 構造物NBT | 26.3 のパレットはブロック名を `id` キーで持つ（旧 `Name`）。DataVersion 5023。村の家の入口は `minecraft:building_entrance` のジグソー | 段階9 |
| 破壊の取り消し | `PlayerBlockBreakEvents.BEFORE` で false を返す | 段階9（A-3） |
| 手に持った物での右クリック | `useItemOn(...)`。対象外の時は `InteractionResult.TRY_WITH_EMPTY_HAND` を返すと `useWithoutItem` に進む | v0.15（C-4） |
| 形の回転 | `Shapes.rotateHorizontal(北向きの形)` → 向きごとの `Map<Direction, VoxelShape>` | 段階11 |
| レシピの結果 | `recipe.display().getFirst().result().resolveForFirstStack(SlotDisplayContext.fromLevel(level))`、材料は `placementInfo().ingredients()` | 段階11（audit） |
| シングルの持ち主 | `server.isSingleplayerOwner(player.nameAndId())` | v0.15（C-4） |
| エンティティ登録 | `EntityType.Builder.of(Factory, MobCategory).sized(w, h).build(ResourceKey)`、属性は `FabricDefaultAttributeRegistry.register(type, Mob.createMobAttributes())`、描画は `EntityRendererRegistry.register(type, Renderer::new)`（クライアント） | 段階10 |
| スポーンエッグ | `new SpawnEggItem(new Item.Properties().setId(key).spawnEgg(entityType))` | 段階10 |
| 無敵 | `setPermanentlyInvulnerable(true)`。`/kill` はダメージの種類が無敵を無視するので消せる | 段階10 |
| 村人の見た目 | `MobRenderer<T, VillagerRenderState, VillagerModel>`、`new VillagerModel(ctx.bakeLayer(ModelLayers.WANDERING_TRADER))` | 段階10 |
| 構造物のエンティティ | ジグソーで置かれるピース（`SinglePoolElement`）は `setIgnoreEntities(false)` なので、NBT の `entities` もそのまま置かれる（UUID は新しくなる） | 段階10（A-5 ④） |
| `/setblock` で消したブロック | 26.3 の `/setblock` はブロックエンティティの `preRemoveSideEffects` を呼ばない。壊した時の後始末に頼れないので、商人は自分で交易所の有無を確かめる | 段階10 |

---

← [[付録：用語|設計書-付録-用語]]　｜　[[目次|設計書]]　｜　[[付録A2：26.4 への移行（v1.01）|設計書-付録A2-26-4-への移行]] →

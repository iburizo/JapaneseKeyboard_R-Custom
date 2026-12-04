# 本家 (KazumaProject/JapaneseKeyboard) マージ チェンジログ

このフォークが本家の更新を取り込むたびに、ここへ追記します。

## 2026-12-04: 本家 v1.7.167 (versionCode 894) をマージ (RYO-28)

- 取り込み範囲: 本家 `dev` の 5dbb72784 (v1.7.141) 以降 305 コミット → 本家 `dev` 先頭 5e3f883f4 (PR #1415)
- バージョン: 1.7.141 (834) → 1.7.167 (894)
- 注意: 本家は履歴を書き換えており、通常の `git merge upstream/dev` は 528 ファイルが add/add コンフリクトになる。
  前回マージ時点 `1086be395` を共通祖先に指定して 3-way マージした
  (`git merge-recursive 1086be395 -- HEAD upstream/dev`)。親コミットは HEAD と `upstream/dev`。

### 本家側の主な変更 (PR 要約)

- フリーフリック: レイアウトライブラリ、形状、キーピッカー、ポップアップ位置・テーマ、ガイド表示、編集画面の各種改善 (#1306〜#1372 ほか)
- Mixed flick キー (#1377)、特殊キー長押し (#1376)、カスタム長押しアクション (#1371)
- テンキー above-key プレビュー (#1384)
- 設定画面の刷新 (ホーム再設計、目的別ページ、アコーディオン、検索フォーカス ほか #1334〜#1351)
- QWERTY テンプレート・カスタム QWERTY ポップアップ設定 (#1302, #1303, #1415)
- Zenz モデル切替・フローティング時のライブ変換 (#1328, #1299)
- 辞書更新 v1.7.286 / v1.7.287、英語辞書の起動高速化・事前準備 (#1343, #1396, #1393, #1395)
- 候補順の安定化・再ランク設定 (#1389, #1275)
- 3段フリック(階層フリック)の削除 (#1333)
- F-Droid lite リリース、AAB サイズ削減、64bit 対応調整 (#1330, #1264, #1267 ほか)
- 各種バグ修正 (カスタムキーのハイフン入力、IME 半透明、カーソル、削除リピートなど)

### フォーク独自機能との競合解消

| 領域 | 解消方針 |
| --- | --- |
| 階層フリック (`TfbiHierarchicalFlickController` ほか) | 本家の削除に合わせて削除。関連する設定 (遷移バイブ、角度マージン、2段目しきい値) とエディタ連携も削除 |
| 特殊キー長押し (`resolveSumireSpecialKeyLongPressAction`) | フォーク実装を残し、本家の Mixed flick / `usesDefaultActionAfterLongPress` 対応と統合 |
| カーソルスワイプ・2本指ジェスチャ | フォーク実装を維持。`InkTouchDispatchFrameLayout` は本家の `inputDispatchObserver` と併存 |
| `finishInputEnterKey` | 本家のゼロクエリ/英語補正ロジックを採用し、フォークの再変換記憶 (末尾含む) を追加 |
| `pref_sumire.xml` | 「Circular Flick SLOT4〜6」「特殊キーエディタ」はフォーク方針どおりカスタム機能ページに残し、すみれ設定へは戻さない |
| 文字列・設定キー | 両側の追加分を統合。3段フリック関連の文字列を削除 |

### 追加対応

- 「『う』自動入力 (長音補完)」設定 (`sumire_u_extension_mode_preference`) は階層フリック専用で無効果になったため削除した
  (設定画面項目、文字列・配列、`AppPreference`、`AppModule` のプロバイダ、`KeyboardDefaultLayouts.uExtensionMode` 引数)。
  保存済みの値は SharedPreferences に残るが参照されない。

# カスタム Full 版のリリース設定 (GitHub Releases + Obtainium)

`.github/workflows/custom-release.yml` が Full 版 (Zenz + AI ランタイム) の release APK をビルドし、
固定の署名鍵で署名して GitHub Releases に添付します。Obtainium から更新検知・上書きインストールできます。

## 1. ワークフローの動作

| トリガー | 動作 |
| --- | --- |
| `pull_request` (base: `dev`) | Full 版 release のビルド検証のみ。Secrets 不要。署名なし APK は公開・保存しない |
| `workflow_dispatch` | 署名付き APK をビルドし Artifact に保存。`create_release` が true なら GitHub Release を作成 |

署名用 Secrets は `workflow_dispatch` の署名ステップにだけ渡され、`pull_request` 実行 (同一リポジトリの PR を含む) には一切展開されません。
ワークフロー全体の権限は `contents: read` で、Release を作成する `release` ジョブ (手動実行かつ `create_release` 時のみ) だけが `contents: write` を持ちます。
ビルドジョブは署名済み APK を Artifact として渡し、`release` ジョブはそれを添付するだけです。

`workflow_dispatch` の入力:

- `create_release` (既定 true): GitHub Release を作成して APK を添付
- `prerelease` (既定 false): プレリリースとして公開 (Obtainium は既定でプレリリースを無視)
- `tag` (既定 空): 空なら `custom-v<versionName>-<run番号>` (例: `custom-v1.7.167-12`)

> タグ名は `v` で始めないでください。`v*` タグは本家由来の `android.yml` (リリース公開パイプライン) を起動します。

Secrets が未設定の場合: PR では署名なしでビルド検証のみ行い成功します。
手動実行 (`workflow_dispatch`) は署名必須のため、Secrets が不足していればエラーで止まります。

成果物の APK 名: `sumire-full-<versionName>-custom.apk`。ビルド時間短縮のため `zenz` のネイティブライブラリのみ `arm64-v8a` に限定しています (`ai-runtime` の abiFilters には `x86_64` も残るため、APK 自体は arm64 専用ではありません。Pixel 実機では arm64 が使われます)。
ビルドは `app/build.gradle` の fork 専用 buildType `customRelease` (`:app:assembleFullStandardCustomRelease`) で行い、
出力は `app/build/outputs/apk/fullStandard/customRelease/` です。`release` / `releaseUnsigned` (本家の F-Droid 再現ビルド等) には影響しません。

- パッケージ名: `com.kazumaproject.markdownhelperkeyboard.custom` (versionName に `-custom` が付く)
- アプリ名: 「Sumire (CUSTOM)」/「スミレ (CUSTOM)」 (本家の「スミレ」と区別できる)
- 本家 (`com.kazumaproject.markdownhelperkeyboard`) とは別アプリなので共存できます。

## 2. 必要な Secrets

リポジトリの Settings > Secrets and variables > Actions に登録します。

| 名前 | 必須 | 内容 |
| --- | --- | --- |
| `KEYSTORE_BASE64` | 必須 | keystore (.jks) を Base64 化した文字列 (改行なし) |
| `KEYSTORE_PASSWORD` | 必須 | keystore のパスワード |
| `KEY_ALIAS` | 必須 | 鍵のエイリアス |
| `KEY_PASSWORD` | 必須 | 鍵のパスワード (PKCS12 の場合は `KEYSTORE_PASSWORD` と同じ値) |
| `HF_TOKEN` | 任意 | Hugging Face トークン。Zenz モデル (公開リポジトリ) の匿名ダウンロード制限を避けたい場合のみ |

## 3. keystore の用意

### 3-A. 既存の keystore を使う場合

```bash
# Linux
base64 -w0 my-release-key.jks > keystore.b64
# macOS
base64 -i my-release-key.jks | tr -d '\n' > keystore.b64

gh secret set KEYSTORE_BASE64   -R iburizo/JapaneseKeyboard_R-Custom < keystore.b64
gh secret set KEYSTORE_PASSWORD -R iburizo/JapaneseKeyboard_R-Custom   # 入力を求められる
gh secret set KEY_ALIAS         -R iburizo/JapaneseKeyboard_R-Custom
gh secret set KEY_PASSWORD      -R iburizo/JapaneseKeyboard_R-Custom
rm keystore.b64
```

エイリアスの確認: `keytool -list -keystore my-release-key.jks`

### 3-B. 新規作成する場合

```bash
keytool -genkeypair -v -keystore sumire-custom-release.jks -storetype PKCS12 \
  -alias sumire-custom -keyalg RSA -keysize 4096 -validity 36500
# 以降は 3-A と同じ手順で登録 (KEY_ALIAS は sumire-custom)
# PKCS12 では鍵パスワードを個別に持てないため、KEY_PASSWORD には KEYSTORE_PASSWORD と同じ値を設定すること
```

**keystore はパスワードと一緒に必ずバックアップしてください。** 署名鍵を失うと、
インストール済みアプリを上書き更新できなくなります (アンインストールとデータ消失が必要)。
keystore や Base64 をリポジトリにコミットしないでください。

## 4. リリースの作り方

1. GitHub の Actions > **Custom Full Release** > Run workflow
2. ブランチ (通常 `dev`)、`create_release`、`prerelease` を選んで実行
3. 完了後、Releases に `sumire-full-<version>-custom.apk` が添付されたリリースができる

同じ `versionName` で作り直す場合も、実行番号が付くのでタグは重複しません。
Android 側の更新判定は `versionCode` ( `app/build.gradle` ) です。更新を配るときは `versionCode` を上げてください。

## 5. Obtainium の設定

1. Obtainium で **アプリを追加** し、URL に `https://github.com/iburizo/JapaneseKeyboard_R-Custom` を入力
2. 追加前の設定で、
   - ソース: GitHub
   - **APK ファイルのフィルタ (正規表現)**: `sumire-full-.*-custom\.apk$`
   - プレリリースを配信する場合のみ「プレリリースを含める」をオン
3. 追加してインストール

## 6. 注意点

- **debug ビルド (`….custom`) と同じパッケージ名**です。ローカルで入れた debug 版が端末にある場合は、署名が違うため
  上書きできません。先にアンインストール (データ消失) してください。以後は固定鍵の署名なので上書き更新できます。
- 本家 Play 版・F-Droid 版 (`com.kazumaproject.markdownhelperkeyboard`) とは共存できます (設定・データは別)。
- 以前の `debug-apk.yml` (Lite の debug APK) はこのワークフローに置き換えて削除しました。
- 本家由来の `android.yml` (F-Droid 再現ビルド等) は変更していません。

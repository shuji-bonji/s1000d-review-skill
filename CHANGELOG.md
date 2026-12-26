# Changelog

このファイルは [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) の形式に従います。

## [0.1.9] - 2026-12-27

### 変更

- **仕様書の引き方（`references/spec.md`）を、s1000d-spec-mcp 0.2.0 以降の応答に合わせました。** 0.2.0 以降は、章の最初のページの一覧に無い小見出し（`Chap 3.9.5.1, Para 2.1.1.2` のような番号）も番号で返し、見出しの無い番号には上位の Para を返します。応答の `requestedPara` があるときは、返ったのが頼んだ番号の Para ではないことを報告に書き、`citation` を頼んだ番号に書き換えません。`notInToc`・`tocTitle`・`tocNumber` の意味と、Issue 4.0 と 4.0.1 を別の版として扱うことも書きました。
- s1000d-spec-mcp 0.1.0 で `/para` の not-found が返ったときに、Para の一覧にある上位の Para を読むことを書きました。
- s1000d-spec-mcp は未公開のままで、任意です。最低版（0.1.0）と `dependencies` は変えていません。

## [0.1.8] - 2026-12-26

### 追加

- **指摘の根拠が挙げる仕様書の章・Para を、原文で確かめる手順を足しました**（任意。s1000d-spec-mcp 0.1.0 の `get_section` を使います）。手順は `references/spec.md` です。引くのは、利用者が指摘の理由を尋ねたときと、BREX の nonContextRules の取り決めの文だけでは本文のどこに当たるかを決められないときだけです。`issue` には対象の DM の S1000D の版を渡し、その版の仕様書が無いときは別の版で代えません。報告と comment DM には `citation`（版・章・Para・ページ）だけを書き、仕様書の本文は写しません。原文を読んでも、サーバーの判定は変えません。
- Review Report に「仕様書で確かめた根拠」の欄を足しました。
- s1000d-spec-mcp は未公開（npm に無い）です。接続されていない環境では、この手順を飛ばし、報告に「仕様書の原文は未確認（ツール未接続）」と書いて、レビューを最後まで行います。必須の MCP（reader・verify）と `dependencies` は変えていません。
- 長い Para の読み方を `references/spec.md` に足しました。Para は下位の Para を含めて返るので、数万文字になることがあります（Issue 7 の Chap 3.9.5.1, Para 2.2 は約 48,000 文字）。最初の `get_section` は `limit: 3000` で呼び、`totalChars` が 8,000 を超えるときは、`search_spec` を章に絞って呼び、当たった `para` と `page` で読む範囲を決めます。報告には、`citation`（Para の先頭のページ）に、確かめた箇所のページを添えます。

## [0.1.7] - 2026-12-12

### 変更

- **CSDB・入力の置き場所・レポートの出力先を、起動時の設定として扱うように書き換えました。** s1000d-reader-mcp 0.26.0・s1000d-verify-mcp 0.20.0・s1000d-brex-mcp 0.15.0・s1000d-writer-mcp 0.21.0 で、ツールの引数 `csdbDirs` が廃止されました（渡すと `argument-removed`）。手順と例から `csdbDirs` の引数を取り除き、CSDB は `S1000D_CSDB_DIR`（設定ファイルの `csdbDirs`）、CSDB の外の材料は入力の置き場所 `S1000D_INPUT_DIRS`（設定ファイルの `inputDirs`。読むだけ）で設定し、MCP を起動し直すよう案内します。`path` は絶対パスか、入力の置き場所・CSDB を基準にした相対パスで渡します。設定の外は `outside-locations`、未設定は `locations-not-set` で断られます。設定の外を読ませる別の道は探さず、利用者に設定を頼みます。

## [0.1.6] - 2026-12-03

### 追加

- **報告に「照合した BREX」の欄を足しました**（[shuji-bonji/s1000d-stack#40](https://github.com/shuji-bonji/s1000d-stack/issues/40)）。照合した層ごとに、BREX の DMC と、照合に使った発行番号（`verification.brex.layerIssues[]` の `used`）を、いつも書きます。`newerIssue`（もっと新しい版がある）・`requestedNotFound`（`brexDmRef` が指した版が無く、別の版で照合した）・`inWork`（作業中の版で照合した）は `brex.state` に出ないので、当てはまる層があれば必ず書きます。どの BREX のどの発行番号に従うかはプロジェクトの決定なので、`brexDmRef` の書き換えは提案しません。
- **照合した層のルールを `explain_brex` などで読むときに、`brexIssue` を渡すこと**（s1000d-brex-mcp 0.11.0 以降。[shuji-bonji/s1000d-stack#38](https://github.com/shuji-bonji/s1000d-stack/issues/38)）を書きました。
- **`brexDmRef` の無い文書の `not-run`（`verification.brex.noBrexDmRef`）の扱い**（[shuji-bonji/s1000d-stack#39](https://github.com/shuji-bonji/s1000d-stack/issues/39)）を書きました。`optional`（ICN メタデータファイル）と `not-in-schema`（S1000D Issue 4.0 系の、データモジュール以外の文書）は誤りではないので、不備として挙げません。

## [0.1.5] - 2026-12-01

### 追加

- **既定 BREX に照合していないとき（`verification.brex.missingIssue`・`verification.brex.defaultBrexReached`）の扱い。** s1000d-writer-mcp 0.16.0・s1000d-verify-mcp 0.15.0・s1000d-reader-mcp 0.21.0 以降は、文書と違う S1000D の版の既定 BREX には照合せず、`brex.state` を `incomplete` にして `brex.missingIssue` を返します（[shuji-bonji/s1000d-stack#34](https://github.com/shuji-bonji/s1000d-stack/issues/34)）。連鎖が既定 BREX に届かないときは、`brex.defaultBrexReached` が `false` になります。Skill は、どちらの場合も「BREX は合格」と書かず、利用者に伝えます。`brexDmRef` は書き換えません。
- `brexDmRef` を省いたときに入る既定 BREX が、作る S1000D の版のものになったこと（writer 0.16.0）を書きました。

## [0.1.4] - 2026-12-01

### 追加

- **新しく作る comment DM の S1000D の版（`issue`）の扱い。** s1000d-writer-mcp 0.15.0 以降は、`issue` を省くと、利用者の設定（環境変数 `S1000D_DEFAULT_ISSUE`、設定ファイルの `defaultIssue`）の版で作り、設定が無ければ Issue 7 で作ります（[shuji-bonji/s1000d-stack#35](https://github.com/shuji-bonji/s1000d-stack/issues/35)）。Skill は版を決めません。利用者が指定したときだけ `issue` を渡し、対象の DM の版と違うときは両方の版を利用者に伝え、応答の `_notes` に書かれた版を報告に書きます。設定ファイルや環境変数は書き換えません。
- パッチの版は英字まで書くこと（`"4.1.A"`）を書きました（[shuji-bonji/s1000d-stack#36](https://github.com/shuji-bonji/s1000d-stack/issues/36)）。

## [0.1.3] - 2026-11-30

### 追加

- **文書の版の XSD が無いとき（`verification.schema.missingIssue`）の扱い。** s1000d-writer-mcp 0.14.0・s1000d-verify-mcp 0.13.0・s1000d-reader-mcp 0.19.0 以降は、文書の版と違う版の XSD しか無いときに、別の版の XSD では検証せず、`schema-not-found` と足りない版（例: `{ "needed": "4.0", "found": ["7"] }`）を返します（[shuji-bonji/s1000d-stack#33](https://github.com/shuji-bonji/s1000d-stack/issues/33)）。comment DM も、その版の XSD が無ければ writer は書きません（`schema-issue-mismatch`）。このとき作業を止め、文書の版・見つかった XSD の版・足りない版と、配布物を入手して `S1000D_SPEC_DIR` の下に置くまでの操作を利用者に伝えます。`allowInvalid` や別の版の指定で、通ったことにはしません。
- 報告の XSD の欄に、足りない版を書きます。`schema.issueNotCompared`（版を比べられないまま検証した）があるときも、そう書きます。

## [0.1.2] - 2026-11-24

### 変更

- 報告の「使用ツール」に、MCP ごとに応答の最後の `_server` から `<name> <version>（core <core>）` を書き写すことにしました。MCP の応答に `_server` が付く版（hub の DECISIONS の D-38、Issue [shuji-bonji/s1000d-stack#12](https://github.com/shuji-bonji/s1000d-stack/issues/12)）に合わせた変更です。`_server` の無い応答は「版の項目なし（D-38 より前の版）」と書きます。版の解釈と、npm の公開版との比較はしません。

## [0.1.1] - 2026-10-29

hub の E2E テスト（`e2e/`）で見つかった、MCP 側の修正に合わせた更新です。手順の骨組みは変えていません。

### 修正

- 前提 MCP の最低版を reader 0.7.1・verify 0.6.1 に上げました。Phase 6 に、書いた comment DM を reader・verify で確かめるとき、これらの版以降なら起動した後に書いたファイルも見えること、それより古い版では見えないことがあり、その場合は起動し直すことを書きました。

## [0.1.0] - 未リリース

- 初版（`skills/s1000d-review/SKILL.md` と `references/`、`evals/trigger-eval.json`）。

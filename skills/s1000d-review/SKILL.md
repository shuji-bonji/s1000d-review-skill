---
name: s1000d-review
description: S1000D のデータモジュール（DM）のレビュー。reader で DM を構造として読み、verify の suggest_fixes（XSD・BREX・参照・適用性）と、BREX の nonContextRules（機械で判定できない取り決め）と、文章（用語集・書き方）の 3 つの観点で指摘を集め、観点を書き分けた Review Report を返す。利用者が選んだ指摘は writer の create_comment で comment DM として CSDB に残す。ユーザーが「この DM をレビューして」「CSDB の手順 DM を見直してコメントを残して」「STE に沿っているか見て」「BREX の手動確認の項目を DM と照らして」「用語集どおりに書けているか見て」「レビューの指摘を comment DM にして」などに言及したら、単発のツール呼び出しで済ませず必ずこの Skill を使う。DM の翻訳は s1000d-translate、DM の作成・書き直しは s1000d-publish、体験型マニュアルからの変換は experience-to-s1000d を使う。
---

# s1000d-review — DM のレビューと comment DM

既存の DM を読み、指摘を 3 つの観点に分けて集め、利用者が選んだ指摘を comment DM として CSDB に残す Skill。
CSDB の中でレビューは comment DM で回る。この Skill は DM を書き換えない。

自前の判定ロジックは持たない。機械で判定できることは verify と brex の応答を根拠にし、
文章の所見は利用者が渡した用語集と書き方の決まりだけを根拠にする。

## 原則（4 つの Skill 共通）

1. **XML を書かない。** XML は writer が組み立てる。この Skill の手順に、LLM が XML を書く工程は無い。comment DM も `create_comment` に文を渡して作る。
2. **判定はサーバーが下し、Skill は説明する。** XSD・BREX・参照・適用性の判定と修正の候補は MCP の応答をそのまま根拠にする。応答を読んで利用者に説明し、次の操作を決めるだけで、判定を上書きしない。
3. **候補の外の値を使わない。** 修正の案は `fixes[]` の候補から選ぶ。`confidence: none` のときと、`valueForm` が `range` / `pattern` のときは利用者に聞く。この Skill は修正を適用しないので、案を示すところまでになる。
4. **書き込む前に確かめる。** `write: true` は、利用者が書き込み先と内容を確認してからにする。
5. **検証状態を必ず報告に書く。** `schema-not-found` と `not-run` を「合格」と書かない。S1000D への準拠は判定しない。
6. **前提の MCP が無いときは止まる。** 必須の MCP が接続されていなければ、その旨と接続の方法を伝えて止まる。任意の MCP が無いときは、報告の該当項目に「未実施（ツール未接続）」と書く。

## 前提 MCP

| MCP | 必須/任意 | 役割 | 最低版 |
|---|---|---|---|
| s1000d-reader-mcp | **必須** | `list_data_modules` で対象を一覧にする。`read_data_module` で DM を構造として読む（`section: "outline"`、`size`、`securityClassification`） | 0.7.1 |
| s1000d-verify-mcp | **必須** | `suggest_fixes` で XSD・BREX・参照・適用性の指摘と修正の候補を得る | 0.6.1 |
| s1000d-brex-mcp | 任意 | `check_against_brex` の `manualChecks`（nonContextRules の本文）、`explain_brex` でルールの説明 | 0.4.0 |
| s1000d-writer-mcp | 任意 | `create_comment` で comment DM を作る。無ければ指摘を文章で返すだけ | 0.1.1 |
| s1000d-spec-mcp | 任意（未公開） | `get_section` で、指摘の根拠が挙げる仕様書の章・Para（`Chap 3.9.5.1, Para 2.1.2` の形）を原文で確かめる。無ければ章・Para の番号を写すだけにし、報告に「仕様書の原文は未確認（ツール未接続）」と書く | 0.1.0 |

必須の MCP が無いときは、監査せずに止まり、次を伝える。

- `/plugin install s1000d-reader-mcp@shuji-bonji`
- `/plugin install s1000d-verify-mcp@shuji-bonji`
- 設定ファイル `~/.config/s1000d-stack/config.json` の `specDir`（利用者が入手した S1000D の配布物）と `csdbDirs`（プロジェクトの CSDB）。CSDB の外のファイル（レビューを頼まれた DM の写しなど）を読ませるなら `inputDirs`（入力の置き場所。読むだけ）も書く。環境変数（`S1000D_CSDB_DIR`・`S1000D_INPUT_DIRS`）が MCP に渡らない環境では、こちらに書く。書いたら MCP を起動し直す
- CSDB と入力の置き場所は起動時の設定だけで決まる。ツールの引数で `csdbDirs` は渡せない（reader 0.26.0・verify 0.20.0・brex 0.15.0・writer 0.21.0 以降。渡すと `argument-removed`）。`path` は、絶対パスか、入力の置き場所・CSDB を基準にした相対パス（例 `dm/DMC-….XML`）で渡す。どちらの外も `outside-locations` で断られる。設定の外のファイルを読ませるための別の道は探さず、利用者に設定を頼む

## 手順

### Phase 0 — 対象と材料を確かめる

利用者に次を確かめる。分かっていることは聞き直さない。

- 対象: DM の DMC かファイルのパス、またはフォルダー。複数なら Phase 1 の一覧で範囲を決める
- **CSDB のフォルダー（設定の `csdbDirs` / `S1000D_CSDB_DIR`）**: 参照の解決、BREX の連鎖、comment DM の連番に要る。設定されていないと `suggest_fixes` の参照はすべて `no-csdb` の理由で未解決になる。これは DM の指摘ではないので、指摘に数えない。設定が無ければ利用者に設定と MCP の起動し直しを頼み、できなければ Phase 2 の参照は「未実施」と書く
- 製品（`product`）: 適用性まで見るときだけ。属性の id と値は reader の `describe_applicability` で調べる
- 用語集と書き方の決まりのファイル（`references/style.md` の形式）。無ければ「用語集なし」で進める
- comment DM にするときの決まり（`commentType`、`commentPriorityCode`、発信者、機密区分）。`references/comment.md`

### Phase 1 — 対象を読む前に大きさと機密区分を見る

1. 複数の DM なら `list_data_modules`（`filter` で `infoCode`・`schemaName`・`text` を絞る）で一覧にし、範囲を利用者と決める。件数が多いときは `offset` / `limit` で分ける
2. DM 1 件ごとに `read_data_module` を `section: "outline"` で呼ぶ。見るのは次の 3 つ。
   - `securityClassification`: `dataModule`（識別・状態部の値）と `inContent`（本文の要素に付いた値ごとの数）。応答の先頭にある
   - `content.size`: 節点数・文字数・警告の数。読む量の見当になる
   - `verification`: Phase 6 の報告に使う
3. **機密区分の確認**: `securityClassification` の値の意味はサーバーが解釈しない（プロジェクトが決める）。本文を引用する前に、値を利用者に見せて、報告と comment DM に本文を引用してよいかを確かめる。`inContent` が空でないときは、値の違う要素があることも伝える。利用者が「この値は引用してよい」と答えたら、同じ値の DM はこの会話では聞き直さない。答えが「引用しない」なら、指摘は場所（DMC・手順の番号・節の題名）と観点だけで書き、本文の文は書かない
4. 大きい DM は `outline` で当たりを付け、`section: "content"` で必要な範囲を読む。`maxNodes` の上限で本文が切れたら、切れたことを報告に書く

### Phase 2 — 観点 A: 機械で判定できること

`s1000d-verify-mcp: suggest_fixes` を DM 1 件ごとに呼ぶ（`path` か `xml`。適用性を見るなら `product`）。

応答の読み方:

| 項目 | 意味 |
|---|---|
| `verification` | `schema.state`（valid / invalid / schema-not-found / not-run）、`brex.state`（passed / violations / incomplete / not-run）、`references.state`（resolved / unresolved / not-run） |
| `fixes[]` | 指摘 1 件。`kind`（schema / brex-value / brex-forbidden / brex-missing / brex-notation / reference / applicability）、`location`（XPath と行）、`problem`、`candidates[]`、`confidence`、`source`、`note`、`brSeverityLevel` |
| `byConfidence` / `fixCount` | 件数。`maxFixes` で切れたときは `_notes` に書いてある。切れていたら `maxFixes` を上げて呼び直す |
| `applicability` | `product` を渡したときだけ。`checked: false` は適用性を見ていない |

扱い:

- `fixes[]` の 1 件を指摘 1 件にする。`problem` と `location`、`source` はそのまま写す。判定を言い換えて強めたり弱めたりしない
- `brSeverityLevel`（`brsl01`〜`brsl99`）は解釈せず、値をそのまま添える
- **`schema.state` が `invalid` のとき**は、BREX の指摘が誤って出たり隠れたりする。BREX の指摘に「XSD 違反があるため参考」と添える
- `schema-not-found` は「XSD を見つけられなかった」で、合格ではない。`list_schemas` で原因を調べ、`specDir` の設定を伝える
- **`schema.missingIssue` があるとき**（例: `{ "needed": "4.0", "found": ["7"] }`。verify 0.13.0・reader 0.19.0 以降）は、文書の版（`needed`）の XSD が無く、XSD 検証を行っていない。MCP は別の版の XSD では検証しない（Issue 4.0 の文書が Issue 7 の XSD に通っても、Issue 4.0 に沿っていることは分からない）。**レビューを止め**、文書の版・見つかった XSD の版・足りない版を利用者に伝える。応答の `_notes` の先頭の文に、配布物を置くまでの操作がある。そのまま伝える: [S1000D Downloads](https://users.s1000d.org/) で `needed` の版の配布物を入手する → 「XML Schema Package」の zip を `S1000D_SPEC_DIR` の下に展開する（複数の版を並べて置ける） → verify の `list_schemas` で確かめる。配布物は、この Skill では入手しない（利用条件により再配布できない。入手するのは利用者）。`validate_schema` の `issue` に別の版を渡して通ったことにしない。利用者が置いたら `list_schemas` で確かめ、Phase 2 からやり直す。利用者が「XSD の観点なしで続ける」と言ったときだけ先へ進み、観点 A の XSD は「未検証（Issue <needed> の XSD なし）」と書く
- `schema.issueNotCompared` があるときは、文書の版と XSD の版を比べられないまま検証している。報告の XSD の欄にそう書く
- `references.state` が `unresolved` でも、理由が `no-csdb` なら Phase 0 の CSDB の設定の問題。指摘にしない
- 仕様書そのものへの `dmRef`（モデル識別コード `S1000D`）は、既定で一覧に出ない。エラーではない
- 修正の案は、`confidence: exact` なら候補 1 件を「案」として示す。`several` は候補を並べる。`none` と `valueForm` が `range` / `pattern` の候補は、利用者に値を聞く案内にする。この Skill は修正を適用しない（適用は s1000d-publish の `apply_fixes`）

### Phase 3 — 観点 B: BREX の nonContextRules

機械で判定できない取り決めは、LLM が本文と照らした所見になる。確からしさは機械の判定より低い。

1. brex-mcp があれば `check_against_brex`（`path`）を呼ぶ。`layers[].manualChecks[]`（`ruleId` と `text`）が、人が確認する取り決めの本文になる。ルールの説明が要るときは `explain_brex`（`kind: "nonContext"`、`context` に DM のスキーマ名、例 `proced`）。`layers[]` に `issue`（照合に使った BREX の発行番号。`004-00` の形）があれば、`explain_brex` の `brex` にその層の DMC、`brexIssue` に `issue` を渡す（brex-mcp 0.11.0 以降）。`brexIssue` を省くと、発行番号のいちばん大きい BREX が説明され、照合した BREX と違うことがある
2. `layers[].violations` が空でなければ、観点 A と同じ扱いの機械の指摘として加える（`explain_brex` で説明できる）
3. 各 `manualChecks` の取り決めを、Phase 1 で読んだ本文と照らす。照らした結果は次の 3 つのどれかにする。
   - 抵触の疑い: 本文のどこが、どの取り決めに当たりそうか。「確認してください」と書く
   - 本文からは判断できない: 承認の手続きなど、DM の外にある取り決め。「人が確認する」と書く
   - 該当する本文が無い
4. brex-mcp が無いときは、`suggest_fixes` の `verification.brex.manualChecks`（件数）だけを報告し、「BREX の手動確認 N 件: 未実施（ツール未接続）」と書く。取り決めの本文を推測で書かない

仕様書や BREX の文を、報告にまとめて写さない。必要な取り決めは `ruleId` と、プロジェクトの BREX が返した `text` の該当箇所の引用にとどめる。

### 仕様書の根拠を引く（Phase 2・3 の補助。s1000d-spec-mcp があるとき）

指摘やルールの説明に、仕様書の番地（`Chap 3.9.5.1, Para 2.1.2` の形）が書かれていることがある。s1000d-spec-mcp が接続されていれば、その番地の原文を `get_section` で読める。手順は `references/spec.md`。要点だけ書く。

- 引くのは、利用者が指摘の理由を尋ねたときと、観点 B で取り決めの文だけでは本文のどこに当たるかを決められないときだけ。すべての指摘については引かない
- `issue` には、対象の DM の S1000D の版（`verification.target.issue`）を渡す。その版の仕様書が無いと断られたら、別の版で引き直さず、「未確認（Issue <版> の仕様書なし）」と書く
- 原文を読んでも、サーバーの判定を変えない。指摘を足さない
- 報告と comment DM には、応答の `citation`（版・章・Para・ページ）だけを書く。本文は写さない
- s1000d-spec-mcp は未公開で、無い環境のほうが多い。無ければこの手順を飛ばし、報告に「仕様書の原文は未確認（ツール未接続）」と書いて先へ進む。接続を求めて止まらない

### Phase 4 — 観点 C: 文章（用語・書き方）

根拠は利用者が渡した用語集と書き方の決まりだけ。形式と、ファイルが無いときの扱いは `references/style.md`。

- 用語集がある: 本文の語を用語集と照合する。指摘には用語集の該当行（原語・採用語・禁止語）を引用する。行に無い語を、LLM の好みで指摘しない
- 用語集が無い: 「用語集なし」と報告に書き、一般的な読みやすさ（1 文が長い、主語が無い、指示の対象が曖昧）の所見だけを返す。この所見は「用語集の根拠なし」の印を付ける
- **STE（ASD-STE100）の辞書は同梱しない。** 「STE に沿っているか」と頼まれても、辞書が渡されていなければ STE への適合は判定できない。そう伝え、利用者が辞書のファイルを渡したときだけ照合する

### Phase 5 — 指摘の一覧を見せ、comment DM にするものを選んでもらう

指摘に通し番号（R-1, R-2…）を付け、次の列で一覧にして見せる。

| 番号 | 観点 | 場所 | 指摘 | 根拠 | 確からしさ |
|---|---|---|---|---|---|

- 観点は `機械` / `BREX手動` / `文章` のどれか。必ず書く。観点の混ぜ書きをしない
- 確からしさは `サーバーの判定`（観点 A）、`LLM の所見（確認してください）`（観点 B）、`LLM の所見（用語集の行を引用）` または `LLM の所見（用語集の根拠なし）`（観点 C）
- 機密区分の確認で「引用しない」と決まった DM は、本文の文を一覧に書かない

利用者に、comment DM にする番号を選んでもらう。選ばれなかった指摘は報告に残す。writer が無いときは、ここで一覧を最終の返答にする。

### Phase 6 — comment DM を作る（writer があるとき）

入力の作り方は `references/comment.md`。要点だけ書く。

1. `commentType`・`commentPriorityCode` は、プロジェクトの決まりで選ぶ。決まりが無ければ利用者に聞く。サーバーも Skill も意味を付けない
2. `originator.address` の `city` と `country`、`senderIdent`（5 文字）、`modelIdentCode`、`securityClassification`、`language` は省略できない。分からなければ聞く
3. 対象の DM 1 件につき comment DM 1 件。選ばれた指摘を `paragraphs` に 1 件ずつ入れる
4. comment DM の S1000D の版（`issue`）は、利用者が指定したときだけ渡す。省くと、利用者の設定（`S1000D_DEFAULT_ISSUE`、設定ファイルの `defaultIssue`）の版、設定が無ければ Issue 7 で作られる（writer 0.15.0 以降）。対象の DM の版に合わせて勝手に渡さない。詳しくは `references/comment.md` の「comment DM の S1000D の版」
5. まず `write: false` で呼び、`xml` の要点（`commentCode`、`fileName`、`paragraphs`）と `verification` を利用者に見せる
6. 利用者が確認したら `write: true`。書き込み先は設定の CSDB（`csdbDirs` / `S1000D_CSDB_DIR`）の先頭のフォルダー。`writeSkipped`（`no-csdb-dir`、`write-conflict`、`schema-invalid`、`schema-issue-mismatch`）が返ったら、理由を伝えて止まる。`schema-issue-mismatch` は、comment DM の版の XSD が無く検証できていないときで、`allowInvalid` でも書けない（writer 0.14.0 以降）。足りない版を伝える。`overwrite` と `allowInvalid` は、利用者が明示したときだけ使う
7. 書いた comment DM を reader・verify で確かめるときは、reader 0.7.1・verify 0.6.1 以降なら、起動した後に書いたファイルも次の呼び出しから見える。それより古い版は、書いた直後の comment DM が見つからないことがある。その場合は reader・verify を起動し直す

### Phase 7 — Review Report

`references/report.md` の雛形で返す。必ず入れる項目: 対象、観点ごとの指摘、comment DM にしたもの／しなかったもの、用語集の有無、検証状態、未実施の項目。

## 全体の流れ

```mermaid
flowchart LR
  P0["Phase 0<br/>対象・材料"] --> P1["Phase 1<br/>outline・機密区分"]
  P1 --> P2["Phase 2<br/>観点 A 機械"]
  P1 --> P3["Phase 3<br/>観点 B BREX 手動"]
  P1 --> P4["Phase 4<br/>観点 C 文章"]
  P2 & P3 & P4 --> P5["Phase 5<br/>一覧・選択"]
  P5 --> P6["Phase 6<br/>create_comment"]
  P5 --> P7["Phase 7<br/>Review Report"]
  P6 --> P7
```

## 場面ごとの判断

| 場面 | 判断 |
|---|---|
| `suggest_fixes` の `fixes[]` がすべて `no-csdb`（`No CSDB folders were given to search`）で `confidence: none` | DM の指摘ではない。CSDB が設定されていない。Phase 0 に戻って設定を頼む。聞けなければ参照は「未実施」と書き、指摘の件数に数えない |
| `schema.state` が `schema-not-found` で、`schema.missingIssue` がある | 文書の版の XSD が無い。レビューを止め、足りない版と配布物を置くまでの操作を伝える（Phase 2 の「扱い」） |
| `schema.state` が `valid`、`brex.state` が `passed`、指摘が 0 件 | 「機械で判定できる範囲に指摘なし」と書く。「問題なし」「準拠」とは書かない。観点 B と C は別に行う |
| `brex.manualChecks` の件数が 0 でない | 観点 B を行う。件数だけ書いて終わらない（brex-mcp が無いときを除く） |
| 手動確認の取り決めが、承認の手続きや CSDB 全体の運用についてのもの（本文に現れない） | 「本文からは判断できない（人が確認）」と書く。DM の欠陥として指摘しない |
| 利用者が「STE に沿っているか」と頼み、辞書が無い | 辞書が無いので適合は判定できないと答える。用語集があれば用語の照合に切り替えるかを聞く |
| 利用者が「直して」と頼む | レビューは書き換えない。修正の適用は `s1000d-publish` の手順（`apply_fixes`）になると伝え、候補付きの `fixes[]` を渡す |
| 指摘が多く、comment DM が長くなる | DM 1 件につき comment DM 1 件を保つ。長くなる場合は、利用者に選ぶ番号を絞ってもらう。1 つの指摘を複数の comment DM に分けない |
| `read_data_module` の本文が `maxNodes` で切れた | 切れたことを報告に書く。読めていない範囲の観点 B・C の指摘は出さない |

## 応答の例（読み方の確認用）

CSDB を設定していない状態で、手順 DM を `xml` で `suggest_fixes` に通すと、次のような応答になる（項目を抜粋）。

```json
{
  "verification": {
    "schema": { "state": "valid" },
    "brex": { "state": "passed", "manualChecks": 3 },
    "references": { "state": "unresolved", "checked": 10, "unresolvedCount": 10 }
  },
  "fixCount": 10,
  "byConfidence": { "exact": 0, "several": 0, "none": 10 },
  "fixes": [{ "kind": "reference", "problem": "No CSDB folders were given to search",
              "candidates": [], "confidence": "none", "source": "CsdbIndex" }]
}
```

読み方: XSD は valid、BREX の機械のルールは passed。10 件の参照は、CSDB のフォルダーが無いので確かめられていない。これは DM の欠陥ではない。BREX の手動確認が 3 件ある。次にやることは、`csdbDirs` を聞いて呼び直すことと、`check_against_brex` で 3 件の本文（`layers[].manualChecks[]` の `ruleId` と `text`）を取ること。

## 検証状態の書き方

- `schema: valid` と `brex: passed` は「XSD と、機械で検査できる BREX のルールに誤りが無かった」だけを意味する。S1000D への準拠とは書かない
- `schema-not-found` と `not-run` は「未検証」と書く
- `brex: incomplete` は、BREX の連鎖に未解決のものがあるか、評価できないルールがあるか、版の違う既定 BREX に照合しなかったかのどれか。確認済みと書かない
- **`brex.missingIssue` があるとき**（例: `{ "needed": "4.2", "found": ["7"] }`。verify 0.15.0・reader 0.21.0 以降）は、文書か、連鎖の中の BREX が、文書と違う S1000D の版の既定 BREX（`brex.mismatchedDefaultBrex`）を `brexDmRef` で指している。その既定 BREX には照合されていない。「この文書は Issue <needed> だが、BREX の連鎖は Issue <found> の既定 BREX につながっていて、既定 BREX には照合されていない」と書き、指摘の一覧にも 1 件として入れる。どの BREX に従うかはプロジェクトの決定なので、直し方は決めない
- **`brex.defaultBrexReached` が `false` のとき**は、照合した層の中に S1000D の既定 BREX が無い（連鎖が、自分自身を参照する自作の BREX で終わっている場合など）。`brex: passed` でも、「連鎖の層に照合した。既定 BREX の決まりには照合していない」と書く
- **照合した BREX の発行番号（`brex.layerIssues[]`。verify 0.16.0・reader 0.22.0 以降）を、報告の「照合した BREX」の欄にいつも書く。** 層ごとに、BREX の DMC（`brex`）と照合に使った発行番号（`used`。`004-00` の形）を書く。発行番号は BREX のデータモジュール自身の版で、S1000D の Issue とは別のものである。次の 3 つは `brex.state` に出ない（`passed` のままのことがある）ので、当てはまる層があれば必ず書く
  - `newerIssue` がある: 「発行番号 <used> の BREX に照合した。CSDB には、もっと新しい <newerIssue> がある。新しい版の決まりに沿っているかは確かめていない」
  - `requestedNotFound` が `true`: 「`brexDmRef` は発行番号 <requested> を指しているが、その BREX は見つからず、<used> で照合した」
  - `inWork` が `true`: 「作業中の版（<used>）の BREX に照合した。決まりは発行されておらず、変わり得る」
- どの BREX のどの発行番号に従うかはプロジェクトの決定なので、`brexDmRef` の書き換えを指摘として挙げない。事実を伝えるだけにする
- **`brex.state` が `not-run` で、`brex.noBrexDmRef` があるとき**（verify 0.17.0・reader 0.23.0 以降）は、文書に `brexDmRef` が無く、BREX に照合していない。`optional`（ICN メタデータファイル。XSD が `brexDmRef` の省略を認めている）と `not-in-schema`（S1000D Issue 4.0 系の、データモジュール以外の文書。XSD に `brexDmRef` を置く場所が無い）は、誤りではない。「未検証（`brexDmRef` の無い文書）」と書き、指摘として挙げない。`missing` は、XSD が `brexDmRef` を求めている文書である

## やらないこと

- DM の書き換え、修正の適用
- S1000D への準拠の判定、BREX の重大度の解釈
- STE への適合の判定（辞書が渡されたときの語の照合を除く）
- 図の中身の読み取り（図は ICN の参照と題だけを読む）
- 仕様書・STE の辞書の文を、報告や comment DM に写すこと（s1000d-spec-mcp で確かめた箇所は、`citation` だけを書く）
- 仕様書の原文を読んで、サーバーの判定を変えること
- 機密区分の確認前の本文の引用

# GitHub Actions の依存更新・セキュリティ点検（2026-12）

2026-12-19 に、公開リポジトリ19件で同じ内容の Issue を立て、GitHub Actions の依存バージョン更新とセキュリティ点検を行った記録です。**予防保守が目的で、脆弱性や侵害が確定したわけではありません。**

- 対象は、2026-12-19 時点で認証なしに読めることを確認した公開リポジトリだけです。非公開リポジトリは集計にも記述にも含めません。
- 根拠は、各リポジトリの公開 Issue・PR の本文とコメント、公開リポジトリの `.github/workflows` の現行内容、devlog の Actions 実行履歴です。
- 各 PR の本文にある検証結果は、実装担当の報告として扱い、私が再実行したものではありません。

## 実施背景と期間

- devlog の Issue [#43](https://github.com/YanTKYS/devlog/issues/43) が起点です。公式 Action のメジャー版（checkout v7、setup-python・setup-node v7、setup-dotnet v6、cache v6、upload-artifact v7、download-artifact v8）への更新と、権限・認証情報・入力の扱いの点検を求めました。
- 同じ依頼を各リポジトリへ展開し、Issue のクローズと PR のマージはいずれも 2026-12-19 に確認できました。
- Actions は GitHub 側の実行環境の世代交代（Node.js 20 から 24、`ubuntu-latest` の新世代）の影響を受けるため、動いている間に更新しておく方針です。

## 対象・対象外の判断

| 区分 | リポジトリ | 判断 |
| --- | --- | --- |
| Workflow を更新（18件） | devlog、clock、design-lab、drawio-poc、fusen、idontlovepdf、idontlovepdf-engine、kanban、lgpwmng、nestsuite、news-watch、nonpaper、okinawa-watch、proxypac、sheltermatch、signage、since、slide | Issue と PR が対になっている |
| ガイド文書のみ更新（1件） | lg-toolkit-guide | Workflow を持たないため、推奨バージョンとセキュリティ記述をガイドへ反映 |
| 対象 Workflow なし（8件） | chouseisan、desknets-noticer、mailexporter、markdown-library、markdownutil、pdfengine、whiteboard、winevtview | 公開リポジトリの既定ブランチに `.github/workflows` がないことを確認した（点検の Issue は確認できず） |
| 今回の掃引では確認できず | ai-watch | 現行の Workflow はすべて v7。2026-10-18 の更新（v0.1.1）で Node.js 24 対応版にしたと、コミットメッセージにある |

- 休止・機能凍結中のリポジトリも対象に含めました。nestsuite の Issue [#613](https://github.com/YanTKYS/nestsuite/issues/613) は、機能追加停止の方針を理由にいったん「実施しない」で閉じられ、同日、セキュリティ保守の対象として再開され、PR [#614](https://github.com/YanTKYS/nestsuite/pull/614) で完了しています（Issue のコメントによる）。
- 一覧は各リポジトリの Issue 一覧の1ページ目で確認したため、古い Issue が12-18以降に更新されていた場合は漏れている可能性があります。

## 実際の対応結果

### 件数（公開確認済みの範囲）

| 項目 | 件数 |
| --- | --- |
| Issue・PR が対で完了したリポジトリ | 19（うち Workflow 更新18、ガイド更新1） |
| 「点検のみで変更不要」と全体で結論した Issue | 確認できず |

関連 Issue・PR は次のとおりです。

| リポジトリ | Issue | PR |
| --- | --- | --- |
| devlog | [#43](https://github.com/YanTKYS/devlog/issues/43) | [#44](https://github.com/YanTKYS/devlog/pull/44) |
| clock | [#46](https://github.com/YanTKYS/clock/issues/46) | [#47](https://github.com/YanTKYS/clock/pull/47) |
| design-lab | [#108](https://github.com/YanTKYS/design-lab/issues/108) | [#109](https://github.com/YanTKYS/design-lab/pull/109) |
| drawio-poc | [#1](https://github.com/YanTKYS/drawio-poc/issues/1) | [#2](https://github.com/YanTKYS/drawio-poc/pull/2) |
| fusen | [#20](https://github.com/YanTKYS/fusen/issues/20) | [#21](https://github.com/YanTKYS/fusen/pull/21) |
| idontlovepdf | [#14](https://github.com/YanTKYS/idontlovepdf/issues/14) | [#15](https://github.com/YanTKYS/idontlovepdf/pull/15) |
| idontlovepdf-engine | [#33](https://github.com/YanTKYS/idontlovepdf-engine/issues/33) | [#34](https://github.com/YanTKYS/idontlovepdf-engine/pull/34) |
| kanban | [#27](https://github.com/YanTKYS/kanban/issues/27) | [#28](https://github.com/YanTKYS/kanban/pull/28) |
| lg-toolkit-guide | [#82](https://github.com/YanTKYS/lg-toolkit-guide/issues/82) | [#83](https://github.com/YanTKYS/lg-toolkit-guide/pull/83) |
| lgpwmng | [#35](https://github.com/YanTKYS/lgpwmng/issues/35) | [#36](https://github.com/YanTKYS/lgpwmng/pull/36) |
| nestsuite | [#613](https://github.com/YanTKYS/nestsuite/issues/613) | [#614](https://github.com/YanTKYS/nestsuite/pull/614) |
| news-watch | [#47](https://github.com/YanTKYS/news-watch/issues/47) | [#48](https://github.com/YanTKYS/news-watch/pull/48) |
| nonpaper | [#25](https://github.com/YanTKYS/nonpaper/issues/25) | [#26](https://github.com/YanTKYS/nonpaper/pull/26) |
| okinawa-watch | [#19](https://github.com/YanTKYS/okinawa-watch/issues/19) | [#20](https://github.com/YanTKYS/okinawa-watch/pull/20) |
| proxypac | [#12](https://github.com/YanTKYS/proxypac/issues/12) | [#13](https://github.com/YanTKYS/proxypac/pull/13) |
| sheltermatch | [#63](https://github.com/YanTKYS/sheltermatch/issues/63) | [#64](https://github.com/YanTKYS/sheltermatch/pull/64) |
| signage | [#48](https://github.com/YanTKYS/signage/issues/48) | [#49](https://github.com/YanTKYS/signage/pull/49) |
| since | [#18](https://github.com/YanTKYS/since/issues/18) | [#19](https://github.com/YanTKYS/since/pull/19) |
| slide | [#15](https://github.com/YanTKYS/slide/issues/15) | [#16](https://github.com/YanTKYS/slide/pull/16) |

### 依存 Action の更新

更新後の現行 Workflow で確認できたバージョンは、次のとおりです。

| Action | 更新後 | 備考 |
| --- | --- | --- |
| actions/checkout | v7 | 18リポジトリすべて |
| actions/setup-python | v7 | devlog、news-watch、okinawa-watch、sheltermatch |
| actions/setup-node | v7 | design-lab、drawio-poc、idontlovepdf、idontlovepdf-engine、lgpwmng、slide |
| actions/setup-dotnet | v6 | nestsuite、nonpaper |
| actions/upload-artifact | v7 | |
| actions/download-artifact | v8 | lgpwmng、slide |
| actions/upload-pages-artifact | v5 | Pages を使うリポジトリ |
| actions/deploy-pages | v5 | 同上 |
| actions/configure-pages | v6 | devlog は v5 から更新。ほかは更新前から v6 |

- PR 本文には、更新した Action の `action.yml` が Node.js 24 ランタイム（`using: node24`）であること、必要な Runner が v2.327.1 以上であることを確認したとの記載があります。公式のリリースノートのページは参照できず、タグ・ソース・CHANGELOG・README で代替したと書かれた PR が複数あります。
- 更新前の Workflow に SHA 固定はなく、メジャータグ指定を維持した PR が複数ありました（devlog、news-watch、slide など）。
- `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24` は、無害なため残した PR があります（nestsuite、nonpaper、idontlovepdf-engine）。
- 既存の Dependabot 設定は、PR に記載があった devlog・proxypac・sheltermatch では存在せず、slide は npm のみで `github-actions` は未設定でした。いずれも追加していません。

### 権限・認証情報・入力の点検（実際に変えたもの）

| 変更 | リポジトリ |
| --- | --- |
| checkout に `persist-credentials: false` を追加（push しないジョブ） | devlog（Pages の build）、slide（verify-bundle）、nestsuite、idontlovepdf、idontlovepdf-engine、news-watch（test.yml） |
| `permissions: contents: read` を追加（従来は未指定） | nestsuite（ci.yml・ui-smoke.yml）、idontlovepdf、idontlovepdf-engine（ci.yml） |
| 手動実行の入力（`inputs.*`）を `env:` 経由に変更 | nestsuite（release.yml） |
| ガイドの記述を更新（`env:` 経由、`contents: read`、`persist-credentials: false`） | lg-toolkit-guide |

- **維持したもの**: 収集ログの `git push`、タグの push、Release 作成に必要な `contents: write` と認証情報の保持は、変えていません（devlog の収集、news-watch、okinawa-watch、lgpwmng、nonpaper、idontlovepdf-engine、slide の該当ジョブ）。
- **点検のみ（修正なし）**: 未信頼の Issue・PR の入力を `run:` へ直接展開している箇所は、多くのリポジトリで見つかりませんでした。`inputs.*` を `env:` 経由で渡している箇所は、既存のまま維持しています。

### Ubuntu 24.04 固定と Playwright

- drawio-poc の PR [#2](https://github.com/YanTKYS/drawio-poc/pull/2) と idontlovepdf-engine の PR [#34](https://github.com/YanTKYS/idontlovepdf-engine/pull/34) では、最初の CI が `playwright install` で失敗しました。`ubuntu-latest` が Ubuntu 26.04 になり、固定していた Playwright（1.56 系）が Chromium の導入に対応していなかったためと、PR に記載されています。
- 対応は、`runs-on` を `ubuntu-24.04` に固定することでした。Playwright のバージョンとロックファイルは変えていません。drawio-poc は build・deploy・verify-pages、idontlovepdf-engine は ci.yml に続いて release.yml と diagnose-real-pdf.yml も固定しています。現行の Workflow で固定を確認しました。
- 24.04 の提供が終わったときは、再対応が必要だと drawio-poc の PR に書かれています。
- 他の Playwright 利用リポジトリで同じ失敗は報告されていません（確認できた範囲）。

### 休止・凍結中の扱い

- 方針は「休止・凍結中でもセキュリティ保守は行う」へ変わりました。nestsuite の再開が具体例です。
- 休止中の Workflow の無効化や Secrets の整理は、idontlovepdf の PR で「未実施」と明記されています。

## 主要な成果

- 公開19リポジトリで、同日に依存 Action を現行のメジャー版へそろえました。
- 権限と認証情報の保持を、必要なジョブだけに絞る修正を6リポジトリで入れました。
- 実行環境の世代交代による CI の失敗を、2リポジトリで見つけて直しました。
- 再利用できる知見を、lg-toolkit-guide のガイドへ反映しました。

## 教訓・今後の方針

- 同じ依頼を横展開するときは、Issue ごとに「変更前後のバージョン」「未実施」を書かせると、あとから集計できます。
- `ubuntu-latest` は世代が変わると、固定した依存（Playwright など）が動かなくなることがあります。ブラウザ導入を伴う CI では、OS を固定してから更新する価値があります。
- 点検で「余地はあるが実機で検証できない」と判断して見送った項目は、次の保守の候補です。実機で確認できる状態になってから進めます。

## 未確認事項

- **Actions の実行結果**: ほとんどの PR で、Pages のデプロイ、定期収集、リリース系の Workflow は検証目的で起動していません。マージ後の初回実行で確認する、と書かれています。devlog は、マージ後の Deploy Pages（push 起動）が成功したことを実行履歴で確認しました。Collect devlog は、更新後の実行を確認していません。
- **未実行の Workflow**: リリースや署名、外部取得を伴うもの（lgpwmng の internal-crx、nestsuite と nonpaper と idontlovepdf-engine の release 系、slide の update-bundle など）は、実行していません。
- **完了していない範囲**: 全 Workflow の実行、実リリース、Secrets の棚卸しは、完了したとは言えません。
- **残課題（提案のみ・未実施）**
  - Pages 系の build ジョブから `pages: write`・`id-token: write` を外す権限分離（clock、fusen、signage、since、design-lab で見送り）
  - nonpaper の release.yml が `inputs.tag` を `run:` へ直接展開している点（書き込み権限者のみ実行できるため、今回は対象外とし、必要なら別 Issue で扱うと PR に記載）
  - Actions の SHA 固定と、`github-actions` の Dependabot
- **見落としの可能性**: 一覧の1ページ目だけを確認したため、古い Issue・PR の更新分や、点検のみで終わった個別の Issue が漏れている可能性があります。

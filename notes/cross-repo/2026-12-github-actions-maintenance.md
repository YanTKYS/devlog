# GitHub Actions の依存更新・セキュリティ点検（2026-12）

2026-12-19 に、公開リポジトリ33件で同じ趣旨の Issue を立て、GitHub Actions の依存バージョン更新とセキュリティ点検を行った記録です。**予防保守が目的で、脆弱性や侵害が確定したわけではありません。**

## 確認範囲と母数

- **母数**: 2026-12-19 にマージされた Actions 関連の公開 PR 33件です。1リポジトリにつき1件で、33リポジトリになります。公開リポジトリ全体の網羅ではありません。
- **確認方法**: PR と対応する Issue の本文・コメントを読み、公開リポジトリの現行の Workflow と照合しました。33件の公開状態は、認証なしで読めることで確認しました。非公開リポジトリは、集計にも記述にも含めません。
- **範囲の経緯**: 当初は devlog の収集対象などの19件を確認し、その後、検索で見つかる公開 PR 33件へ広げて個別に確認しました。33件が全体かどうかは、検索漏れがありうるため断定できません。
- 各 PR の検証結果は、実装担当の報告として扱い、私が再実行したものではありません。

## 実施背景と期間

- devlog の Issue [#43](https://github.com/YanTKYS/devlog/issues/43) が起点です。公式 Action のメジャー版（checkout v7、setup-python・setup-node v7、setup-dotnet v6、cache v6、upload-artifact v7、download-artifact v8）への更新と、権限・認証情報・入力の点検を求めました。
- 同じ趣旨の Issue を各リポジトリに立て、33件がいずれも 2026-12-19 に完了しています。
- Actions は GitHub 側の実行環境の世代交代（Node.js 20 から 24、`ubuntu-latest` の新世代）の影響を受けるため、動いている間に更新しておく方針です。

## 実際の対応結果

### 区分ごとの集計（33件）

| 区分 | 件数 | 内容 |
| --- | --- | --- |
| Workflow を更新 | 31 | 依存 Action の更新。多くは権限・認証情報・入力の修正を含む |
| ガイド・文書のみ更新 | 1 | lg-toolkit-guide。Workflow を持たないため、推奨バージョンとセキュリティ記述をガイドへ反映 |
| 点検のみ・変更不要 | 1 | itoman-reiki。Workflow は変更せず、点検結果を README に記録 |
| 未完了・見送り | 0 | 確認できた範囲では、すべて完了 |

- 依存 Action を更新したのは31件です。ガイドの更新（1件）と点検のみ（1件）は、これに含めません。
- Issue の状態は、33件すべて 2026-12-19 にクローズされています。ただし、次の3件は経緯が異なります。
  - nestsuite [#613](https://github.com/YanTKYS/nestsuite/issues/613): 機能追加停止の方針を理由に、いったん「実施しない」で閉じられ、同日、セキュリティ保守の対象として再開し、完了しました。
  - md2doc [#65](https://github.com/YanTKYS/md2doc/issues/65): 開発停止を理由にいったん「実施しない」で閉じられ、「方針変更」で再開し、完了しました。
  - itoman-reiki [#5](https://github.com/YanTKYS/itoman-reiki/issues/5): PR は `Closes` ではなく `Refs` で、Issue のクローズは判断に委ねると書かれています。クローズの理由は、ページ上で確認できませんでした。

### 関連 Issue・PR 一覧

| リポジトリ | Issue | PR | 区分 |
| --- | --- | --- | --- |
| devlog | [#43](https://github.com/YanTKYS/devlog/issues/43) | [#44](https://github.com/YanTKYS/devlog/pull/44) | 更新 |
| clock | [#46](https://github.com/YanTKYS/clock/issues/46) | [#47](https://github.com/YanTKYS/clock/pull/47) | 更新 |
| design-lab | [#108](https://github.com/YanTKYS/design-lab/issues/108) | [#109](https://github.com/YanTKYS/design-lab/pull/109) | 更新 |
| design-skills | [#43](https://github.com/YanTKYS/design-skills/issues/43) | [#44](https://github.com/YanTKYS/design-skills/pull/44) | 更新 |
| drawio-poc | [#1](https://github.com/YanTKYS/drawio-poc/issues/1) | [#2](https://github.com/YanTKYS/drawio-poc/pull/2) | 更新 |
| editor | [#48](https://github.com/YanTKYS/editor/issues/48) | [#49](https://github.com/YanTKYS/editor/pull/49) | 更新 |
| fusen | [#20](https://github.com/YanTKYS/fusen/issues/20) | [#21](https://github.com/YanTKYS/fusen/pull/21) | 更新 |
| idontlovepdf | [#14](https://github.com/YanTKYS/idontlovepdf/issues/14) | [#15](https://github.com/YanTKYS/idontlovepdf/pull/15) | 更新 |
| idontlovepdf-engine | [#33](https://github.com/YanTKYS/idontlovepdf-engine/issues/33) | [#34](https://github.com/YanTKYS/idontlovepdf-engine/pull/34) | 更新 |
| ideanest | [#99](https://github.com/YanTKYS/ideanest/issues/99) | [#100](https://github.com/YanTKYS/ideanest/pull/100) | 更新 |
| itoman-design | [#95](https://github.com/YanTKYS/itoman-design/issues/95) | [#96](https://github.com/YanTKYS/itoman-design/pull/96) | 更新 |
| itoman-reiki | [#5](https://github.com/YanTKYS/itoman-reiki/issues/5) | [#6](https://github.com/YanTKYS/itoman-reiki/pull/6) | 点検のみ |
| kanban | [#27](https://github.com/YanTKYS/kanban/issues/27) | [#28](https://github.com/YanTKYS/kanban/pull/28) | 更新 |
| lg-toolkit-guide | [#82](https://github.com/YanTKYS/lg-toolkit-guide/issues/82) | [#83](https://github.com/YanTKYS/lg-toolkit-guide/pull/83) | ガイド更新 |
| lgpwmng | [#35](https://github.com/YanTKYS/lgpwmng/issues/35) | [#36](https://github.com/YanTKYS/lgpwmng/pull/36) | 更新 |
| managead | [#93](https://github.com/YanTKYS/managead/issues/93) | [#94](https://github.com/YanTKYS/managead/pull/94) | 更新 |
| md2doc | [#65](https://github.com/YanTKYS/md2doc/issues/65) | [#66](https://github.com/YanTKYS/md2doc/pull/66) | 更新 |
| memoez | [#85](https://github.com/YanTKYS/memoez/issues/85) | [#86](https://github.com/YanTKYS/memoez/pull/86) | 更新 |
| memonow | [#37](https://github.com/YanTKYS/memonow/issues/37) | [#38](https://github.com/YanTKYS/memonow/pull/38) | 更新 |
| moviecvt | [#54](https://github.com/YanTKYS/moviecvt/issues/54) | [#55](https://github.com/YanTKYS/moviecvt/pull/55) | 更新 |
| nestsuite | [#613](https://github.com/YanTKYS/nestsuite/issues/613) | [#614](https://github.com/YanTKYS/nestsuite/pull/614) | 更新 |
| news-watch | [#47](https://github.com/YanTKYS/news-watch/issues/47) | [#48](https://github.com/YanTKYS/news-watch/pull/48) | 更新 |
| nonpaper | [#25](https://github.com/YanTKYS/nonpaper/issues/25) | [#26](https://github.com/YanTKYS/nonpaper/pull/26) | 更新 |
| okinawa-watch | [#19](https://github.com/YanTKYS/okinawa-watch/issues/19) | [#20](https://github.com/YanTKYS/okinawa-watch/pull/20) | 更新 |
| chatnest | [#24](https://github.com/YanTKYS/chatnest/issues/24) | [#25](https://github.com/YanTKYS/chatnest/pull/25) | 更新 |
| poc-lab | [#50](https://github.com/YanTKYS/poc-lab/issues/50) | [#51](https://github.com/YanTKYS/poc-lab/pull/51) | 更新 |
| proxypac | [#12](https://github.com/YanTKYS/proxypac/issues/12) | [#13](https://github.com/YanTKYS/proxypac/pull/13) | 更新 |
| sheltermatch | [#63](https://github.com/YanTKYS/sheltermatch/issues/63) | [#64](https://github.com/YanTKYS/sheltermatch/pull/64) | 更新 |
| signage | [#48](https://github.com/YanTKYS/signage/issues/48) | [#49](https://github.com/YanTKYS/signage/pull/49) | 更新 |
| since | [#18](https://github.com/YanTKYS/since/issues/18) | [#19](https://github.com/YanTKYS/since/pull/19) | 更新 |
| slide | [#15](https://github.com/YanTKYS/slide/issues/15) | [#16](https://github.com/YanTKYS/slide/pull/16) | 更新 |
| txt2voice | [#10](https://github.com/YanTKYS/txt2voice/issues/10) | [#11](https://github.com/YanTKYS/txt2voice/pull/11) | 更新 |
| yantkys.github.io | [#23](https://github.com/YanTKYS/yantkys.github.io/issues/23) | [#24](https://github.com/YanTKYS/yantkys.github.io/pull/24) | 更新 |

### 対象 Workflow がなかったリポジトリ

次の8リポジトリは、公開リポジトリの既定ブランチに `.github/workflows` がないことを確認しました。点検の Issue・PR は確認できていません。chouseisan、desknets-noticer、mailexporter、markdown-library、markdownutil、pdfengine、whiteboard、winevtview。ai-watch は、この掃引の Issue・PR を確認できませんでした。現行の Workflow はすべて v7 で、2026-10-18 の更新（v0.1.1）で Node.js 24 対応版にしたと、コミットメッセージにあります。

### 依存 Action の更新

更新後の現行 Workflow（またはPR本文）で確認できた主なバージョンは、次のとおりです。

| Action | 更新後 | 備考 |
| --- | --- | --- |
| actions/checkout | v7 | Workflow を更新した31件すべて |
| actions/setup-python | v7 | devlog、news-watch、okinawa-watch、sheltermatch、itoman-design、design-skills |
| actions/setup-node | v7 | design-lab、drawio-poc、idontlovepdf、idontlovepdf-engine、lgpwmng、slide、editor、poc-lab、yantkys.github.io、memoez |
| actions/setup-dotnet | v6 | nestsuite、nonpaper、moviecvt、ideanest、txt2voice、md2doc、managead、chatnest |
| actions/setup-java | v6 | memonow、memoez（Issue の目安にない更新） |
| actions/upload-artifact | v7 | |
| actions/download-artifact | v8 | lgpwmng、slide、editor、memonow、memoez |
| actions/cache | v6 | txt2voice、memoez |
| actions/upload-pages-artifact | v5 | Pages を使うリポジトリ |
| actions/deploy-pages | v5 | 同上 |
| actions/configure-pages | v6 | devlog は v5 から更新。ほかは更新前から v6 |

- PR 本文には、更新した Action が Node.js 24 ランタイム（`using: node24`）であること、必要な Runner が v2.327.1 以上であることを確認したとの記載があります。公式のリリースノートのページは参照できず、タグ・ソース・CHANGELOG・README で代替した PR が複数あります。
- SHA 固定は、リポジトリによって異なります。memonow・itoman-design・memoez は既存の SHA 固定を維持して実在するリリースの SHA に更新し、devlog・news-watch・slide などはもともと固定がなく、メジャータグ指定を維持しました。
- `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24` は、無害なため残した PR があります（nestsuite、nonpaper、idontlovepdf-engine、chatnest）。
- 既存の Dependabot 設定は、PR に記載があった範囲ではどのリポジトリにもなく（slide は npm のみ）、追加していません。

### 権限・認証情報・入力の点検（実際に変えたもの）

| 変更 | リポジトリ |
| --- | --- |
| checkout に `persist-credentials: false` を追加（push しないジョブ） | devlog、slide、nestsuite、idontlovepdf、idontlovepdf-engine、news-watch、yantkys.github.io、moviecvt、editor、design-skills、ideanest、md2doc、managead、chatnest、poc-lab |
| `permissions: contents: read` を追加（従来は未指定、または書き込みを限定） | nestsuite、idontlovepdf、idontlovepdf-engine、moviecvt、ideanest、txt2voice、md2doc、managead、chatnest |
| 手動実行の入力などを `env:` 経由に変更（`run:` への直接展開をやめた） | nestsuite、moviecvt、ideanest、txt2voice（入力の検証も追加）、md2doc、chatnest |
| ガイドの記述を更新 | lg-toolkit-guide（`env:` 経由、`contents: read`、`persist-credentials: false`） |

- **維持したもの**: 収集ログの `git push`、タグの push、Release 作成、署名に必要な `contents: write` と認証情報の保持は、変えていません（devlog の収集、news-watch、okinawa-watch、lgpwmng、nonpaper、idontlovepdf-engine、slide、memoez、各 release 系ジョブ）。
- **点検のみ（修正なし）**: 未信頼の Issue・PR の入力を `run:` へ直接展開している箇所は、多くのリポジトリで見つかりませんでした。managead は、手動入力が書き込み権限者に限られるため、変更していません。

### 点検のみで変更不要と結論した事例（itoman-reiki）

PR [#6](https://github.com/YanTKYS/itoman-reiki/pull/6) は、Workflow を変更せず、点検結果を README に追記した唯一の事例です（変更は README のみ、7行追加）。

- 対象は `connectivity-check.yml` 1本です。依存 Action は使わず（`uses:` なし）、`workflow_dispatch` のみで起動し、権限は `contents: read` だけです。checkout を使わず、Secrets も参照しません。式の展開は `${{ github.repository }}` のみで、Issue・PR のタイトルなどは使っていません。
- 点検の結論は「変更不要」です。実行すると外部へ実アクセスが起きるため、検証のための Workflow 実行はしていません。
- 当面再実行が不要なら Actions タブで無効化する案は、提案にとどめ、実施していません。

### Ubuntu 24.04 固定と Playwright

- drawio-poc の PR [#2](https://github.com/YanTKYS/drawio-poc/pull/2) と idontlovepdf-engine の PR [#34](https://github.com/YanTKYS/idontlovepdf-engine/pull/34) では、最初の CI が `playwright install` で失敗しました。`ubuntu-latest` が Ubuntu 26.04 になり、固定していた Playwright（1.56 系）が Chromium の導入に対応していなかったためと、PR に記載されています。
- 対応は、`runs-on` を `ubuntu-24.04` に固定することでした。Playwright のバージョンとロックファイルは変えていません。drawio-poc は build・deploy・verify-pages、idontlovepdf-engine は ci.yml に続いて release.yml と diagnose-real-pdf.yml も固定しています。現行の Workflow で固定を確認しました。
- 24.04 の提供が終わったときは、再対応が必要だと drawio-poc の PR に書かれています。
- 他の33件では、同じ失敗の報告は確認できませんでした。memonow、itoman-design、design-skills、poc-lab、editor、memoez は現行で `ubuntu-24.04` を使っていますが、今回の固定かどうかは確認していません。

### 休止・凍結中の扱い

- 方針は「休止・凍結中でもセキュリティ保守は行う」へ変わりました。具体例は、nestsuite と md2doc の「実施しない」からの再開、ideanest（Issue に「休止・凍結中および非公開リポジトリにも拡大する」とある）、chatnest（休止・凍結中の予防保守）です。
- いずれも、機能凍結や休止の状態は変えず、停止中の Workflow を再稼働させていません。
- 不要な Workflow の無効化や Secrets の棚卸しは、ideanest・itoman-reiki で提案にとどまり、chatnest・idontlovepdf では未実施・未判断と書かれています。いずれも実施していません。

## 主要な成果

- 公開33リポジトリのうち31件で、同日に依存 Action を現行のメジャー版へそろえました。残りの2件は、ガイドの更新と、点検のみの結論です。
- 権限と認証情報の保持を、必要なジョブだけに絞る修正を、15リポジトリで入れました。
- 実行環境の世代交代による CI の失敗を、2リポジトリで見つけて直しました。
- 再利用できる知見を、lg-toolkit-guide のガイドへ反映しました。

## 教訓・今後の方針

- 同じ依頼を横展開するときは、Issue ごとに「変更前後のバージョン」「未実施」を書かせると、あとから集計できます。集計は、Workflow 更新・ガイド更新・点検のみ・未完了を分けて数えます。
- 集計の母数は、調べた範囲を決めてから数えます。初版は範囲を狭く取り、検索で挙がる PR の14件を見落としました。
- `ubuntu-latest` は世代が変わると、固定した依存（Playwright など）が動かなくなることがあります。ブラウザ導入を伴う CI では、OS を固定してから更新する価値があります。
- 点検で「余地はあるが実機で検証できない」と判断して見送った項目は、次の保守の候補です。

## 未確認事項

- **母数**: 33件が公開リポジトリ全体かどうか。検索で見つからない PR や、Issue だけで終わった点検がある可能性があります。
- **Actions の実行結果**: ほとんどの PR で、Pages のデプロイ、定期収集、リリース系の Workflow は検証目的で起動していません。マージ後の初回実行で確認する、と書かれています。devlog は、マージ後の Deploy Pages（push 起動）が成功したことを実行履歴で確認しました。Collect devlog は、更新後の実行を確認していません。PR 上の CI の成功は、PR のコメントにある報告で、実行ページは読んでいません。
- **未実行の Workflow**: リリースや署名、外部取得を伴うもの（lgpwmng の internal-crx、memonow・memoez・nestsuite・nonpaper・idontlovepdf-engine・ideanest・txt2voice・managead・md2doc・chatnest・moviecvt・editor の release 系、slide の update-bundle など）は、実行していません。
- **完了していない範囲**: 全 Workflow の実行、実リリース、Secrets の棚卸しは、完了したとは言えません。
- **残課題（提案のみ・未実施）**
  - Pages 系の build ジョブから `pages: write`・`id-token: write` を外す権限分離（clock、fusen、signage、since、design-lab で見送り）
  - nonpaper と managead の release 系の手動入力の扱い（書き込み権限者のみ実行できるため、今回は対象外）
  - chatnest の `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24` の削除（提案のみ）
  - Actions の SHA 固定と、`github-actions` の Dependabot
- **見落としの可能性**: 一覧の1ページ目だけを確認した範囲では、古い Issue・PR の更新分が漏れている可能性があります。

# README・CHANGELOG・AGENTS.md の整備（2026-10〜12）

複数のリポジトリで、README を入口に絞り、変更履歴を CHANGELOG に分け、AI が作業時に守る固有ルールを AGENTS.md に書く整備を順に進めた記録です。**詳細な仕様の正本は各リポジトリの README と運用文書に置き、重複して書かない**という考え方が共通しています。

- 対象は、2026-12-19 時点で認証なしに読めることを確認した公開リポジトリ28件（devlog を含む）です。非公開リポジトリは集計に含めません。
- 根拠は、devlog の自動収集ログと、公開リポジトリのコミット履歴（ファイルを最初に追加したコミット）です。PR 本文は、devlog 以外ほとんど読んでいません。

## 実施背景と期間

- README が長くなり、更新履歴や運用手順が積み上がることを避けるため、「更新履歴は README に積み上げず、CHANGELOG などへ分ける」方針が lg-toolkit-guide の README 雛形にあります（`guides/06_readme_template.md`）。
- 時期は3段階です。2026-10-29 の README 整理、2026-11-29 の CHANGELOG 新設、2026-12-16〜18 の AGENTS.md 新設です。

## 対象・対象外の判断

- devlog では、各 Issue が「README・既存ガイドを詳細の正本とし、重複する仕様説明はリンクで参照する」「バージョンや日付を作り出さない」「コード・設定・テストは変えない」と制約していました（devlog の Issue [#33](https://github.com/YanTKYS/devlog/issues/33)、[#37](https://github.com/YanTKYS/devlog/issues/37)）。
- AGENTS.md は 20〜30 行程度の最低限とし、既存の README やガイドの内容を置き換えません。配備対象にも加えません。
- 収集対象は、2026-12-18 から公開リポジトリだけです（devlog の Issue [#39](https://github.com/YanTKYS/devlog/issues/39)）。devlog の AGENTS.md にも、この方針と過去ログの扱いを入れました。

## 実際の対応結果

### README の整理

| 日付（日本時間） | リポジトリ | 内容 | 関連 |
| --- | --- | --- | --- |
| 10-29 | devlog | README を概要と導線に絞り、設定・実行・公開・開発の手順を運用ガイドへ集約 | Issue [#17](https://github.com/YanTKYS/devlog/issues/17)、PR [#18](https://github.com/YanTKYS/devlog/pull/18) |
| 11-29 | lgpwmng | 利用ガイドを分離し、開発・配布情報への導線を整理 | PR [#34](https://github.com/YanTKYS/lgpwmng/pull/34) |
| 11-29 | markdown-library | 利用・登録・管理手順を整理 | PR [#13](https://github.com/YanTKYS/markdown-library/pull/13) |
| 11-29 | sheltermatch | 利用開始・データ仕様・開発再開手順を整理 | PR [#62](https://github.com/YanTKYS/sheltermatch/pull/62) |

### CHANGELOG.md の新設

- 2026-11-29 に、公開16リポジトリで CHANGELOG.md が新設されました（最初に追加したコミットの日付）。対象は、ai-watch、chouseisan、clock、devlog、fusen、kanban、lg-toolkit-guide、mailexporter、markdown-library、news-watch、okinawa-watch、signage、since、slide、whiteboard、winevtview です。
- それ以前から CHANGELOG があったのは、design-lab、desknets-noticer、proxypac、sheltermatch（追加時期は 2026-08〜10）です。
- ルート直下に CHANGELOG.md を確認できなかったのは、drawio-poc、idontlovepdf、lgpwmng、markdownutil、pdfengine と、`docs/release-notes.md` を持つ idontlovepdf-engine、nestsuite、nonpaper です。意図的かどうかは未確認です。
- devlog の例（PR [#34](https://github.com/YanTKYS/devlog/pull/34)）では、バージョン・タグ・Release が存在しないため、実在するマージ日（日本時間）で記録し、日次ログ・個別ノート・軽微な修正は記録対象から外しました。

### AGENTS.md の新設

- 2026-12-16 の chouseisan（Issue [#48](https://github.com/YanTKYS/chouseisan/issues/48)、PR [#49](https://github.com/YanTKYS/chouseisan/pull/49)）が最初で、devlog の Issue #37 は、その内容を参考にしつつ、そのまま転用しないと指示しています。
- 2026-12-18 に、次の公開14リポジトリで追加されました。ai-watch、clock、devlog、fusen、kanban、lg-toolkit-guide、markdown-library、markdownutil、news-watch、okinawa-watch、signage、since、slide、whiteboard。
- 確認できなかったのは、desknets-noticer、design-lab、drawio-poc、idontlovepdf、idontlovepdf-engine、lgpwmng、mailexporter、nestsuite、nonpaper、pdfengine、proxypac、sheltermatch、winevtview の13件です。未実施か、対象外かは、確認していません。
- devlog の例（Issue [#37](https://github.com/YanTKYS/devlog/issues/37)、PR [#38](https://github.com/YanTKYS/devlog/pull/38)）は、PR のレビューで、公開範囲の記述が現行の収集設計と食い違うという指摘を受け、「秘密情報は一切コミットしない」「公開リポジトリへ非公開情報を流出させない」「収集設定と公開設定は別」の3点に分けて直しました。

## 主要な成果

- 入口（README）、履歴（CHANGELOG）、AI 向けの固有ルール（AGENTS.md）の役割が分かれ、1つの文書に積み上げる状態を避けられました。
- devlog では、作業のたびに同じ制約を指示し直す手間を、AGENTS.md に集約できました。

## 教訓・今後の方針

- AGENTS.md に書く内容は、現行の実装と運用文書を確かめてから決めます。実際、devlog の初版は、収集設計との食い違いをレビューで指摘されました。
- 文書は正本を1つにして、ほかからはリンクで参照します。
- 主要な変更をマージするたびに、CHANGELOG に1行足す運用です。マージ日が確定しない PR では、日付を仮置きして、レビューで確認します。

## 未確認事項

- 各リポジトリの CHANGELOG・AGENTS.md の中身が、方針に沿っているか（devlog 以外は本文を読んでいません）
- AGENTS.md が確認できなかった13リポジトリの扱い
- CHANGELOG・AGENTS.md の整備が、実際の作業の手戻りを減らしたか（効果は測定していません）

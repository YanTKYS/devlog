# 変更履歴

devlog 自体（ログの収集・生成、閲覧UI、運用、デザイン）の主要な変更を記録します。
現在の使い方・設定は [README](README.md) と [運用ガイド](docs/operations.md) を参照してください。

## 記録の方針

- devlog はバージョン番号・タグ・GitHub Releases を使っていません。そのため、変更は**マージ日（日本時間）**の単位で記録します。PR を経ていない変更はコミット日です
- 各リポジトリの開発ログ（`logs/` の日次の自動更新）、個別のノート・調査原文の追加、軽微な修正は記録しません
- 根拠は各 PR と、そのコミットメッセージです。新しい順に並べます
- 今後は、収集処理・閲覧UI・運用・デザインに関わる主要な変更をマージしたときに、該当する月の先頭へ1行追加します

## 2026-12

- **2026-12-31** デザイン系5リポジトリの CC0 と MIT の適用範囲を再評価した記録を `notes/cross-repo/` に追加し、閲覧UIの「ノート」から読めるようにした（[記録](notes/cross-repo/2026-12-cc0-mit-review.md)、Issue [#54](https://github.com/YanTKYS/devlog/issues/54)）
- **2026-12-31** リリース・公開・配布手順の簡素化の記録を `notes/cross-repo/` に追加し、閲覧UIの「ノート」から読めるようにした（[記録](notes/cross-repo/2026-12-release-process.md)、Issue [#51](https://github.com/YanTKYS/devlog/issues/51)）
- **2026-12-27** 公開サイトの favicon 整備と棚卸しの記録を `notes/cross-repo/` に追加し、閲覧UIの「ノート」から読めるようにした（[記録](notes/cross-repo/2026-12-favicon.md)、Issue [#48](https://github.com/YanTKYS/devlog/issues/48)）
- **2026-12-19** 複数リポジトリにまたがる改善の実施記録を `notes/cross-repo/` にまとめ、閲覧UIの「ノート」から読めるようにした。一覧と、GitHub Actions の更新・改名・デザイン Skill の適用・文書整備・UI/UX 評価・テスト保守の6記録を追加した。公開リポジトリの公開情報だけを根拠とする（[一覧](notes/cross-repo/README.md)、Issue [#45](https://github.com/YanTKYS/devlog/issues/45)）
- **2026-12-19** GitHub Actions の公式Actionを予防保守として更新した（checkout v4→v7、setup-python v5→v7、configure-pages v5→v6、upload-pages-artifact v3→v5、deploy-pages v4→v5）。Pages のビルドジョブでは、push しないため checkout の認証情報を保持しないようにした。実行条件・権限・公開内容は変えていない（Issue [#43](https://github.com/YanTKYS/devlog/issues/43)）
- **2026-12-18** リポジトリ名の変更（`desknets_noticer` → `desknets-noticer`）に合わせ、収集対象と Pages の公開対象の該当1件を新名称に更新した。収集は URL をキーに重複を防ぐため、旧名で収集済みの9イベントについて、月別ログのリポジトリ見出しとイベント URL だけを一回限りで新名称へ揃え、日付・内容・件数は変えていない。これで再収集時に同じイベントが重複しない（Issue [#41](https://github.com/YanTKYS/devlog/issues/41)）
- **2026-12-18** 収集対象から private リポジトリ4件を除外し、収集対象を public のみとした。devlog が公開リポジトリで、収集結果を `logs/` にコミットするため。過去の月別ログは当時の記録として残す。今後の追加時は公開状態を確認する（[運用ガイド](docs/operations.md)、Issue [#39](https://github.com/YanTKYS/devlog/issues/39)）
- **2026-12-18** AI エージェント向けの最低限のルールを、ルートの [AGENTS.md](AGENTS.md) にまとめた。ログと派生ファイルの区別、収集対象と公開対象の分離、公開ノートの追加手順などを、詳細の正本へのリンクとともに記す（Issue [#37](https://github.com/YanTKYS/devlog/issues/37)）

## 2026-11

- **2026-11-24** 閲覧UIに「汀線」テーマを追加し、ヘッダーの「テーマ」で標準テーマと切り替えられるようにした。選択はブラウザーに保存し、URLには含めない。テーマは design-skills の Skill「k-shoreline-ui」v0.1.0 を適用したもので、この版数は devlog 自体のバージョンではない（[#32](https://github.com/YanTKYS/devlog/pull/32)、Issue [#31](https://github.com/YanTKYS/devlog/issues/31)）
- **2026-11-08** 閲覧UIの次の3点を変更した（[#22](https://github.com/YanTKYS/devlog/pull/22)、Issue [#21](https://github.com/YanTKYS/devlog/issues/21)）
  - タブの切り替えをブラウザーの履歴に残し、「戻る」で前のタブ・ノート・見出しに戻れるようにした
  - 一覧の絞り込み条件をURLに保持し、再読み込み・共有・戻る/進むで復元できるようにした
  - リポジトリカードから、そのリポジトリのログ一覧へ移動できるようにした

## 2026-10

- **2026-10-29** README を概要と導線に絞り、設定・実行・Pages 公開・ローカル開発の手順を [docs/operations.md](docs/operations.md) に集約した（[#18](https://github.com/YanTKYS/devlog/pull/18)）
- **2026-10-17** 閲覧UIに SVG の favicon を追加した（[#15](https://github.com/YanTKYS/devlog/pull/15)）
- **2026-10-16** 閲覧UIに「ノート」タブを追加した（[#13](https://github.com/YanTKYS/devlog/pull/13)）
  - `scripts/build_site.py` の `PUBLIC_NOTES` に列挙したノートだけを公開する
  - ノート内の相対リンクは、公開ノートならサイト内の移動に、それ以外のファイルなら GitHub 上のファイルに書き換える
  - Markdown 中の HTML は描画せず、文字として表示する
- **2026-10-12** DADS（デジタル庁デザインシステム）を参考に、閲覧UIのスタイルをそのトークンに合わせ、装飾的な効果を除いた（[#10](https://github.com/YanTKYS/devlog/pull/10)）
- **2026-10-12** 月別ログから静的な閲覧UIを生成し、GitHub Pages で公開する仕組みを追加した（[#9](https://github.com/YanTKYS/devlog/pull/9)）
  - 「最近の記録」「今日・昨日」「リポジトリ一覧」の3タブ
  - 公開するのは `config/pages.yml` の許可リストに載せたリポジトリだけ
  - デプロイは収集とは別の `pages.yml` ワークフローで行う

## 2026-08〜2026-10（収集対象の追加・変更）

- **2026-08-19〜2026-10-01** `config/repositories.yml` への直接コミットで、収集対象のリポジトリを複数回追加・変更した。個々の対象の変遷は記録しない

## 2026-08

- **2026-08-30** 直接コミットが PR に含まれるかどうかの判定を、コミットごとの REST 呼び出しから GraphQL の一括問い合わせに変えた。GraphQL は認証が必須になり、トークンがない場合は直接コミットの取得を warning 付きでスキップする（[#6](https://github.com/YanTKYS/devlog/pull/6)）
- **2026-08-30** 収集の API 呼び出しを削減した（[#5](https://github.com/YanTKYS/devlog/pull/5)）
  - devlog 自身のログ更新コミットを、直接コミットとして記録しないようにした
  - 定期実行で遡る日数の既定値を 35 日から 7 日に変更した。手動実行の `lookback_days` は従来どおり
  - 実行ログに、手順ごとの所要時間と API の呼び出し回数を出すようにした
- **2026-08-29** 収集対象ごとの最新の記録を一覧にする `logs/latest.md` を追加した（[#4](https://github.com/YanTKYS/devlog/pull/4)）
- **2026-08-29** 直近2日分を読むための `logs/today.md`・`logs/yesterday.md` を追加した。月別ログから毎回作り直す派生ファイルで、正本は月別ログのまま（[#3](https://github.com/YanTKYS/devlog/pull/3)）
- **2026-08-19** 収集ワークフローの差分判定を修正した。新しく生成された月別ログが未追跡ファイルとして見落とされ、コミットされない問題があった（[#2](https://github.com/YanTKYS/devlog/pull/2)）
- **2026-08-19** 収集処理の日付まわりとバックフィルを改善した（[#1](https://github.com/YanTKYS/devlog/pull/1)）
  - ログの日付を日本時間（UTC+9 固定）で確定するようにした
  - 手動実行時に `lookback_days` で遡る日数を指定し、過去分を取り込めるようにした
  - バックフィル時の取得件数の上限を撤廃した
- **2026-08-19** 初期実装（コミット [ce64263](https://github.com/YanTKYS/devlog/commit/ce64263)）
  - 複数リポジトリの merged PR・Release・デフォルトブランチへの直接コミットを、GitHub Actions と Python 標準ライブラリで毎日収集し、`logs/YYYY/YYYY-MM.md` に蓄積する
  - 設計判断などの人が書く記録は `projects/`・`notes/` に分けた

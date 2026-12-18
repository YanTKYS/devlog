# AGENTS.md

devlog（複数リポジトリの開発記録を自動収集し、GitHub Pages で公開するリポジトリ）を開発するエージェント向けの最低限のルールです。仕様の正本は [README.md](./README.md)、[logs/README.md](./logs/README.md)、[docs/operations.md](./docs/operations.md) です。ここには重複して書きません。

## ログと派生ファイル

- `logs/YYYY/YYYY-MM.md` は GitHub Actions が自動収集する正本です。指示なく手で編集せず、過去ログを書き換えません。見出しの形式を崩しません。
- `logs/today.md` / `yesterday.md` / `latest.md` と `_site/` は生成物です。正本から再生成し、`_site/` はコミットしません。
- 収集は `scripts/collect.py`、サイト生成は `scripts/build_site.py` で行います。どちらも Python 標準ライブラリだけで動かし、依存を追加しません。

## 収集対象と公開対象

- 収集対象（[config/repositories.yml](./config/repositories.yml)）と Pages の公開対象（[config/pages.yml](./config/pages.yml)）は別の設定です。指示なく、どちらの範囲も、既存の収集方式も変更しません。
- 収集対象は public リポジトリだけです。追加する前に、GitHub 上で公開状態を確認します。private は追加しません。
- 秘密情報（トークンなど）は一切コミットしません。
- GitHub Pages は公開サイトで、devlog リポジトリ自体も公開されています。非公開リポジトリの情報を、公開ページ・公開ノート・公開リポジトリ（コミットする `logs/` を含む）へ流出させません。
- `config/pages.yml` に private リポジトリを追加しません。この設定は公開ページの絞り込みで、`logs/` の内容は制限しません。過去の月別ログは当時の記録として維持し、削除・改変しません。
- ノートは `scripts/build_site.py` の `PUBLIC_NOTES` に載せたものだけを公開します。追加時は `.github/workflows/pages.yml` の `paths` も更新します（手順は運用ガイド）。`notes/` と `data/deepresearch/` を丸ごと公開しません。

## 進め方

- Issue の変更範囲を守り、要件外の再設計・過剰なテストや追加ルールを入れません。
- 変更後は `python3 -m unittest discover -s tests` と `node --test tests/site_lib.test.js tests/markdown_lib.test.js` を実行します。
- 運用・閲覧UIなど主要な変更は [CHANGELOG.md](./CHANGELOG.md) に追記します（マージ日ベース、新しい日付を上に）。
- 実機・実環境で確認できていない事項は、PR に明記します。
- `AGENTS.md` は配備対象ではありません（`pages.yml` の `paths` や `PUBLIC_NOTES` に追加しません）。

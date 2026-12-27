# 公開サイトの favicon 整備と棚卸し（2026-12）

GitHub Pages で公開しているサイトの favicon 未設定を解消した横断対応と、残対象の棚卸しの記録です。起点は devlog の Issue [#48](https://github.com/YanTKYS/devlog/issues/48) です。機能改善や UI 刷新は対象外です。**対象の24サイトすべてで、公開トップに有効な favicon があることを確認しました。**

## 確認範囲と方法

- **母数**: 2026-12-27 時点で「公開リポジトリ・非アーカイブ・GitHub Pages が有効」の24件です。GitHub API のリポジトリ情報（Pages の有無）から数えました。公開リポジトリであることだけでは対象にしていません。
- **Launcher との関係**: 24件のうち、Launcher（`yantkys.github.io`）に登録されていないのは、Launcher 自身と okinawa-icons の2件です。
- **確認方法**: 公開中のページを取得し、`<link rel="icon">` の指定と参照先の応答を確認しました。トップページはブラウザー（Chromium）で開き、指定された favicon を画像として読み込めるかも確認しました。リポジトリ内のファイルの有無だけでは判断していません。残り2件の実装後に、24件すべてを同じ方法で再確認しました。
- 下位ページは、公開トップからリンクでたどれる同じサイト内のページを確認しました。design-lab は、公開フォルダー内の HTML 23件すべてを確認しました。

## 棚卸しの結果（24件）

| 区分 | 件数 | 対象 |
| --- | --- | --- |
| 今回の対応で設定（先行分） | 12 | 下の一覧 |
| 以前から設定済み（変更不要） | 10 | yantkys.github.io、ai-watch、design-lab、devlog、drawio-poc、editor、markdown-library、news-watch、okinawa-icons、okinawa-watch |
| 棚卸しで意図的な空指定と確認し、その後に設定 | 1 | idontlovepdf |
| 棚卸しで公開トップの未設定を確認し、その後に設定 | 1 | lg-toolkit-guide |
| 未設定・確認不能 | 0 | |

### 今回の対応で設定した14件

いずれも 2026-12-27 にマージされ、公開ページへの反映を確認しました。

| リポジトリ | Issue | PR |
| --- | --- | --- |
| kanban | [#29](https://github.com/YanTKYS/kanban/issues/29) | [#30](https://github.com/YanTKYS/kanban/pull/30) |
| since | [#20](https://github.com/YanTKYS/since/issues/20) | [#21](https://github.com/YanTKYS/since/pull/21) |
| fusen | [#22](https://github.com/YanTKYS/fusen/issues/22) | [#23](https://github.com/YanTKYS/fusen/pull/23) |
| clock | [#48](https://github.com/YanTKYS/clock/issues/48) | [#49](https://github.com/YanTKYS/clock/pull/49) |
| signage | [#50](https://github.com/YanTKYS/signage/issues/50) | [#51](https://github.com/YanTKYS/signage/pull/51) |
| proxypac | [#14](https://github.com/YanTKYS/proxypac/issues/14) | [#15](https://github.com/YanTKYS/proxypac/pull/15) |
| lgpwmng | [#37](https://github.com/YanTKYS/lgpwmng/issues/37) | [#38](https://github.com/YanTKYS/lgpwmng/pull/38) |
| idontlovepdf-engine | [#35](https://github.com/YanTKYS/idontlovepdf-engine/issues/35) | [#36](https://github.com/YanTKYS/idontlovepdf-engine/pull/36) |
| markdownutil | [#69](https://github.com/YanTKYS/markdownutil/issues/69) | [#70](https://github.com/YanTKYS/markdownutil/pull/70) |
| itoman-design | [#97](https://github.com/YanTKYS/itoman-design/issues/97) | [#98](https://github.com/YanTKYS/itoman-design/pull/98) |
| okinawa-dx-report | [#8](https://github.com/YanTKYS/okinawa-dx-report/issues/8) | [#9](https://github.com/YanTKYS/okinawa-dx-report/pull/9) |
| poc-lab | [#89](https://github.com/YanTKYS/poc-lab/issues/89) | [#90](https://github.com/YanTKYS/poc-lab/pull/90) |
| idontlovepdf | [#16](https://github.com/YanTKYS/idontlovepdf/issues/16) | [#17](https://github.com/YanTKYS/idontlovepdf/pull/17) |
| lg-toolkit-guide | [#84](https://github.com/YanTKYS/lg-toolkit-guide/issues/84) | [#85](https://github.com/YanTKYS/lg-toolkit-guide/pull/85) |

最後の2件は、棚卸しの結果を受けて追加したものです。lg-toolkit-guide は既存の SVG ファイルを参照し、ほかの13件は SVG を data URI で HTML に埋め込んでいます。いずれも外部サイトへの通信はありません。

## 個別に確認した対象

### idontlovepdf（意図的な空指定から変更）

- 棚卸しの時点では、`index.html` に `<link rel="icon" href="data:,">` があり、直前のコメントに「既定のfavicon要求（外部・同一origin問わず）を発生させない」と理由が書かれていました。設定漏れではありません。
- SVG の data URI も通信を発生させないため、この意図とは両立します。ページに CSP の指定はありません。
- ただし、ほかの12件と同じ書き方をそのまま使うと、同リポジトリの CI が失敗します。静的構造チェックが `http://` を含む行を外部URL参照とみなすため、SVG の名前空間 `http://www.w3.org/2000/svg` が検出されます。
- 個別 Issue [#16](https://github.com/YanTKYS/idontlovepdf/issues/16) を作り、PR [#17](https://github.com/YanTKYS/idontlovepdf/pull/17) で、名前空間の URL をパーセントエンコードした SVG を埋め込みました。検査は緩めていません。

### lg-toolkit-guide（公開トップが未設定）

- 棚卸しの時点では、リンクでたどれる32ページのうち、favicon があるのは補助ツールの2ページだけでした。
- 以前の PR [#55](https://github.com/YanTKYS/lg-toolkit-guide/pull/55) では、テーマを確認できないことを理由に、トップを未対応としていました。今回、公開 HTML から、Jekyll の既定テーマ（primer）で生成されていることを確認しました。
- 個別 Issue [#84](https://github.com/YanTKYS/lg-toolkit-guide/issues/84) を作り、PR [#85](https://github.com/YanTKYS/lg-toolkit-guide/pull/85) で `_includes/head-custom.html` を追加し、既存の `tools/favicon.svg` を参照しました。
- 公開後、リンクでたどれる32ページすべてに favicon があることを確認しました。

### drawio-poc（変更不要）

draw.io 由来の `favicon.ico` が指定され、公開ページで有効です。置き換えません。

### poc-lab の各 PoC（トップのみ対応済み）

- Issue #89 の範囲は公開トップです。配下の PoC 16件のうち、14件は `data:,` の空指定、2件（pele、field-photo-report）は指定がありません。
- 空指定の理由の記載は、確認できませんでした。
- 判断: 各 PoC は独立した検証用のため、今回の追加変更の対象外としました。

## 教訓・今後の方針

- favicon の有無は、公開ページの指定と、参照先が有効かどうかで判断します。`data:,` は「指定あり」でも表示されないため、設定済みとは分けて数えます。
- 横展開では、同じ書き方が各リポジトリの検査を通るとは限りません。閉域向けに外部URLを検査しているリポジトリでは、SVG の名前空間の書き方に注意します。
- Markdown だけで公開しているサイトは、リポジトリにテーマの設定がなくても、公開 HTML からテーマを確認できます。

## 未確認事項・残課題

- 実際のタブ・ブックマークでの見え方は、確認していません。Safari など、SVG の favicon に対応しないブラウザーでは、既定のアイコンになる場合があります。
- リンクでたどれない下位ページは、design-lab を除き、確認していません。
- 対象の24サイトに、追加実装の残りはありません。

# デザインの Skill 化と独立適用検証（2026-11〜12）

独自デザインを Agent Skill にし、別の AI が別のリポジトリへ適用できるかを、複数のリポジトリで確かめた記録です。最初の事例（「糸の交点」）の詳しい振り返りは、既存のノート[独自デザインの Skill 化と別 AI への移植の振り返り](../design-skill-reuse.md)にあります。**この記録は、その後の広がりを俯瞰するもので、既存ノートの内容は複製しません。**

- 対象は、2026-12-19 時点で認証なしに読めることを確認した公開リポジトリです。
- 根拠は、devlog の自動収集ログ（merged PR の記録）と、各公開リポジトリの PR タイトル・コミットメッセージです。
- 適用の出来栄えや利用者への効果は、PR の本文を読んでいないため評価しません。事実は、何が・いつ・どのリポジトリへ適用されたかに限ります。

## 実施背景と期間

- 2026-11-20 に、devlog の PR [#30](https://github.com/YanTKYS/devlog/pull/30)（振り返りノート）と markdown-library の PR [#11](https://github.com/YanTKYS/markdown-library/pull/11)（「糸の交点」の適用）がマージされました。
- 2026-11-24 に、別の Skill による適用が3件続きました。
- 2026-12-13 に、「独立適用検証」と題した PR が12のリポジトリで一斉にマージされました。

## 対象・対象外の判断

- 「独立適用検証」は、題名から、Skill を別のリポジトリへ独立して適用して確かめる検証と読めます。定義そのものは、各 Issue の本文で確認していません。
- 標準のテーマを残し、切り替えられる形にすることが、devlog の Issue [#31](https://github.com/YanTKYS/devlog/issues/31) の条件でした。
- 非公開リポジトリへの適用は、この記録の対象外です。

## 実際の対応結果

### 2026-11 の適用

| 日付 | リポジトリ | 内容 | 関連 |
| --- | --- | --- | --- |
| 11-20 | markdown-library | 「糸の交点」を適用 | PR [#11](https://github.com/YanTKYS/markdown-library/pull/11) |
| 11-24 | devlog | 汀線テーマ（k-shoreline-ui v0.1.0）。標準テーマとの切り替え、閲覧性の維持 | Issue [#31](https://github.com/YanTKYS/devlog/issues/31)、PR [#32](https://github.com/YanTKYS/devlog/pull/32) |
| 11-24 | clock | 標示板テーマ（l-signage-ui v0.1.0）。標準テーマとの切り替え、視認性の維持 | PR [#35](https://github.com/YanTKYS/clock/pull/35) |
| 11-24 | since | 折本テーマ（h-prime-ui Skill v0.1.0）を独立実装として追加 | PR [#9](https://github.com/YanTKYS/since/pull/9) |
| 12-01 | proxypac | 型と彩（N案）Skill の独立適用検証 | PR [#11](https://github.com/YanTKYS/proxypac/pull/11) |

### 2026-12-13 の独立適用検証

| リポジトリ | 内容 | 関連 |
| --- | --- | --- |
| devlog | 潮の輪郭を開発ログの閲覧 UI に適用 | PR [#36](https://github.com/YanTKYS/devlog/pull/36) |
| chouseisan | 出欠一覧と回答欄に「菊畑の灯り」を適用（第2弾） | PR [#37](https://github.com/YanTKYS/chouseisan/pull/37) |
| clock | 大綱をタイマー設定の時間と開始時刻に適用（第4弾） | PR [#43](https://github.com/YanTKYS/clock/pull/43) |
| desknets-noticer | 設定画面にデザイン案「美々の水平線」を適用 | PR [#8](https://github.com/YanTKYS/desknets-noticer/pull/8) |
| idontlovepdf | 糸満意匠室「荒崎の先端」を適用し、編集の道のりを表示 | PR [#13](https://github.com/YanTKYS/idontlovepdf/pull/13) |
| kanban | 琉球ガラスの器を進捗表示に適用（第3弾） | PR [#24](https://github.com/YanTKYS/kanban/pull/24) |
| markdown-library | ミーカガンを一覧・検索・詳細に適用し、文字拡大と高コントラストを追加（第2弾）。検索条件に「海ぶどうの房」を検証適用 | PR [#17](https://github.com/YanTKYS/markdown-library/pull/17)、[#19](https://github.com/YanTKYS/markdown-library/pull/19) |
| news-watch | 祈りの丘を週刊・月刊レビューの閲覧 UI に適用（第3弾） | PR [#44](https://github.com/YanTKYS/news-watch/pull/44) |
| nonpaper | 青紋を会議作成・資料登録の操作 UI に適用（第2弾） | PR [#24](https://github.com/YanTKYS/nonpaper/pull/24) |
| signage | うみふぞーを複数シーン編集の操作 UI に適用（第2弾） | PR [#45](https://github.com/YanTKYS/signage/pull/45) |
| since | 詳細画面に「暦で見る」を追加（日日のこよみの適用） | PR [#15](https://github.com/YanTKYS/since/pull/15) |
| slide | テーマ選択に「与座の水車」の輪を適用 | PR [#12](https://github.com/YanTKYS/slide/pull/12) |

- 件数は、公開確認済みの12リポジトリで13件の PR です（markdown-library が2件）。
- **取り消しの事例**: chouseisan では、2026-12-15 に「菊畑の灯り」の部分適用を取り消し、出欠一覧と回答欄を従来の UI に戻しました（Issue [#42](https://github.com/YanTKYS/chouseisan/issues/42)、PR [#43](https://github.com/YanTKYS/chouseisan/pull/43)）。コミットメッセージによると、濃紺パネル、行列表示、選択枠、選択件数の表示と関連する CSS・JavaScript を削除し、主催者コメントなど別の変更は維持しています。

## 主要な成果

- 独自のデザインを、Skill として別の AI が別のリポジトリへ適用できる形にできました。適用先は、閲覧 UI・操作 UI・設定画面・編集画面と広がっています。
- 標準テーマと切り替えられる形で入れることで、既存の表示を壊さずに検証できました（devlog、clock の PR タイトルによる）。
- 適用を取り消す判断も、履歴を消さずに記録されました（chouseisan）。

## 教訓・今後の方針

- Skill の適用は、見た目だけでなく操作の体系まで及ぶことがあります。chouseisan の取り消しは、適用の範囲を操作の部分まで広げるときは、元に戻せる単位で入れておく価値を示しています。ただし、取り消しの理由は、本文を読んでいないため確認していません。
- 適用先ごとに「標準へ戻せる」ことを最初の条件にしておくと、検証の失敗が小さく済みます。
- 次回の手順は、既存ノートの末尾にある次回の手順を参照してください。

## 未確認事項

- 各適用の出来栄え（閲覧性、操作性、アクセシビリティ）と、利用者からの反応
- chouseisan で部分適用を取り消した理由
- 2026-12-13 の12リポジトリ以外で適用や検証が行われたかどうか（非公開リポジトリを含む）
- Skill 自体のバージョンや配布方法の最新状況（devlog の汀線テーマの「v0.1.0」は Skill の版数で、devlog のバージョンではありません）

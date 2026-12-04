# glycoms-data

GlycoMS（MALDI-TOF MS の N 型糖鎖アサイン用ウェブアプリ、AI Studio 版）が読み込む参照データ。生物種ごとにフォルダを分けている。

- `index.json`：使える生物種の一覧（作成日時・件数・git のタグ）
- `taxon<NCBI Taxonomy ID>/`：その生物種の参照データ（JSON 7 ファイル。`manifest.json` に元ファイル・件数・列）
  - `taxon9606`：Homo sapiens
  - `taxon9913`：Bos taurus（FBS 由来の糖鎖の確認用）。GlyCosmos の構造のみ。GlyConnect・GlyGen の補完・研究室の代表構造は空（各ファイルの `manifest.json` の note）

データは GlycoMS（R 版）の参照データから機械的に書き出したもの。データを更新するたびに `data-YYYYMMDD-HHMM` のタグを付ける。アプリはタグで固定した版を取り込む。

## 出典と利用条件

各ファイルは次の公開データベースのデータを含む（またはそれから作った）。各ファイルの利用条件は、下の表の元データベースの条件に従う。CC BY 4.0 のデータを使うときは、そのデータベースを出典として示すこと。利用条件は 2026-12-04 に各データベース自身のページで確認した。

| ファイル | 出典 | 利用条件（確認したページ） |
|---|---|---|
| `glycosmos_taxon*.json` | GlyCosmos Portal（https://glycosmos.org/）の生物種別の糖鎖一覧。取得日は `manifest.json` の source | CC BY 4.0（https://glycosmos.org/license 、詳細は https://doc.glycosmos.org/policies ） |
| `glyconnect_*.json` | GlyConnect（https://glyconnect.expasy.org/）。release は `manifest.json` の release | CC BY 4.0（GlyConnect のサイトの「License」のリンク先：https://glyconnect.expasy.org/ ） |
| `glygen_taxon*.json` | GlyGen（https://www.glygen.org/）の API で組成から構造を補完したもの | CC BY 4.0（https://www.glygen.org/license ） |
| 各ファイルの `GlyTouCan` 列 | GlyTouCan（https://glytoucan.org/）のアクセッション | CC0 1.0（出典の表示は不要。https://doc.glytoucan.org/en/Terms-and-Conditions ） |
| `project_structures.json`  | |
| `library_*.json`・`structure_geometry_by_id_*.json` | 上の構造から GlycoMS（R 版）が計算した構造図の座標 | 元の構造の出典の条件に従う |

改変：列の選択と名前の変更、JSON への変換、組成の計算と構造図の座標の追加を行った。元データの内容（構造・アクセッション）は変えていない。

### 引用

各データベースが推奨する引用（GlyCosmos の Policies ページより）：

- GlyCosmos：Yamada, I., Shiota, M., Shinmachi, D., et al. (2020). The GlyCosmos Portal: a unified and comprehensive web resource for the glycosciences. *Nature Methods*, 17(7), 649–650. https://doi.org/10.1038/s41592-020-0879-8
- GlyTouCan：Fujita, A., Aoki, N. P., Shinmachi, D., et al. (2021). The international glycan repository GlyTouCan version 3.0. *Nucleic Acids Research*, 49(D1), D1529–D1533. https://doi.org/10.1093/nar/gkaa947

### ライセンスの文書

- CC BY 4.0（クリエイティブ・コモンズ 表示 4.0 国際）
  - 要約（Deed、法的な効力はない）：https://creativecommons.org/licenses/by/4.0/
  - 法的な本文（Legal Code）：https://creativecommons.org/licenses/by/4.0/legalcode
- CC0 1.0（パブリック・ドメイン提供）：https://creativecommons.org/publicdomain/zero/1.0/

# glycoms-data

GlycoMS（MALDI-TOF MS の N 型糖鎖アサイン用ウェブアプリ、AI Studio 版）が読み込む参照データ。生物種ごとにフォルダを分けている。

- `index.json`：使える生物種の一覧（作成日時・件数・git のタグ）
- `taxon<NCBI Taxonomy ID>/`：その生物種の参照データ（JSON 7 ファイル。`manifest.json` に元ファイル・件数・列）
  - `taxon9606`：Homo sapiens
  - `taxon9913`：Bos taurus（FBS 由来の糖鎖の確認用）。GlyCosmos の構造のみ。GlyConnect・GlyGen の補完・研究室の代表構造は空（各ファイルの `manifest.json` の note）

データは GlycoMS（R 版）の参照データから機械的に書き出したもの。データを更新するたびに `data-YYYYMMDD-HHMM` のタグを付ける。アプリはタグで固定した版を取り込む。

## 出典と利用条件

各ファイルは次の公開データベースのデータを含む（またはそれから作った）。利用するときは各データベースを出典として示すこと。

| ファイル | 出典 | 利用条件 |
|---|---|---|
| `glycosmos_taxon*.json` | GlyCosmos Portal（https://glycosmos.org/）の生物種別の糖鎖一覧。取得日は `manifest.json` の source | CC BY 4.0（https://glycosmos.org/license） |
| `glyconnect_*.json` | GlyConnect（https://glyconnect.expasy.org/）、release は `manifest.json` の release | CC BY 4.0（GlyGen の license ページの記載による：https://www.glygen.org/license） |
| `glygen_taxon*.json` | GlyGen（https://www.glygen.org/）API で組成から構造を補完したもの | CC BY 4.0（https://www.glygen.org/license） |
| 各ファイルの `GlyTouCan` | GlyTouCan（https://glytoucan.org/）のアクセッション | CC BY 4.0（GlyGen の license ページの記載による） |
| `project_structures.json` | 研究室で決めた代表構造の表 | 公開してよい（作成者の判断） |
| `library_*.json`・`structure_geometry_by_id_*.json` | 上の構造から GlycoMS（R 版）が計算した構造図の座標 | 上の出典に従う |

改変：列の選択と名前の変更、JSON への変換、組成の計算と構造図の座標の追加を行った。元データの内容（構造・アクセッション）は変えていない。

ライセンス本文：https://creativecommons.org/licenses/by/4.0/

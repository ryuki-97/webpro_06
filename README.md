# webpro_06

## レポート用のシステム開発の対象
1. 推し一覧
1. バスケ選手
1. ゲーム一覧


### スキーマ
#### 推し一覧
##### スキーム
| 項目名 | 型 | 内容 |
|:-----:|:-----:|:----:|
| id | 数値 | ナンバーリング |
| name | 文字列 | 名前 |
| job | 文字列 | 職種 |
| birth | 日付 | 生年月日 |
| age | 数値 | 年齢 |
| detail | テキスト | 詳細 |

##### ページ遷移
```mermaid
stateDiagram-v2
[*] --> entry:一覧ページ
entry:/public/fav.html
entry --> /views/fav_detail.ejs:詳細表示
entry --> detail:追加画面の表示
detail:/public/fav_detaile.html
detail --> /vies/fav_change.ejs:変更画面の表示
entry --> /pubulic/fav_delete.html:削除画面の表示
```
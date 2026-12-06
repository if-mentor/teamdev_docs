# comments（コメント）

## テーブル概要

| 項目 | 内容 |
| --- | --- |
| テーブル名 | comments |
| 論理名 | コメント |
| 概要 | 投稿に対するコメント情報を管理する |

## カラム定義

| カラム名 | 型 | キー | デフォルト | NOT NULL | 備考 |
| --- | --- | --- | --- | :---: | --- |
| id | int8 | PRIMARY | AUTO INCREMENT | ○ | |
| user_id | uuid | FOREIGN | | ○ | |
| post_id |	int8 | FOREIGN | | ○ | |
| content | text | | | ○ | |
| created_at | timestamp | | NOW | ○ | |
| updated_at | timestamp | | NOW | ○ | |

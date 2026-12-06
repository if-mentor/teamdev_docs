# posts（投稿）

## テーブル概要

| 項目 | 内容 |
| --- | --- |
| テーブル名 | posts |
| 論理名 | 投稿 |
| 概要 | ユーザーによる投稿情報を管理する |

## カラム定義

| カラム名 | 型 | キー | デフォルト | NOT NULL | 備考 |
| --- | --- | --- | --- | :---: | --- |
| id | int8 | PRIMARY | AUTO INCREMENT | ○ | |
| user_id | uuid | FOREIGN | | ○ | |
| category_id |	int8 | FOREIGN | | ○ | |
| title | varchar(100) | | | ○ | |
| content | text | | | ○ | |
| image_path | text | | | ○ | |
| created_at | timestamp | | NOW | ○ | |
| updated_at | timestamp | | NOW | ○ | |

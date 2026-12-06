# categories（カテゴリー）

## テーブル概要

| 項目 | 内容 |
| --- | --- |
| テーブル名 | categories |
| 論理名 | カテゴリー |
| 概要 | 投稿をカテゴリー別に分類するためのマスターテーブル |

## カラム定義

| カラム名 | 型 | キー | デフォルト | NOT NULL | 備考 |
| --- | --- | --- | --- | :---: | --- |
| id | int8 | PRIMARY | AUTO INCREMENT | ○ | |
| name | varchar(20) | | | ○ | |
| created_at | timestamp | | NOW | ○ | |
| updated_at | timestamp | | NOW | ○ | |

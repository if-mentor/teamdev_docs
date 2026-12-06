# profiles（プロフィール）

## テーブル概要

| 項目 | 内容 |
| --- | --- |
| テーブル名 | profiles |
| 論理名 | プロフィール |
| 概要 | ユーザーのプロフィール情報を管理する |

## カラム定義

| カラム名 | 型 | キー | デフォルト | NOT NULL | 備考 |
| --- | --- | --- | --- | :---: | --- |
| id | uuid | PRIMARY | UID | ○ | Authenticationから発行されるUIDをIDとして使用する |
| name | varchar(50) | | | ○ | |
| email | varchar | | | ○ | |
| image_path | text | | | - | |
| created_at | timestamp | | NOW | ○ | |
| updated_at | timestamp | | NOW | ○ | |

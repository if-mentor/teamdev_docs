```mermaid
erDiagram
	profiles ||--o{ posts : "投稿する"
	profiles ||--o{ comments : "コメントする"
	categories ||--o{ posts : "分類する"
	posts ||--o{ comments : "コメントされる"

	profiles {
		uuid id PK
		varchar name "NOT NULL"
		varchar email "NOT NULL"
		text image_path
		timestamp created_at "NOT NULL"
		timestamp updated_at "NOT NULL"
	}

	categories {
		int8 id PK "AUTO INCREMENT"
		varchar name "NOT NULL"
		timestamp created_at "NOT NULL"
		timestamp updated_at "NOT NULL"
	}

	posts {
		int8 id PK "AUTO INCREMENT"
		uuid user_id FK "NOT NULL"
		int8 category_id FK "NOT NULL"
		varchar title "NOT NULL"
		text content "NOT NULL"
		text image_path "NOT NULL"
		timestamp created_at "NOT NULL"
		timestamp updated_at "NOT NULL"
	}

	comments {
		int8 id PK "AUTO INCREMENT"
		uuid user_id FK "NOT NULL"
		int8 post_id FK "NOT NULL"
		text content "NOT NULL"
		timestamp created_at "NOT NULL"
		timestamp updated_at "NOT NULL"
	}
```

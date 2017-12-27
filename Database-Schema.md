## `users`

|column name | data type | details |
------------ | --------- | ------- |
| `id` | integer | not null, primary key |
| `username` | string | not null, unique, indexed |
| `img_url` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed
| `created_at` | datetime | not null
| `updated_at` | datetime | not null

## `bookshelves`

| column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key, |
| `name` | string | not null |

* `user_id` references `users`

## `books`

| column name | data types | details |
| ----------- | ---------- | ------- |
| `id` | integer | not null, primary key |
| `bookshelf_id` | integer | not null, foreign key, indexed |
| `title` | string | not null |
| `year` | integer | not null |
| `cover_url` | string | not null |
| `average_score` | float | not null |

* `bookshelf_id` references `bookshelves`

## `reviews`

| column name | data types | details |
| ----------- | ---------- | ------- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, foreign key, indexed |
| `book_id` | integer | not null, foreign key, indexed |
| `score` | integer | not null |
| `body` | string | not null |

* `author_id` references `users`
* `book_id` references `books`
* index on `[:book_id, :author_id], unique: true`

## `comments`

| column name | data types | details |
| ----------- | ---------- | ------- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, foreign key, indexed |
| `comment_id` | integer | not null, foreign key, indexed |
| `body` | string | not null |

* `author_id` references `users`
* `comment_id` references `comments`
## `users`

|column name | data type | details |
------------ | --------- | ------- |
| `id` | integer | not null, primary key |
| `username` | string | not null, unique, indexed |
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
| `default_shelf` | boolean | default: `false` |

* `user_id` references `users`
* index on `[:name, :user_id], unique: true`

## `books`

| column name | data types | details |
| ----------- | ---------- | ------- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `author` | string | not null |
| `year` | integer | not null |
| `description` | string | not null |
| `cover_url` | string | not null |

## `bookshelf_ownerships`

| column name | data types | details |
| ----------- | ---------- | ------- |
| `id` | integer | not null, primary key |
| `bookshelf_id` | integer | not null, foreign key, indexed |
| `book_id` | integer | not null, foreign key, indexed |

* `bookshelf_id` references `bookshelves`
* `book_id` references `books`

## `reviews`

| column name | data types | details |
| ----------- | ---------- | ------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key, indexed |
| `book_id` | integer | not null, foreign key, indexed |
| `score` | integer | not null |
| `body` | string | default: `""` |

* `user_id` references `users`
* `book_id` references `books`
* index on `[:book_id, :author_id], unique: true`
```
**users**

column name        data type     details
id                 integer       not null, primary key
username           string        not null, unique, indexed
img_url            string        not null
password_digest    string        not null
session_token      string        not null, indexed
created_at         datetime      not null
updated_at         datetime      not null

**bookshelves**

column name       data type     details
id                integer       not null, primary key
user_id           integer       not null, foreign key

# Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints:

### `users`
* `POST /api/users` - Sign up
* `GET /api/users/:id` - User's home page

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `bookshelves`

* `GET /api/bookshelves` - Bookshelf index
* `GET /api/bookshelves/:id` - Returns a specific bookshelf
* `POST /api/bookshelves` - Creates a bookshelf
* `PATCH /api/bookshelves/:id` - Updates a bookshelf
* `DELETE /api/bookshelves/:id` - Removes a bookshelf
* `DELETE /api/bookshelves/:id/:book_id - Deletes a bookshelf ownership

### `books`

* `GET /api/books` - Returns all books
* `GET /api/books/:id` - Returns a specific book

### `bookshelf_ownerships`

* `GET /api/bookshelf_ownerships` - Bookshelf ownership index
* `POST /api/bookshelf_ownerships` - Creates a bookshelf ownership
* `GET /api/bookshelf_ownerships/:id` - Bookshelf ownership show
* `PATCH /api/bookshelf_ownerships/:id` - Updates a bookshelf ownership
* `DELETE /api/bookshelves/:id/:book_id` - Deletes a bookshelf ownership

### `reviews`

* `GET /api/reviews` - Review index
* `POST /api/reviews` - Creates a review
* `GET /api/reviews/:id` = Review show
* `PATCH /api/reviews/:id` - Updates a review
* `DELETE /api/reviews/:id` - Removes a review

## Frontend Routes:

* `/` - Signin if user is signed in, otherwise current user's show page
* `/users/:userId` - User profile/homepage (with bookshelves)
* `/bookshelves/:bookshelfId` - Bookshelf show page
* `/books` - Book index
* `/books/:bookId` - Book show page (with reviews)
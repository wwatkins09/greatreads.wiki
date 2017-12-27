# Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints:

### `users`
* `GET /api/users/:id` - User's home page
* `POST /api/users` - Sign up

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `bookshelves`

* `GET /api/bookshelves/:id` - Returns a specific bookshelf
* `POST /api/bookshelves` - Creates a bookshelf
* `PATCH /api/bookshelves/:id` - Updates a bookshelf
* `DELETE /api/bookshelves/:id` - Removes a bookshelf

### `books`

* `GET /api/books` - Returns all books
* `GET /api/books/:id` - Returns a specific books

### `reviews`

* `POST /api/reviews` - Creates a review
* `PATCH /api/reviews/:id` - Updates a review
* `DELETE /api/reviews/:id` - Removes a review

### `comments`

* `POST /api/reviews/:id/comments` - Creates a comment
* `DELETE /api/comments/:id` - Removes a comment

## Frontend Routes:

* `/signup`
* `/users/:userId` - User profile/homepage
* `/users/:userId/bookshelves` - User's bookshelves
* `/users/:userId/bookshelves/:bookshelfId` - Bookshelf show page
* `/books` - Book index
* `/books/:bookId` - Book show page (with reviews)
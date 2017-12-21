Frontend Routes:

* /login
* /signup
* /users/:userId - User profile/homepage
* /users/:userId/bookshelves - User's bookshelves
* /books - Book index
* /books/reviews - Book reviews

API Endpoints:

* users

  * POST /api/users - sign up

* bookshelves

* * GET /api/bookshelves/:id - Returns a specific bookshelf
* * POST /api/bookshelves - Creates a bookshelf
* * PATCH /api/bookshelves/:id - Updates a bookshelf
* * DELETE /api/bookshelves/:id - Removes a bookshelf

* books

* * GET /api/books - Returns all books
* * GET /api/books/:id - Returns a specific books

* reviews

* * POST /api/reviews - Creates a review
* * PATCH /api/reviews/:id - Updates a review
* * DELETE /api/reviews/:id - Removes a review

* comments

* * POST /api/comments - Creates a comment
* * DELETE /api/comments/:id - Removes a comment
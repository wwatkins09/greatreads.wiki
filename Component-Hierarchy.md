# React Component Hierarchy

## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

## NavBar
* `NavBar`
  * Components:
    * `SessionButtonsContainer` + `SessionButtons`
      * State: `session`

All other components are rendered inside of `MainPage`

## Session Form
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`

## Bookshelves
* `BookshelfIndexContainer` + `BookshelfIndex`
  * Route: `/#/bookshelves`
  * State: `users[:id]`, `bookshelves`, `books`
  * Components:
    * `BookshelfIndexItem`
      * State: `users[:id]`, `bookshelves[:id]`, `books`

* `BookshelfShowContainer` + `BookshelfShow`
  * Route: `/#/bookshelves/:bookshelfId`
  * State: `bookshelves[:id]`, `users[:id]`, `books`

* `BookshelfFormContainer` + `BookshelfForm`
  * Route: `/#/bookshelves/new`
  * State: `errors.bookshelfForm`

## Books
* `BookIndexContainer` + `BookIndex`
  * Route: `/#/books`
  * State: `books`
  * Components:
    * `BookIndexItem`
      * State: `books[:id]`

* `BookShowContainer` + `BookShow`
  * Route: `/#/books/:bookId`
  * State: `books[:id]`
  * Components:
    * `ReviewIndexContainer` + `ReviewIndex`
      * State: `users[:id]`, `books[:id]`, `reviews[:id]`
    * `ReviewFormContainer`
      * State: `users[:id]`, `books[:id]`, `reviews[:id]`

## BooksSearch
* `BookSearchIndexContainer` + `BookSearchIndex`
  * Route: `/#/`
  * State: `ui`
  * Components:
    * `BookSearchIndexItem`
    * State: none (made with separate ajax request)
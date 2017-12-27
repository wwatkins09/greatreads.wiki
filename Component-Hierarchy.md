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
    * `SessionFormContainer` + `SessionForm` 

All other components are rendered inside of `MainPage`

## NewUser Form
* `NewUserFormContainer` + `NewUserForm`
  * Route: `/#/signup`

## Users
* `UserShowContainer` + `UserShow`
* Route: `/#/users/:userId`
* Components: 
  * `BookshelfIndexContainer` + `BookshelfIndex`

## Bookshelves
* `BookshelfIndexContainer` + `BookshelfIndex`
  * Route: `/#/bookshelves`
  * Components:
    * `BookshelfIndexItem`
      * State: `users[:id]`, `bookshelves[:id]`, `books`

* `BookshelfShowContainer` + `BookshelfShow`
  * Route: `/#/bookshelves/:bookshelfId`
  * State: `bookshelves[:id]`, `users[:id]`, `books`

* `BookshelfFormContainer` + `BookshelfForm`
  * Route: `/#/bookshelves/new`

## Books
* `BookIndexContainer` + `BookIndex`
  * Route: `/#/books`
  * State: `books`
  * Components:
    * `BookIndexItem`

* `BookShowContainer` + `BookShow`
  * Route: `/#/books/:bookId`
  * Components:
    * `ReviewIndexContainer` + `ReviewIndex`
    * `ReviewFormContainer`

## BooksSearch
* `BookSearchIndexContainer` + `BookSearchIndex`
  * Route: `/#/`
  * State: `ui`
  * Components:
    * `BookSearchIndexItem`
    * State: none (made with separate ajax request)
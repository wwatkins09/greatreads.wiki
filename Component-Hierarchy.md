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
  * `BookshelvesListContainer` + `BookshelvesList`
  * Components:
    * `BookshelvesListItem`
  * `BookshelfFormContainer` + `BookshelfForm`

## Bookshelves

* `BookshelfShowContainer` + `BookshelfShow`
  * Route: `/#/bookshelves/:bookshelfId`
  * Components:
    * `BooksListContainer`, `BooksList`
    * Components:
      * `BooksListItem`

## Books
* `BookIndexContainer` + `BookIndex`
  * Route: `/#/books`
  * Components:
    * `BookIndexItem`

* `BookShowContainer` + `BookShow`
  * Route: `/#/books/:bookId`
  * Components:
    * `ReviewsListContainer` + `ReviewsList`
    * Components:
      * `ReviewsListItem`
    * `ReviewFormContainer`
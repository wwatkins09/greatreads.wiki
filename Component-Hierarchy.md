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
  * Route: `/#/bookshelf/:bookshelfId`
  * State: `bookshelves[:id]`, `users[:id]`, `books`

## Book Show Page
`BookShowContainer`
* `BookShow`
* `ReadStatus`

### ReviewContainer
* Review
  * `Comment` and `Like` buttons
  * `CommentsContainer`
    * `Comment`
# React Component Hierarchy

## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`
    * `FullScreenModalContainer` + `FullScreenModal`

## NavBar
* `NavBarContainer` + `NavBar`
  * Components:
    * `SearchBarContainer` + `SearchBar`
    * `SignInFormContainer` + `SignInForm`
    * `SignOutFormContainer` + `SignOutForm`

## Footer
* `FooterContainer + Footer`

All other components are rendered inside of `MainPage`

## NewUser Form
* `NewUserFormContainer` + `NewUserForm`
  * Route: `/#/`

## Users
* `UserShowContainer` + `UserShow`
* Route: `/#/`, `/#/users/:userId`
* Components: 
  * `BookshelvesIndexContainer` + `BookshelvesIndex`

## Bookshelves

* `BookshelfShowContainer` + `BookshelfShow`
  * Route: `/#/bookshelves/:bookshelfId`
  * Components:
    * `BookshelvesList`
    * `BookIndexContainer`, `BookIndex`
    * Components:
      * `BookIndexItem`

## Books
* `BookFullIndexContainer` + `BookFullIndex`
  * Route: `/#/books`
  * Components:
    * `BookFullIndexItem`

* `BookShowContainer` + `BookShow`
  * Route: `/#/books/:bookId`
  * Components:
    * `ReviewIndexContainer` + `ReviewIndex`
    * `ReviewModalContainer` + `ReviewModal`
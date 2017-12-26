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

## Bookshelf
`BookIndexContainer`
* `BookIndex`
  * `BookIndexItem`

## Book Show Page
`BookShowContainer`
* `BookShow`
* `ReadStatus`

### ReviewContainer
* Review
  * `Comment` and `Like` buttons
  * `CommentsContainer`
    * `Comment`
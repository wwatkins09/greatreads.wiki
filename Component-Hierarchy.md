# React Component Hierarchy

## Functional Component Hierarchy
* `NavBar`
* `MainPage`
* `Footer`

## NavBar
* `NavBar`
  * Components:
    * `SessionButtonsContainer` + `SessionButtons`
    * State: `session`

## Session Form
* `SessionFormContainer`
  * `SessionForm`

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
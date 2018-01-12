```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "vWoolf25",
        bookshelfIds: [23],
        reviewIds: []
      },
      2: {
        id: 2,
        username: "wFaulkner63",
        bookshelfIds: [27],
        reviewIds: [1]
      },
      3: {
        id: 3,
        username: "znHurston11",
        bookshelfIds: [32],
        reviewIds: [2, 3]
      }
    },
    bookshelves: {
      23: {
          id: 23,
          userId: 1,
          name: "My library",
          bookIds: [...],
          defaultShelf: false
          },
      27: {
          id: 27,
          userId: 2,
          name: "Want to Read",
          bookIds: [...],
          defaultShelf: true
          },
      32: {
          id: 32,
          userId: 3,
          name: "Books I've written"
          bookIds: [...],
          defaultShelf: false
          }
        },
    books: {
      54: {
          id: 54,
          title: "The Wasteland",
          year: 1922,
          description: "...",
          coverUrl: "...",
          review_ids: [...]
          },
      87: {
          id: 87,
          title: "Kafka on the Shore",
          year: 2002,
          description: "...",
          coverUrl: "...",
          review_ids: [...]
          },
      90: {
          id: 90,
          title: "Their Eyes Were Watching God",
          year: 1937,
          description: "..."
          coverUrl: "...",
          review_ids: [...]
          }
        },
    bookshelfOwnerships:
      1: {
         id: 1,
         bookshelfId: 23,
         bookId: 54
         }
        },
    reviews:
      16: {
          id: 16,
          userId: 1,
          bookId: 90,
          score: 5,
          body: "Loved it!"
      },
      24: {
          id: 24,
          userId: 2,
          bookId: 54,
          score: 1,
          body: "Hated it!"
      },
      55: {
          id: 55,
          authorId: 3,
          bookId: 87,
          score: 4,
          body: ""
      }
    },
  ui: {
    fullScreenModal: false,
    reviewModal: false,
    searchBar: false
  },
  errors: {
    bookshelf: [],
    bookshelfOwnership: []
    session: ["Incorrect username/password combination"],
    review: [],
    user: ["Invalid credentials"]
  },
  session: {
    currentUserId: 57
  }
}
```
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "vWoolf25",
        image_url: "..."
      },
      2: {
        id: 2,
        username: "wFaulkner63",
        image_url: "..."
      },
      3: {
        id: 3,
        username: "znHurston11",
        image_url: "..."
      }
    },
    bookshelves: {
      23: {
          id: 23,
          user_id: 1,
          name: "My library",
          book_ids: [...]
          },
      27: {
          id: 27,
          user_id: 2,
          name: "To read",
          book_ids: [...]
          },
      32: {
          id: 32,
          user_id: 3,
          name: "Books I've written"
          book_ids: [...]
          }
        },
    books: {
      54: {
          id: 54,
          bookshelf_id: 23,
          title: "The Wasteland",
          year: 1922,
          cover_url: "...",
          average_score: 4.9,
          review_ids: [...]
          },
      87: {
          id: 87,
          bookshelf_id: 27,
          title: "Kafka on the Shore",
          year: 2002,
          cover_url: "...",
          average_score: 3.5,
          review_ids: [...]
          },
      90: {
          id: 90,
          bookshelf_id: 32,
          title: "Their Eyes Were Watching God",
          year: 1937,
          cover_url: "...",
          average_score: 4.8,
          review_ids: [...]
          }
        },
    reviews:
      16: {
          id: 16,
          author_id: 1,
          book_id: 90,
          score: 5,
          body: "Loved it!",
          comment_ids: [...]
      },
      24: {
          id: 24,
          author_id: 2,
          book_id: 54,
          score: 1,
          body: "Hated it!",
          comment_ids: [...]
      },
      55: {
          id: 55,
          author_id: 3,
          book_id: 87,
          score: 4
          body: "Truly a great read.",
          comment_ids: [...]
      }
    },
    comments: {
      106: 
        id: 106,
        author_id: 2,
        review_id: 55,
        body: "I agree!"
      },
      367:
        id: 367,
        author_id: 1,
        review_id: 55,
        body: "I disagree"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
    commentForm: ["Comment body cannot be blank"]
  },
  session: {
    id: 57,
    username: "znHurston11"
  }
}
```
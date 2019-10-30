```javascript
{
  entities: {
    users: {
      2: {
        id: 2,
        username: "blue_macaw",
        imgUrl: "https://secure.gravatar.com/avatar/fbc264137f680c8c799262a4c7cbc356"
      },
      5: {
        id: 5,
        username: "blue_toucan",
        imgUrl: "https://secure.gravatar.com/avatar/fbc264137f680c8c799262a4c7cbc356"
      },
      7: {
        id: 7,
        username: "blue_toucan",
        imgUrl: "https://secure.gravatar.com/avatar/fbc264137f680c8c799262a4c7cbc356"
      }
    },
    boards: {
        1: {
            id: 1,
            title: "Pizza Party",
            imgUrl: null
        },
        2: {
            id: 2,
            title: "Dawn Treader plot",
            imgUrl: null
        }
    },
    lists: {
        1: {
            id: 1,
            title: "To Do"
        },
        2: {
            id: 2,
            title: "Doing"
        },
        3: {
            id: 3,
            title: "Done"
        }
    },
    cards: {
        1: {
            id: 1,
            title: "Renew mealpal plan",
            description: "Find a less stuffy room with a fireplace",
            dueDate: {10/30/2019 09:00}
        },
        2: {
            id: 2,
            title: "Finish homework",
            description: "Compose a sonnet for discussion",
            dueDate: {10/31/2019 13:00}
        },
        3: {
            id: 3,
            title: "Cancel cellphone plan",
            description: "Subscribe to Mint Mobile instead!",
            dueDate: {11/03/2019 09:00}
        },
        4: {
            id: 4,
            title: "Buy food",
            description: "Weekend shopping",
            dueDate: {11/11/2019 13:00}
        },
    },
    comments: {
      1: {
        id: 1,
        body: "comment 1",
        authorId: 2,
      },
      2: {
        id: 2,
        body: "comment 2",
        authorId: 2,
      },
      3: {
        id: 3,
        body: "comment 3",
        authorId: 2,
      }
    },
    boardMemberships: {
        1: {
            userId: 2,
            boardId: 1
        },
        2: {
            userId: 5,
            boardId: 2
        },
        3: {
            userId: 5,
            boardId: 1
        }
    },
    cardMemberships: {
        1: {
            userId: 5,
            cardId: 2
        },
        2: {
            userId: 5,
            cardId: 2
        },
        3: {
            userId: 7,
            cardId: 2
        },
        4: {
            userId: 7,
            cardId: 1
        },
        5: {
            userId: 2,
            cardId: 1
        }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    signup: ["Password must be at least six characters"],
    login: ["Incorrect username/password combination"],
    boardForm: ["Board title cannot be blank"],
    listForm: ["List title cannot be blank"],
    cardForm: ["Card title cannot be blank"]
  },
  session: { currentUserId: 11 }
}
```
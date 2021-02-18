```js
{
 entities: {
    users: {
      1: {
        id: 1,
        username: “zen”,
        email: "zen@zenterest.net"
      },
      2: {
        id: 2,
        username: “zenpainter”,
        email: "paintandpins@zenterest.net"
      }
    },
    pins: {
      8: {
        id: 8,
        title: “the goldfinch”,
        description: “carel fabritius, oil on canvas”,
        url: "https://upload.wikimedia.org/wikipedia/commons/6/64/Fabritius-vink.jpg",
        authorId: 1
      },
      22: {
        id: 22,
        title: “sunset at glacier national park”,
        description: "",
        url: "https://www.austinadventures.com/wp-content/uploads/2019/03/1-opt.jpg",
        authorId: 2
      },
    boards: {
      3: {
        id: 3,
        title: “dutch oil paintings”,
        description: “dutch golden age - early seventeenth century”,
        authorId: 1
      },
      8: {
        id: 8,
        title: “national parks”,
        description: "",
        authorId: 2
      }
    }
  },
  boardPins: {
    1: {
      id: 1,
      pinId: 7,
      boardId: 3
    },
    4: {
      id: 4,
      pinId: 2,
      boardId: 8
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: [“Incorrect username/password combination"],
    pinForm: ["Title/Image url cannot be blank"],
    boardForm: [“Board name cannot be blank”]
  },
  session: { currentUser: 25 }
}
```
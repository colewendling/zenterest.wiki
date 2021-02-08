```js
{
 entities: {
    users: {
      1: {
        id: 1,
        username: “zenpainter”,
        createdPins: [1, 8, 16],
        createdBoards: [11, 19],
        followers: [4, 3],
        followed: [1, 2, 8]
      },
      2: {
        id: 2,
        username: “zenenthusiast”,
        createdPins: [2, 15, 32, 91],
        createdBoards: [10],
        followers: [1],
        followed: [3, 9, 10, 12]
      }
    },
    pins: {
      8: {
        id: 8,
        title: “the goldfinch”,
        description: “carel fabritius, oil on canvas”,
        url: "https://upload.wikimedia.org/wikipedia/commons/6/64/Fabritius-vink.jpg",
        user_id: 1
      },
      22: {
        id: 22,
        title: “sunset at glacier national park”,
        description: "",
        url: "https://www.austinadventures.com/wp-content/uploads/2019/03/1-opt.jpg",
        user_id: 2
      },
    boards: {
      3: {
        id: 3,
        title: “dutch oil paintings”,
        description: “dutch golden age - early seventeenth century”,
        user_id: 1,
        pins: [4, 8, 9, 12]
      },
      8: {
        id: 8,
        title: “national parks”,
        description: "",
        user_id: 2,
        pins: [2, 6, 20, 26]
      }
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
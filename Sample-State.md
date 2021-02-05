```js
{
 entities: {
    users: {
      1: {
        id: 1,
        username: “zenpainter”,
        followedBoardsIds: [4, 3],
        followedUserIds: [1, 2, 8]
      },
      2: {
        id: 2,
        username: “zenenthusiast”
        followedBoardsIds: [1],
        followedUserIds: [3, 9, 10, 12]
      }
    },
    pins: {
      8: {
        id: 8,
        title: “the goldfinch”,
        description: “c.1654, carel fabritius, oil on canvas”,
        imgUrl: "https://upload.wikimedia.org/wikipedia/commons/6/64/Fabritius-vink.jpg",
        creatorId: 1
      },
      22: {
        id: 22,
        title: “sunset at glacier national park”,
        description: "",
        imgUrl: "https://www.austinadventures.com/wp-content/uploads/2019/03/1-opt.jpg",
        creatorId: 2
      },
    boards: {
      3: {
        id: 3,
        title: “dutch oil paintings”,
        description: “dutch golden age, 1568 to 1648”,
        creatorId: 1,
        boardPinIds: [4, 8, 9, 12]
      },
      8: {
        id: 8,
        title: “national parks”,
        description: "",
        creatorId: 2,
        boardPinIds: [2, 6, 20, 26]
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
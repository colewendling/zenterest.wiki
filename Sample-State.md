```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: “zenpainter”,
        createdBoardIds: [2, 3],
        createdPinIds: [3, 6, 8, 9, 11],
        followedBoardsIds: [3, 25],
        followedUserIds: [11, 20, 26]
      },
      2: {
        id: 2,
        username: “zenenthusiast”,
        createdBoardIds: [7, 8, 10],
        createdPinIds: [5, 28, 30],
        followedBoardsIds: [3, 9],
        followedUserIds: [1, 10, 21, 40],
      }
    },
    pins: {
      8: {
        id: 8,
        title: “the goldfinch”,
        description: “c.1654, carel fabritius, oil on canvas”,
        creatorId: 1
      },
      22: {
        id: 22,
        title: “sunset at glacier national park”,
        description: "",
        creatorId: 2
      },
    boards: {
      3: {
        id: 3,
        title: “dutch oil paintings”,
        description: “dutch golden age - 1568–1648”,
        creatorId: 1,
        boardPinIds: [6, 8, 9, 11]
      },
      8: {
        id: 8,
        title: “national parks”,
        description: "",
        creatorId: 2,
        boardPinIds: [3, 5, 28, 40]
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
  session: {
    currentUser: 25
  }
}
```
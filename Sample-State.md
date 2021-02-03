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
        title: “The Goldfinch”,
        description: “c.1654, Carel Fabritius, Oil on Canvas”,
        creatorId: 1
      },
      22: {
        id: 22,
        title: “Sunset at Glacier National Park”,
        description: "",
        creatorId: 2
      },
    boards: {
      3: {
        id: 3,
        title: “Dutch Oil Paintings”,
        description: “Dutch Golden Age - 1568–1648”,
        creatorId: 1,
        boardPinIds: [6, 8, 9, 11]
      },
      8: {
        id: 8,
        title: “National Parks”,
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
    pinForm: ["Title cannont be blank", "Image url cannot be blank”],
    boardForm: [“Board name cannot be blank”]
  },
  session: {
    currentUser: 25
  }
}
```
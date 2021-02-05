* **`/`**
  + `SessionForm` - user is loggedout
  + `PinIndex` - user is loggedin
    + `PinItems`

* **`/login`**
  + `SessionForm`

* **`/signup`**
  + `SessionForm`

* **`/users/:userId`**
  + `Profile`

* **`BoardIndex`**
  + `BoardIndexItems`

* **`/users/:userId/boards`**
  + `BoardIndex`
    + `BoardIndexItems`

* **`/board/:boardId`**
  + `BoardShow`

* **`/board/new`**
  + `BoardForm`

* **`/pin/:pinId`**
  + `PinShow`

* **`/pin/new`**
  + `PinForm`  
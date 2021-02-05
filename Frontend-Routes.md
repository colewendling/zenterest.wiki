* **`/`**
  + `SessionForm` - user is loggedout
  + `PinIndex` - user is loggedin
    + `PinItems`

* **`/login`**
  + `SessionForm`

* **`/signup`**
  + `SessionForm`

* **`/users/:userId`** (User Profile)
  + `BoardIndex`
    + `BoardIndexItems`

* **`/users/:userId/boards`**
  + `BoardIndex`
    + `BoardIndexItems`

* **`/boards/:boardId`**
  + `BoardShow`

* **`/boards/new`**
  + `BoardForm`

* **`/pins/:pinId`**
  + `PinShow`

* **`/pins/new`**
  + `PinForm`  
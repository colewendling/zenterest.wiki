+ `/`
+   `PinIndex` - user is loggedin
+       `PinItems`
+   `SessionForm` - user is loggedout

+ `/login`
+   `SessionForm`

+ `/signup`
+   `SessionForm`

+ `/users/:userId`
+   `Profile`
+   `BoardIndex`
+       `BoardIndexItems`

+ `/users/:userId/boards`
+   `BoardIndex`
+       `BoardIndexItems`

+ `/users/:userId/:boardId`
+   `PinIndex`
+       `PinIndexItems`

+ `/board/:boardId`
+   `BoardShow`

+ `/board/new`
+   `BoardForm`

+ `/users/:userId/pins`
+   `PinIndex`
+       `PinIndexItems`

+ `/pin/:pinId`
+   `PinShow`

+ `/pin/new`
+   `PinForm`
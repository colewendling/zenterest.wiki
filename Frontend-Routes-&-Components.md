#### Components:

* `Root`
  + `App`
  + `NavBar`
  + `Main Component`

#### Routes:

* `/` - (`Home page`, `Sign In`, `Sign Up`, `Feed`)
  + `Landing Page`
  + `SessionForm`

* `/users/:user_id`
  + `Profile`
  + `BoardIndex`
      + `BoardIndexItems`
  + `EditBoardForm`

* `/users/:user_id/:board_id`
  + `PinIndex`
      + `PinIndexItems`

* `/users/:user_id/pins`
  + `PinIndex`
      + `PinIndexItems`

* `/pin/pin_id`
  + `PinShow`

* `/pins-new`
  + `PinForm`  

* `/settings`
  + `EditProfileForm`  

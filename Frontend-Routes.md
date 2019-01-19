## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/business/:businessId`
  + `ReviewIndex`
    + `ReviewIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `ReviewIndex`
    + `ReviewIndexItem`
+ `/review/new`
  + `ReviewForm`
+ `/reviews/:reviewId/edit`
  + `ReviewForm`
* `GET /logout`
* `GET /authentication_check`
* `GET /auth/github`
* `GET /users/:userID` get all available user info and polls created by user. Requires Authentication.
* `GET /polls/:pollID` get specified poll results.
* `DELETE /polls/:pollID` delete poll if it belongs to user.
* `POST /polls/:pollID/vote`
* `POST /polls` create a new poll
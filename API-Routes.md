* `GET /auth/github`
* `GET /auth/github/callback`
* `GET /api/logout`
* `GET /api/authentication_check`
* `GET /api/current_user`
* `GET /api/users/:userID` get all available user info and polls created by user. Requires Authentication.
* `GET /api/users/:userID/polls` get all polls for the specified user.
* `GET /api/polls` get all polls
* `GET /api/polls/:pollID` get poll results.
* `DELETE /api/polls/:pollID` delete poll if it belongs to user.
* `POST /api/polls/:pollID/vote`
* `POST /api/polls` create a new poll

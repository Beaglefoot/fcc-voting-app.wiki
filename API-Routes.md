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
* `POST /api/polls/:pollID/vote` body must have the following format: `{"name":"<poll_option_name>"}` and be JSON
* `POST /api/polls` create a new poll. Request body must be json and conform to [the schema](https://github.com/Beaglefoot/fcc-voting-app/blob/master/server/src/models/Poll.ts).
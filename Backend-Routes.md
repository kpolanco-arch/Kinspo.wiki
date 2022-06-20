## HTML
* `GET / StaticPagesController#root`

## Boards
* GET /api/boards/:id - show board
* POST /api/boards - create new board
* PATCH /api/boards/:id - edit a board
* DELETE /api/boards/:id - delete a board

## Pins
* GET /api/pins/:id -s how pin
* POST  /api/pins - create new pin
* PATCH api/pins/:id - edit pin
* DELETE api/pins/:id - delete pin

## Session
* POST /api/session - login
* DELETE /api/session - logout

## Users
* GET /api/users/:id - Shows user profile
* POST /api/users - Sign up new profile 
* PATCH /api/users/:id - Edit profile 

## Follows
* POST /api/users/:id/follows - follow user
* DELETE /api/follow/:id - unfollow user

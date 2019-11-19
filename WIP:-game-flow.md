* User clicks on “create a game“ (becomes a host)
  * Request: POST `/game`
  * Response: `{ gameId: 243523463624, playerId: 6897689769876 }`
  * Add both ids to local storage
  * Redirect to game lobby (share url is displayed)

* Player opens the link
  * On page load, add player (if no player id in storage)
  * Request: POST `/room/243523463624/player`
  * Response: `{ gameId: 243523463624, playerId: 123123123123 }`
  * Add both ids to local storage
  * Open socket connection

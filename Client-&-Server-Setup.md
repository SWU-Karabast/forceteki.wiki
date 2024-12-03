You will need to clone the repo here as well as the client repo which can be found [here](https://github.com/SWU-Karabast/forceteki-client)

### Preparing the server

A `.env` file should be created in the project root with the following contents

```
GAME_NODE_HOST="localhost"
GAME_NODE_NAME="test1"
GAME_NODE_SOCKET_IO_PORT="9500"
ENVIRONMENT="development"
SECRET="verysecret"
```

The following instructions will install the required dependencies, download card data, and build the compiled javascript to run the server. The last command starts the game server node. If done successfully the console should inform you that the server is running on port 9500.

```
npm install
npm run get-cards
npm run build
node ./build/server/gamenode
```

### Preparing the client

All that is needed to start the client is to run the following 2 commands
```
npm install
npm run dev
```

## Playing the game

For the current alpha build you can open two tabs. In one tab you will navigate to [http://localhost:3000/GameBoard](http://localhost:3000/GameBoard). This will put you in the player's spot currently set to the Darth Vader Starter Deck.

In the other tab navigate to [http://localhost:3000/GameBoard?player=ThisIsTheWay](http://localhost:3000/GameBoard?player=ThisIsTheWay). This will load up the perspective of the Luke Skywalker deck. 

### Loading other cards

The default decks live in a json file at `/server/gamenode/defaultGame.json`. You can add or replace a deck card by pasting in its data from the card json in `test/json/Card`. We currently don't have any deck validation so I would recommend putting a higher count on the card to ensure that you draw it early in order to test it. 
You will need to clone two repos for a full local dev test setup:

- forceteki repo (where this wiki is found)
- the forceteki-client repo which can be found [here](https://github.com/SWU-Karabast/forceteki-client)

### Preparing the server (forceteki repo)

The following instructions will install the required dependencies, download card data, and build the compiled javascript to run the server. The current run command includes creating local environment variables and creating all of the necessary test files. If done successfully the console should inform you that the server is running on port 9500.

```
npm install
npm run get-cards
npm run dev
```

### Preparing the client (forceteki-client repo)

All that is needed to start the client is to run the following 2 commands
```
npm install
npm run dev
```

## Playing the game

Once both the server and client processes are running (the `run dev` commands above), navigate to `http://localhost:3000` in a browser. After a brief loading period you'll see the karabast main screen.

### Shared auth secret
To use the test accounts for loading predefined game setups, add a `NEXT_AUTH_SECRET` variable to the .env files of both the client and the server. The value can be anything, but it must be identical in both.

### Testing with custom lobbies
The current flow for creating a game largely follows the normal game flow you would expect. After loading the site, you can create a game from the create game form on the home screen or queue for a lobby game (login is not required). To play as a second user, open an incognito tab or equivalent and queue / join the existing lobyb.

### Test mode for predefined game setups (preferred)
There is an option to set up custom game scenarios using json files which can be loaded to jump directly to a desired game state. This is the most useful way to work if you need to test a specific scenario (very common). In `test/gameSetups` there is a defaultTemplate json file that shows the options available for setting up a game. New setups can be created in this directly and will be loaded into the build folder when starting the server with `npm run dev`

To start one of these games:
1. Log in as the test user Order66 (in the Login tab) and the Test section will become available in the middle column of the home page
2. Clicking the button with the name of the desired setup will immediately start the game
3. The game can be joined as ThisIsTheWay by logging in as that user in a private browsing tab, then open the Test section and click "Join test game"
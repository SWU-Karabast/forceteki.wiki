To test logins with Discord and Google, some steps need to be taken to set up a local instance of Amazon DynamoDB. If you haven't already, ask one of the lead developers/admins for access to AWS to receive the secret keys mentioned in step 6. Without these keys, you won't be able to log in with Discord or Google.

1. Download and install [Docker](https://www.docker.com/). Since we use a docker container for the DynamoDB we require Docker.
2. once you setup docker open a terminal and check if these commands work
```bash
docker --version
docker compose version
```
3. Using the terminal or your IDE move to the forceteki project root and run one of the following two commands (one should work depending on the version of docker)
```bash
docker compose up -d
```
or
```bask
docker-compose up -d
```

4. After running the commands, a DynamoDB instance should be created.
5. To ensure it works, run the below command. If you receive "command not found": use "npm install ts-node".
```bash
ts-node test/server/database/testLocalDBConnection.ts
```
6. In the [Forceteki-client](https://github.com/SWU-Karabast/forceteki-client) add these ENV variables
```ts
DISCORD_CLIENT_ID="xxxx-xxxxx-xxxx-xxxx"
DISCORD_CLIENT_SECRET="xxxx-xxxxx-xxxx-xxxx"
GOOGLE_CLIENT_ID="xxxx-xxxxx-xxxx-xxxx"
GOOGLE_CLIENT_SECRET="xxxx-xxxxx-xxxx-xxxx"
NEXTAUTH_SECRET="same_secret_as_backend"
```
7. In the Forceteki server side add these ENV variables. Keep in mind that both NEXTAUTH_SECRET in the FE and BE need to be the same!
```ts
USE_LOCAL_DYNAMODB="true"
NEXTAUTH_SECRET="same_secret_as_frontend"
```
After doing all these steps you should be able to login with either discord or google.

**IMPORTANT:** When you're done testing, change `USE_LOCAL_DYNAMODB` back to `"false"`. If it is enabled, the dev server won't run without docker turned on.

Additional note. To view the database locally I recommend using [NoSQLWorkBench](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/workbench.html) since its amazons own tool and works out of the box with DynamoDB.
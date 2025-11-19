Note: _Keep in mind for the S3 to work we need the dynamoDB setup locally aswell which can be found in [[Local database setup]]_

Hello everyone! To initialize a local S3 adobe/s3mock container you first need the following requirements:

- Docker installed
- AWS CLI installed (optional)

All the steps in step 1 need to be done in the [client project](https://github.com/SWU-Karabast/forceteki-client)

### Step 1 initializing the Adobe/S3Mock

First we need to setup the env variable for a local setup the following should work and need to be set:
```
USE_LOCAL_S3="true"
```


To begin the adobe/s3Mock you then run the following command
```shell
docker compose up -d # The -d here is optional so it runs in the background if you want to shut it down later on run docker compose down
```
this should start up the docker container and persist any files uploaded. 

To see whether the container works or is available you can use the following commands via the AWS CLI (needs to be installed)
```shell
# list buckets
aws --endpoint-url=http://localhost:9090 s3 ls
# you should see yyy-mm-dd hh:mm:ss karabast-customization

# list objects
aws --endpoint-url=http://localhost:9090 s3 ls s3://karabast-customization/
# in the beginning this command should display nothing since we don't have anything populated.
```

Congrats! If you made it this far you can safely run and upload new images to the S3 Mock container via the ModPage ( a local instance of DynamoDB is required). If you want to populate with cosmetics from the S3 follow the next steps.

### Step 2 Seeding the dynamoDB and S3 mock container with cosmetics data:
These steps are run in the [backend repository](https://github.com/SWU-Karabast/forceteki).
The needed env variable for this to successfully run is 
```
USE_LOCAL_DYNAMODB="true"
AWS_ACCESS_KEY_ID=<ask an admin for details>
AWS_SECRET_ACCESS_KEY=<ask an admin for details>
```
and a **local instance of the DynamoDB**.

We first run the script from the root folder of the project:

```shell
ts-node scripts/syncS3.ts
```
This will populate the S3 mock container with data from our production container.

Afterwards there is a script in **scripts/seed-dynamo.ts** with which we can save all the image paths and types into the local DynamoDB. We run it in the root folder with:
```shell
ts-node scripts/seed-dynamo.ts
```
this should now populate the dynamoDB with the correct urls. Afterwards all cardbacks, backgrounds, playmats should be available in the preferences tab.

To add a administrator locally you need to edit **scripts/seedAdmin.ts**.ts and change the value of myUserId to that of the administrator you wish to set. This script will create only 1 admin.
```
const myUserId = 'None'; // e.g. 'ID of your local administrator'
``` 

after you set the admin ID you can run the script using:
```
ts-node scripts/seedAdmin.ts
```
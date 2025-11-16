Note: _Keep in mind for the S3 to work we need the dynamoDB setup locally aswell which can be found in [[Local database setup]]_

Hello everyone! To initialize a local S3 adobe/s3mock container you first need the following requirements:

- Docker installed
- AWS CLI installed (optional)

All the following steps need to be done in the [client project](https://github.com/SWU-Karabast/forceteki-client)

### Step 1 initializing the Adobe/S3Mock

First we need to setup the env variables for a local setup the following should work and need to be set:
```
USE_LOCAL_S3="true"
LOCAL_S3_ENDPOINT="http://localhost:9090"
LOCAL_S3_ACCESS_KEY="accessKey1"
LOCAL_S3_SECRET_KEY="verySecretKey1"
```


To begin the adobe/s3Mock you then run the following command
```shell
docker compose up -d
```
this should start up the docker container and persist any files uploaded. 

To see whether the container works or is available you can use the following commands via the AWS CLI (needs to be installed)
```shell
# list buckets
aws --endpoint-url=http://localhost:9090 s3 ls

# list objects
aws --endpoint-url=http://localhost:9090 s3 ls s3://karabast-customization/
```

Congrats! If you made it this far you can safely run and upload new images to the S3 Mock container via the ModPage. If you want to populate with cosmetics from the S3 follow the following steps.

### Step 2 data & images
We move all of the images that can be found on the production S3 into the folder images-scripts/images/ the structure should be:
```
images-scripts/images/backgrounds
images-scripts/images/cardbacks
images-scripts/images/playmats
```
We then run the upload-local-s3.ts script found in images-scripts/upload-local-s3.ts 
```
ts-node images-scripts/upload-local-s3.ts
```
This will populate our local docker S3Mock container with the data.

### Step 3 Seeding the dynamoDB with card urls:
These steps are run in the [backend repository](https://github.com/SWU-Karabast/forceteki).
The needed env variable for this to successfully run is 
```
USE_LOCAL_DYNAMODB="true"
```
and a local instance of the DynamoDB.

Afterwards there is a script in scripts/seed-dynamo.ts with which we can see the dynamoDB with all the image paths and types. Since it is a TS script we need to run it in the root folder as:
```shell
ts-node scripts/seed-dynamo.ts
```
this should now populate the dynamoDB with the correct urls. 
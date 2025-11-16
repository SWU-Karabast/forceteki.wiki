Hello everyone! To initialize a local S3 adobe/s3mock container you first need the following requirements:

- Docker installed
- AWS CLI installed (optional)

All the following steps need to be done in the [client project](https://github.com/SWU-Karabast/forceteki-client)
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

Keep in mind for the S3 to work correctly we need the dynamoDB setup locally aswell which can be found in [[Local database setup]]
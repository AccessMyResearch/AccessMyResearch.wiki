# Uploading files to S3

Steps go:
1. Create s3 bucket
2. Add credentials to the server
3. Create endpoint to get signed urls
4. Use endpoint in frontend to upload document with metadata
***

## Generate presigned url
```nodejs
require('dotenv').load();
require('dotenv').config();
var AWS = require('aws-sdk');
var credentials = {
    accessKeyId: process.env.S3_ACCESS_KEY,
    secretAccessKey : process.env.S3_SECRET_KEY
};
AWS.config.update({credentials: credentials, region: 'eu-west-2'});
var s3 = new AWS.S3();

var presignedGETURL = s3.getSignedUrl('getObject', {
    Bucket: 'presignedurldemo',
    Key: 'image.jpg', //filename
    Expires: 100 //time to expire in seconds
});```
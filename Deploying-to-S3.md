# Hosting VUE applications on AWS S3

## Step 1: Create & Build SPA

Using VUE CLI, it is easy to create and build new SPA. Execute the below commands to create & build VUE application.

```bash
npm build --prod
```

A new folder called dist will be created containing bundled files, will be used later.

## Step 2: Configure AWS S3

In order to host an application, you need to Sign up or Login to the AWS S3 Management Console

After you have signed in, go to S3

Create an S3 Bucket

S3 is where you’ll be storing your static site files - html, css, js, images, etc. S3 requires you to create a bucket, which acts like a directory for storing your static files.

1. Creating the S3 bucket

Enter the Unique Bucket name which is unique identifier in the S3 service on the configuration popup window. More information about custom domain and S3 can be found on AWS docs.

Go to “Permissions” and you will see the Public Access settings for your bucket. Currently both “Block new public bucket policies” and “Block public and cross-account access if bucket has public policies” are set to true. We have to change them to false, otherwise it will block us to apply the so called “public” policies.

Click on create button when you are ready - it will take you to list of buckets created page, click on your newly created bucket.

2. Go to bucket properties & select Static Website Hosting option to enable bucket policy.

Fill index.html for both Index and Error pages and click “Save” - this helps in serving index.html by default.

Use this bucket policy that allows everyone to read the files in the bucket.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::amr-test-deployment/*"
        }
    ]
}
```

## Step 3: Deploying The Build

Go to newly created bucket and select all the files to be uploaded

When the files are successfully uploaded, you will be able to see your application by navigating to the following URL (change the name and zone with yours):

YOUR-BUCKET-NAME.s3-website-YOUR-BUCKET-ZONE.amazonaws.com

## Step 4: Configure CloudFront

To setup the distribution, Go to the CloudFront from Services, click on Create Distribution and select Get Started for Web.

In Origin Domain Name, paste the "endpoint" previously created in S3 (You can choose it from dropdown).

Select yes for Compress Objects Automatically.

Click on Create Distribution.

Now, you should successfully see your application if you open the distribution link in the browser.

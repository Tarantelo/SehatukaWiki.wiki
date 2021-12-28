## Introduction
The goal of this document is to describe how we have implemented the image uploads feature utilizing AWS S3 as a storage service.

## Bucket storage
Modern systems prefer using bucket storage to store blob data over storing them on the database for obvious scalability reasons. We have used a normal private bucket on AWS S3 so no one have access to the data on this bucket but the back-end server (the rails server specifically).

## Upload
Uploading files is being done using a secure upload intent returned to the front end when requested, this means no one can have access or upload files from outside the app. Moreover, the upload intent is expired if not used. This code here shows how the intent is being generated:
```
s3 = Aws::S3::Resource.new
file_name = SecureRandom.uuid
key = "uploads/#{file_name}"
obj = s3.bucket(ENV['S3_BUCKET_NAME']).object(key)
url = URI.parse(obj.presigned_url(:put, expires_in: 1800))
render json: { url: url, key: file_name }
```

## Reading/downloading
When the file is requested from the back-end server, it generates a signed URL to read the requested file, this URL will expire after some time, so it is not possible to have a direct access link to any image or file. This code here shows how the URL is being generated
```
file_key = "uploads/#{key}"
Aws::S3::Object.new(bucket_name: ENV['S3_BUCKET_NAME'], key: file_key).presigned_url(:get)
```


## Introduction
The goal of this document is to describe how we have implemented the image uploads feature utilizing AWS S3 as a storage service.

## Bucket storage
Modern systems prefer using bucket storage to store blob data over storing them on the database for obvious scalability reasons. We have used a normal private bucket on AWS S3 so no one have access to the data on this bucket but the back-end server (the rails server specifically).

## Database records
We created a new table on the api to hold information about the uploaded files, the table structure is as follows

```
  create_table "uploads", force: :cascade do |t|
    t.string "resource_id", null: false
    t.string "key", null: false
    t.datetime "created_at", precision: 6, null: false
    t.datetime "updated_at", precision: 6, null: false
    t.index ["resource_id"], name: "index_uploads_on_resource_id"
  end
```
The `resource_id` column holds a reference to the id of the resource that the file is being attached to.

The `key` column holds the name of the file on the storage service.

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

After the intent is used by the front end client to upload the file, the client then makes a POST request to the create upload endpoint available at `/v2/uploads`. In this endpoint the client supplies the `key` (file name) and the `resource_id` (resource that the file is attached to) and then a record is created on the database with this info along with timestamp information about the creation date.

## Reading/downloading
When the file is requested from the back-end server, it generates a signed URL to read the requested file, this URL will expire after some time, so it is not possible to have a direct access link to any image or file. This code here shows how the URL is being generated
```
file_key = "uploads/#{key}"
Aws::S3::Object.new(bucket_name: ENV['S3_BUCKET_NAME'], key: file_key).presigned_url(:get)
```

To get the file `key` and generate the presigned url we query the database for all the files that are attached to the resource that the client is requesting the files for.
The client requests the files attached to certain resource by making a GET request to the following endpoint `/v2/uploads` and supplying a `resource_id` in the request param.


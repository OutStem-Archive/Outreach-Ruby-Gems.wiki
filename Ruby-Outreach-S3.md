# Ruby Outreach S3
## Instance Methods (class OutreachUploadS3)

### initialize(key, secretKey, region, bucketName)
Initializes S3 client.

Params:
 + key (String): Name of the key used to access AWS
 + secretKey (String): Name of the secret key used to access AWS
 + region (String): Name of the region of the bucket
 + bucketName (String): Name of the S3 bucket.

Raises error if any of the parameters are empty.

### uploadFile(path, key)
Uploads a file.

Params:
 + path (String): path to the file that needs to be uploaded
 + key (String): name of the object to upload

### getItemInRam(item_name)
Retrieves an item from S3 and return it in memory.

Params:
 + item_name (String): The key representing the item in the bucket

Raises an error if `item_name` is empty or nil.

Returns S3Object if it exists, if not then nil.

### getItemOnDisk(item_name, file_path)
Retrieve an item from S3 and return it on disk.

Params:
 + item_name (String): The key representing the item in the bucket
 + file_path (String) : The file path where the item would go

Raises an error if `item_name` is empty or nil.

Returns S3Object if it exists, if not then nil.

### deleteFile(key)
Deletes the S3Object

Params: 
 + key (String): name of the object to delete

Returns true if it was able to delete the object.

### clearBucket()
Deletes the content of the entire bucket.





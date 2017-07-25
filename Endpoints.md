# Endpoints

**1. Create Bucket** [ POST -> /api/v1/bucket/create ]

Request # application/json
```
{
    "bucket_name": "my bucket name"
}
```

Response #
```
{
    "code": 200,
    "message": "success",
    "data": {
         "bucket_name": "my bucket name"
    }
}
```
or
```
{
    "code": 201,
    "message": "failed"
}
```

**2. List Buckets** [ GET -> /api/v1/bucket/list ]


**3. Remove Bucket** [ DELETE -> /api/v1/bucket/remove ]


**4. Check Bucket** [ GET -> /api/v1/bucket/check/{bucket-name} ]


**5. Create Object** [ POST -> /api/v1/object/create ]

Request # File as multipart data

Response #
```
{
    "code": 200,
    "message": "success",
    "data": {
         "file_name": "my file name",
         "file_url": "my file url"
    }
}
```
or
```
{
    "code": 201,
    "message": "failed"
}
```

**6. List Objects** [ GET -> /api/v1/object/list ]


**7. Remove Object** [ DELETE -> /api/v1/object/remove ]


**8. Stats Object** [ GET -> /api/v1/object/stats/{object-name} ]


**9. List Incomplete upload objects** [ GET -> /api/v1/object/list/incomplete ]


**10. Remove Incomplete upload objects** [ DELETE -> /api/v1/object/remove/incomplete ]


**11. Get object** [ GET -> /api/v1/object/{object-name} ]


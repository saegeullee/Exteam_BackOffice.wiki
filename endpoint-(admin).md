# Admin

- [Get Admin List](#Get-Admin-List)
- [Create Single Admin](#Create-Single-Admin)
- [Delete Single Admin](#Delete-Single-Admin)

## Get Admin List

모든 관리자 목록 GET

|    Title    |               Get Admin List              |
|-------------|-------------------------------------------|
| Method      | GET                                       |
| URL         | /                                         |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **None**                                  |
| Data Params | **None**                                  |

`success response 200: ok`

```json
{
    "admins": [
        {
            "__v": 0,
            "_id": "5de73053dce41119eb84e147",
            "createdAt": "2019-12-04T04:04:35.462Z",
            "email": "john@class101.net",
            "name": "존",
            "updatedAt": "2019-12-04T04:04:35.462Z"
        },
        {
            "__v": 0,
            "_id": "5de73084dce41119eb84e148",
            "createdAt": "2019-12-04T04:05:24.290Z",
            "email": "alex@class101.net",
            "name": "알렉스",
            "updatedAt": "2019-12-04T04:05:24.290Z"
        }
    ],
    "message": "success"
}
```

## Create Single Admin

새로운 관리자 1명 추가

|    Title    |            Create Single Admin            |
|-------------|-------------------------------------------|
| Method      | POST                                      |
| URL         | /                                         |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **None**                                  |
| Data Params | **Required**: `email=[string]`, `name=[string]`|

`success response 200: ok`

```json
{
    "created": {
        "__v": 0,
        "_id": "5e0ad165eef8ff77897072c4",
        "createdAt": "2019-12-31T04:41:09.302Z",
        "email": "testing@test.com",
        "name": "test",
        "updatedAt": "2019-12-31T04:41:09.302Z"
    },
    "message": "success"
}
```

`error response 400: Bad Request`

```json
{
    "message": "Check Email and Name",
    "status": "error"
}
```

`error response 409: Conflict`

```json
{
    "message": "Admin already exists",
    "status": "error"
}
```

## Delete Single Admin

특정 관리자 삭제

|    Title    |            Delete Single Admin            |
|-------------|-------------------------------------------|
| Method      | DELETE                                    |
| URL         | /:adminId                                 |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **Required**: `adminId=[objectId]`        |
| Data Params | **None**                                  |

`success response 200: ok`

```json
{
    "deleted": {
        "__v": 0,
        "_id": "5e0ad165eef8ff77897072c4",
        "createdAt": "2019-12-31T04:41:09.302Z",
        "email": "testing@test.com",
        "name": "test",
        "updatedAt": "2019-12-31T04:41:09.302Z"
    },
    "message": "success"
}
```
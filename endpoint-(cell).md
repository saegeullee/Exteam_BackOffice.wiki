# Cell

- [Get Cell List](#Get-Cell-List)
- [Create Single Cell](#Create-Single-Cell)
- [Update Single Cell](#Update-Single-Cell)
- [Delete Single Cell](#Delete-Single-Cell)

## Get Cell List

모든 셀 목록 GET

|    Title    |               Get Cell List               |
|-------------|-------------------------------------------|
| Method      | GET                                       |
| URL         | /                                         |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **None**                                  |
| Data Params | **None**                                  |

`success response 200: ok`

```json
[
    {
        "_id": "5ddf867d0d6a5b382940aab0",
        "name": "글로벌 TF"
    },
    {
        "_id": "5ddf867d0d6a5b382940aab1",
        "name": "브랜드 셀"
    },
    {
        "_id": "5ddf867d0d6a5b382940aab6",
        "name": "콘텐츠 셀"
    }
]
```

## Create Single Cell

새로운 셀 1개 추가

|    Title    |              Create Single Cell           |
|-------------|-------------------------------------------|
| Method      | POST                                      |
| URL         | /                                         |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **None**                                  |
| Data Params | **Required**: `name=[string]`             |

`success response 200: ok`

```json
{
    "message": "success",
    "newCell": {
        "__v": 0,
        "_id": "5e0accedeef8ff77897072c0",
        "name": "new cell"
    }
}
```

`error response 400: Bad Request`

```json
{
    "message": "Check cell name",
    "status": "error"
}
```

`error response 409: Conflict`

```json
{
    "message": "Cell already exists",
    "status": "error"
}
```

## Update Single Cell

특정 셀 업데이트

|    Title    |              Update Single Cell           |
|-------------|-------------------------------------------|
| Method      | POST                                      |
| URL         | /:cellId                                  |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **Required**: `cellId=[string]`           |
| Data Params | **Required**: `name=[string]`             |

`success response 200: ok`

```json
{
    "message": "success",
    "updated": [
        {
            "__v": 0,
            "_id": "5e0accedeef8ff77897072c0",
            "name": "new cell"
        }
    ]
}
```

`error resonse 400: Bad Request`

```json
{
    "message": "Wrong cell name",
    "status": "error"
}
```

## Delete Single Cell

특정 셀 삭제

|    Title    |              Delete Single Cell           |
|-------------|-------------------------------------------|
| Method      | Delete                                    |
| URL         | /:cellId                                  |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **Required**: `cellId=[string]`           |
| Data Params | **Required**: `name=[string]`             |

`success response 200: ok`

```json
{
    "deleted": {
        "_id": "5e0accedeef8ff77897072c0",
        "name": "new cell"
    },
    "message": "success"
}
```

`error response 400: Bad Request`

```json

    "message": "Cell does not exist",
    "status": "error"
}
```
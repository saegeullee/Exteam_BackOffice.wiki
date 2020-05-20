# ItemType

- [Get ItemType List](#Get-ItemType-List)
- [Create Single ItemType](#Create-Single-ItemType)
- [Update Single ItemType](#Update-Single-ItemType)
- [Delete Single ItemType](#Delete-Single-ItemType)

## Get ItemType List

비품 종류 목록 GET

|    Title    |              Get itemType List            |
|-------------|-------------------------------------------|
| Method      | GET                                       |
| URL         | /                                         |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **None**                                  |
| Data Params | **None**                                  |

`success response 200: ok`

```json
{
    "itemTypes": [
        {
            "_id": "5e0ad3d2eef8ff77897072c7",
            "itemModels": [
                {
                    "_id": "5e0ad3d2eef8ff77897072c6",
                    "name": "MacBook Pro A1990"
                }
            ],
            "itemType": "맥북"
        },
        {
            "_id": "5e0ad3d3eef8ff77897072fb",
            "itemModels": [
                {
                    "_id": "5e0ad3d3eef8ff77897072fa",
                    "name": "AOC Q27P1"
                }
            ],
            "itemType": "모니터"
        },
        {
            "_id": "5e0ad3d2eef8ff77897072d5",
            "itemModels": [
                {
                    "_id": "5e0ad3d2eef8ff77897072d4",
                    "name": "IMAC A2115"
                }
            ],
            "itemType": "아이맥"
        }
    ],
    "status": "success"
}
```

`error 404: Not Found`

```json
{
    "message": "No ItemTypes in DB",
    "status": "FAIL"
}
```

## Create Single ItemType

새로운 비품 종류 및 모델명 추가

|    Title    |           Create Single ItemType          |
|-------------|-------------------------------------------|
| Method      | POST                                      |
| URL         | /                                         |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **None**                                  |
| Data Params | **Required**: `itemType=[string]`, `itemModel=[string]`|

`success response 200: ok`

```json
{
    "created": {
        "__v": 0,
        "_id": "5e0ad8aaeef8ff7789707323",
        "isDeleted": false,
        "models": [
            {
                "_id": "5e0ad8aaeef8ff7789707322",
                "name": "test model"
            }
        ],
        "name": "test type"
    },
    "status": "success"
}
```

`error response 400: Bad Request`

```json
{
    "message": "Check Request Body",
    "status": "FAIL"
}
```

`error response 409: Conflict`

```json
{
    "message": "Model Name Exists",
    "status": "FAIL"
}
```

## Update Single ItemType

특정 비품 종류 및 모델명 업데이트

|    Title    |           Create Single ItemType          |
|-------------|-------------------------------------------|
| Method      | POST                                      |
| URL         | /:itemTypeId?modelId                      |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **Required**: `itemTypeId=[string]`, **Optional**: `modelId=[string]`|
| Data Params | **Optional**: `itemType=[string]`, `itemModel=[string]`|

`success response 200: ok`

```json
{
    "created": {
        "__v": 1,
        "_id": "5e0ad8aaeef8ff7789707323",
        "isDeleted": false,
        "models": [
            {
                "_id": "5e0ad8aaeef8ff7789707322",
                "name": "test model"
            },
            {
                "_id": "5e0ada41eef8ff7789707324",
                "name": "test model changed"
            }
        ],
        "name": "test type"
    },
    "status": "success"
}
```

`error response 409: Conflict`

```json
{
    "message": "Model Name Exists",
    "status": "FAIL"
}
```

## Delete Single ItemType

특정 비품 종류 및 모델명 삭제

|    Title    |           Delete Single ItemType          |
|-------------|-------------------------------------------|
| Method      | Delete                                    |
| URL         | /:itemTypeId?modelId                      |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **Required**: `itemTypeId=[string]`, **Optional**: `modelId=[string]`|
| Data Params | **Optional**: `itemType=[string]`, `itemModel=[string]`|

`success response 200: ok`
```json
모델명 삭제
{
    "deleted": {
        "__v": 0,
        "_id": "5e0ada41eef8ff7789707324",
        "isDeleted": true,
        "name": "test model changed"
    },
    "status": "success"
}
비품 종류 삭제
{
    "deleted": {
        "_id": "5e0ad8aaeef8ff7789707323",
        "models": [
            {
                "_id": "5e0ad8aaeef8ff7789707322",
                "name": "test model"
            },
            {
                "_id": "5e0ada41eef8ff7789707324",
                "name": "test model changed"
            }
        ],
        "name": "test type"
    },
    "status": "success"
}
```
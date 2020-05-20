# Provision

- [Get Single Provision History](#Get-Single-Provision-History)
- [Make Single Provision](#Make-Single-Provision)

## Get Single Provision History

|    Title    |        Get Single Provision History       |
|-------------|-------------------------------------------|
| Method      | GET                                       |
| URL         | /:itemId                                  |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **Required**: `itemId=[objectId]`         |
| Data Params | **None**                                  |

`success Response 200: ok`

```json
{
    "data": {
        "_id": "5e0b2db81f2672297c71a14a",
        "givenDate": "2019-10-17T15:00:00.000Z",
        "owner": "이새글"
    },
    "status": "success"
}
```

`error Response 400: Bad Request`

```json
{
    "message": "No history",
    "status": "FAIL"
}
```

# Make Single Provision

|    Title    |            Make Single Provision          |
|-------------|-------------------------------------------|
| Method      | POST                                      |
| URL         | /:itemId                                  |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **Required**: `itemId=[objectId]`         |
| Data Params | **Required**                              |
| Data Params | 지급: `givenDate=[string]`, `memberName=[string]`, `usageType=[string]`|
| Data Params | 반납: `returnDate=[string]`|

지급 `success Response 200: ok`

```json
{
    "provided": {
        "item": {
            "_id": "5e0b2db81f2672297c71a14d",
            "uniqueNumber": "아이맥_00008"
        },
        "provision": {
            "_id": "5e0b3db7823ce23023c4a7aa",
            "givenDate": "2019-09-30T15:00:00.000Z",
            "usageType": "대여"
        }
    },
    "status": "success"
}
```

`error Response 400: Bad Request`

```json
{
    "message": "Check Data",
    "status": "FAIL"
}
```

반납 `success Response 200: ok`

```json
{
    "returned": {
        "item": {
            "_id": "5e0b2db81f2672297c71a14d",
            "uniqueNumber": "아이맥_00008"
        },
        "provision": {
            "_id": "5e0b3db7823ce23023c4a7aa",
            "givenDate": "2019-09-30T15:00:00.000Z",
            "returnDate": "2019-10-01T15:00:00.000Z",
            "usageType": "대여"
        }
    },
    "status": "success"
}
```

`error Response 400: Bad Request`

```json

    "message": "Not provided yet",
    "status": "FAIL"
}
```
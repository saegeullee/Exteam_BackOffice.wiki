# Member

- [Get Member List](#Get-Member-List)
- [Create Single Member](#Create-Single-Member)
- [Update Single Member](#Update-Single-Member)
- [Delete Single Member](#Delete-Single-Member)

## Get Member List

모든 사원의 목록을 GET

|    Title    |               Get Member List             |
|-------------|-------------------------------------------|
| Method      | GET                                       |
| URL         | /                                         |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **None**                                  |
| Data Params | **None**                                  |

`success response 200:ok`
```json
[
    {
        "__v": 0,
        "_id": "5ddf867d0d6a5b382940aaf0",
        "cell": {
            "_id": "5ddf867d0d6a5b382940aab6",
            "name": "콘텐츠 셀"
        },
        "enrolledIn": "2019-10-31T15:00:00.000Z",
        "nickName": "쩡",
        "wasDriver": false
    },
    {
        "__v": 0,
        "_id": "5ddf867d0d6a5b382940aaef",
        "cell": {
            "_id": "5ddf867d0d6a5b382940aab0",
            "name": "글로벌 TF"
        },
        "enrolledIn": "2019-11-19T15:00:00.000Z",
        "nickName": "스테이시",
        "wasDriver": true
    },
    {
        "__v": 0,
        "_id": "5ddf867d0d6a5b382940aaf1",
        "cell": {
            "_id": "5ddf867d0d6a5b382940aabb",
            "name": "크리에이터 셀"
        },
        "enrolledIn": "2018-12-18T15:00:00.000Z",
        "nickName": "베이",
        "wasDriver": false
    }
]
```

## Create Single Member
새로운 사원 1명 추가

|    Title    |            Create Single Member            |
|-------------|--------------------------------------------|
| Method      | POST                                       |
| URL         | /                                          |
| Headers     | **Required**: `{ Authorization: [string] }`|
| URL Params  | **None**                                   |
| Data Params | **Required**: `nickName=[string]`, `cell=[string]`, `enrolledIn=[Date]`|

`success response 200:ok`

```json
{
    "created": {
        "__v": 0,
        "_id": "5e0ac6c2eef8ff77897072be",
        "cell": "5ddf867d0d6a5b382940aabb",
        "enrolledIn": "2019-12-27T04:29:35.000Z",
        "nickName": "name",
        "wasDriver": false
    },
    "message": "Success"
}
```
`error response 409: Conflict`

```json
{
    "message": "Member 'name' already exists",
    "status": "error"
}
```

`error response 400: Bad Request`

```json
{
    "message": "Check member data",
    "status": "error"
}
```

## Update Single Member

특정 사원 상세 정보 업데이트

|    Title    |            Update Single Member            |
|-------------|--------------------------------------------|
| Method      | POST                                       |
| URL         | /:memberId                                 |
| Headers     | **Required**: `{ Authorization: [string] }`|
| URL Params  | **Required**: `memberId=[objectId]`        |
| Data Params | **Optional**: `nickName=[string]`, `cell=[string]`, `enrolledIn=[Date]`|

`success response 200:ok`

```json
{
    "message": "success",
    "updated": {
        "__v": 0,
        "_id": "5e0ac6c2eef8ff77897072be",
        "cell": {
            "_id": "5ddf867d0d6a5b382940aabb",
            "name": "크리에이터 셀"
        },
        "enrolledIn": "2019-12-27T04:29:35.000Z",
        "nickName": "name changed",
        "wasDriver": false
    }
}
```

`error response 400: Bad Request`

```json
{
    "message": "Not a member",
    "status": "error"
}
```

## Delete Single Member

특정 사원 삭제

|    Title    |            Delete Single Member            |
|-------------|--------------------------------------------|
| Method      | Delete                                     |
| URL         | /:memberId                                 |
| Headers     | **Required**: `{ Authorization: [string] }`|
| URL Params  | **Required**: `memberId=[objectId]`        |
| Data Params | **None**                                   |

`success response 200: ok`

```json
{
    "deleted": {
        "__v": 0,
        "_id": "5e0ac6c2eef8ff77897072be",
        "cell": {
            "_id": "5ddf867d0d6a5b382940aabb",
            "name": "크리에이터 셀"
        },
        "enrolledIn": "2019-12-27T04:29:35.000Z",
        "nickName": "name changed",
        "wasDriver": false
    },
    "message": "success"
}
```

`error response 400: Bad Request`

```json
{
    "message": "Member does not exist",
    "status": "error"
}
```
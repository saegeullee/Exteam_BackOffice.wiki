# Item
- [Get specific item](#Get-specific-item)
- [Update specific item](#Update-specific-item)
- [Create item](#Create-item)
- [Get all items](#Get-all-items)
- [Get item info](#Get-item-info)

## Get specific item
특정 ObjectId를 가진 비품 아이템 한 개 GET

|      Title     |Get specific item              |
|----------------|-------------------------------|
|Method          |`GET`                          |
|URL             |/item/:id                      |
|Headers         |**Required**: {Authentication : [string]}    |
|URL Params      |**Required**: `id=[ObjectId]`  |
|Data Params     |**None**                       |

`Success response 200: OK`
```json
{
    "status": "success",
    "message": {
        "provisionHistories": [],
        "owner": null,
        "acquiredDate": null,
        "tags": [
            "개발자용"
        ],
        "isArchived": false,
        "usageType": "재고",
        "isDeleted": true,
        "_id": "5e0075fbfce53152c1376677",
        "itemType": {
            "_id": "5e0075fbfce53152c137663d",
            "name": "아이맥"
        },
        "model": {
            "_id": "5e0075fbfce53152c1376641",
            "name": "iMac A2115"
        },
        "price": 190000,
        "memo": "this is memo",
        "uniqueNumber": 1,
        "__v": 0,
        "uniqueNumberForClient": "00001",
        "id": "5e0075fbfce53152c1376677"
    }
}
```
`error response 404: Not Found`
```json
{
    "status": "fail",
    "statusCode": 404,
    "message": "item doesn't exist"
}
```


## Update specific item
특정 ObjectId를 가진 비품 아이템 한 개 UPDATE, 폐기, 복구, 삭제 모두 이 라우트에서 처리한다.

|      Title           |Update specific item                      |
|----------------------|------------------------------------------|
|Method                |`POST`                                    |
|URL                   |/item/:id                                 |
|Headers               |**Required**: {Authentication : [string]} |
|URL Params            |**Required**: `id=[ObjectId]`             |
|Data Params           |**Optional** `usageType=[string]`, `isArchived=[boolean]`, <br> `memo=[string]`, `tags=[array]`, `price=[number]` <br>`usageType options= "재고", "대여", "지급"`                     |
                    

`Success response 200: OK`
```json
{
    "status": "success",
    "message": {
        "provisionHistories": [],
        "owner": null,
        "acquiredDate": null,
        "tags": [
            "개발자용"
        ],
        "isArchived": false,
        "usageType": "재고",
        "isDeleted": false,
        "_id": "5e0075fbfce53152c137667b",
        "itemType": "5e0075fbfce53152c137663e",
        "model": "5e0075fbfce53152c1376643",
        "price": 2950000,
        "memo": "this is memo",
        "uniqueNumber": 2,
        "__v": 0,
        "uniqueNumberForClient": "00002",
        "id": "5e0075fbfce53152c137667b"
    }
}
```
`error response 400: Bad Request`
```json
{
    "status": "fail",
    "statusCode": 400,
    "message": "item object must be sent with item key"
}
```
`error response 404: Not Found`
```json
{
    "status": "fail",
    "statusCode": 404,
    "message": "update item failed"
}
```

## Create item
새로운 비품 아이템 만들기

|      Title           |Create item                      |
|----------------------|------------------------------------------|
|Method                |`POST`                                    |
|URL                   |/item                                     |
|Headers               |**Required**: {Authentication : [string]} |
|URL Params            |**None**:            |
|Data Params           |**Required** `itemType=[string]`, `model=[string]`, `uniqueNumber=[number]`<br> **Optional** `memo=[string]`, `tags=[array]`, `price=[number]`    |
       

`Success response 200: OK`
```json
{
    "status": "success",
    "message": {
        "provisionHistories": [],
        "owner": null,
        "acquiredDate": null,
        "tags": [],
        "isArchived": false,
        "usageType": "재고",
        "isDeleted": false,
        "_id": "5e01994aaa3f671fa4cb05da",
        "itemType": "5e0075fbfce53152c137663d",
        "model": "5e0075fbfce53152c1376641",
        "uniqueNumber": 7,
        "price": 2567000,
        "memo": "this is memo",
        "__v": 0,
        "uniqueNumberForClient": "00007",
        "id": "5e01994aaa3f671fa4cb05da"
    }
}
```
`error response 400: Bad Request`
```json
{
    "status": "fail",
    "statusCode": 400,
    "message": "Item object must be sent with item key"
}
```
`error response 404: Not Found`
```json
{
    "status": "fail",
    "statusCode": 404,
    "message": "create item failed"
}
```

## Get all items
모든 비품을 가져온다. 쿼리스트링에 따라 지급 또는 대여중인 모든 비품, 폐기한 모든 비품, 재고 비품을 가져온다.

|      Title           |Get all items                             |
|----------------------|------------------------------------------|
|Method                |`GET`                                     |
|URL                   |/item                                     |
|Headers               |**Required**: {Authentication : [string]} |
|URL Params `폐기품`    |**Required** `isArchived=true`            |
|URL Params `지급&대여` |**Required** `isArchived=false`, `usageType="지급"` |
|URL Params `재고`     |**Required** `isArchived=false`, `usageType="재고"` |
|URL Params            |**Optional** `sort=[string]`, `page=[number]`, `limit=[number]` |
|Data Params           |**None**                                  |
                    

`Success response 200: OK`
```json
{
    "status": "success",
    "message": {
        "items": [
            {
                "provisionHistories": [],
                "owner": null,
                "acquiredDate": null,
                "tags": [
                    "디자인용"
                ],
                "isArchived": false,
                "usageType": "재고",
                "isDeleted": false,
                "_id": "5e0b3d147204ba51f47772c4",
                "itemType": {
                    "_id": "5e0b3cf77204ba51f47772c3",
                    "name": "델노트북"
                },
                "model": {
                    "_id": "5e0b3cf77204ba51f47772c2",
                    "name": "dell insprion777"
                },
                "uniqueNumber": 1,
                "price": 7020000,
                "memo": "출고품",
                "__v": 0,
                "uniqueNumberForClient": "00001",
                "id": "5e0b3d147204ba51f47772c4"
            },
            {
                "provisionHistories": [
                    "5e0b3c5f7204ba51f47770b8"
                ],
                "owner": {
                    "_id": "5e0b3c107204ba51f47770a5",
                    "nickName": "박세환",
                    "cell": {
                        "_id": "5e0b3c2a7204ba51f47770a6",
                        "name": "개발 챕터"
                    }
                },
                "acquiredDate": "2019-10-03T15:00:00.000Z",
                "tags": [
                    "개발자용"
                ],
                "isArchived": false,
                "usageType": "지급",
                "isDeleted": false,
                "_id": "5e0b3c5f7204ba51f47770b7",
                "itemType": {
                    "_id": "5e0b3c5f7204ba51f47770b6",
                    "name": "아이맥"
                },
                "uniqueNumber": 1,
                "price": 3000000,
                "memo": "키보드 1개",
                "model": {
                    "_id": "5e0b3c5f7204ba51f47770b5",
                    "name": "IMAC A2115"
                },
                "__v": 1,
                "uniqueNumberForClient": "00001",
                "id": "5e0b3c5f7204ba51f47770b7"
            },
            ...
            ]
        }
}
```
`error response 400: Bad Request`
```json
{
    "status": "fail",
    "statusCode": 400,
    "message": "item object must be sent with item key"
}
```
`error response 404: Not Found`
```json
{
    "status": "fail",
    "statusCode": 404,
    "message": "create item failed"
}
```

## Get Item info
클라이언트에서 새로운 비품 아이템을 생성할 때 해당 아이템의 비품 종류, 모델을 선택할 수 있도록 어플리케이션에 등록된 모든 비품 아이템의 종류, 모델명과 이에 해당하는 고유번호를 보내줌.

|      Title     |Get Item info             |
|----------------|-------------------------------|
|Method          |`GET`                          |
|URL             |/item/iteminfo                 |
|Headers         |**Required**: {Authentication : [string]}    |
|URL Params      |**None**:                      |
|Data Params     |**None**                       |

`Success response 200: OK`
```json
{
    "status": "success",
    "results": [
        {
            "_id": "5e0075fbfce53152c137663f",
            "itemModels": [
                {
                    "_id": "5e0075fbfce53152c1376645",
                    "name": "LG gram 15Z990-VP75ML"
                },
                {
                    "_id": "5e0075fbfce53152c1376646",
                    "name": "DELL Inspiron27 7777-J1DY7"
                }
            ],
            "itemType": "노트북(윈도우)",
            "uniqueNumberForClient": "00004",
            "uniqueNumber": 4
        },
        {
            "_id": "5e0075fbfce53152c137663e",
            "itemModels": [
                {
                    "_id": "5e0075fbfce53152c1376642",
                    "name": "MacBook Pro A1990"
                },
                {
                    "_id": "5e0075fbfce53152c1376643",
                    "name": "MacBook Pro A1989"
                },
                {
                    "_id": "5e0075fbfce53152c1376644",
                    "name": "MacBook Pro A1502"
                }
            ],
            "itemType": "맥북프로",
            "uniqueNumberForClient": "00005",
            "uniqueNumber": 5
        },
        ...
    ]
}
```
`error response 404: Not Found`
```json
{
    "status": "fail",
    "statusCode": 404,
    "message": "get item information failed"
}
```



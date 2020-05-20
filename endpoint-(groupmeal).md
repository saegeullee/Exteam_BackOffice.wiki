# GroupMeal
- [Get groupMeal](#Get-groupMeal)
- [Get groupMeal history](#Get-groupMeal-history)
- [Save groupMeal history](#Save-groupMeal-history)

## Get groupMeal
점술조를 생성한다.

|      Title     |Get groupMeal                  |
|----------------|-------------------------------|
|Method          |`GET`                          |
|URL             |/groupmeal                     |
|Headers         |**Required**: {Authentication : [string]}    |
|URL Params      |**None**:                      |
|Data Params     |**None**                       |

`Success response 200: OK`
```json
[
    [
        "아이린",
        "이매진",
        "세라",
        "용쓰"
    ],
    [
        "베이지",
        "레나",
        "앨리",
        "토니"
    ],
    [
        "다다",
        "이로스",
        "훈이",
        "러브"
    ],
    ...
]
```

## Get groupMeal history
저번 점술조 Get

|      Title     |Get groupMeal history          |
|----------------|-------------------------------|
|Method          |`GET`                          |
|URL             |/groupmeal/history             |
|Headers         |**Required**: {Authentication : [string]}    |
|URL Params      |**None**:                      |
|Data Params     |**None**                       |

`Success response 200: OK`
```json
[
    [
        "하나빔",
        "에디",
        "이지",
        "윌리"
    ],
    [
        "하지",
        "수리",
        "알렉스",
        "제이"
    ],
    [
        "애쉬튼",
        "쩡",
        "케이시",
        "나나"
    ],
    ...
]
```

## Save groupMeal history
이번 점술조 저장 (점술조 확정)

|      Title     |Save groupMeal history          |
|----------------|-------------------------------|
|Method          |`POST`                         |
|URL             |/groupmeal/history             |
|Headers         |**Required**: {Authentication : [string]}    |
|URL Params      |**None**:                      |
|Data Params     |**Required** `{ groupMeals : [["하나빔", "에디", "이지", "윌리"], ["하지", "수리", "알렉스", "제이"], ...]}`                       |

`Success response 200: OK`
```json
{
      "status": "success",
      "message": "successfully saved group meals history"
}
```
`error response 400: Bad Request`
```json
{
     "status": "fail",
     "statusCode" : 400,
     "message" : "NO_GROUP_MEALS"
}

```

# CSV

- [Get CSV File](#Get-CSV-File)
- [Upload CSV File](#Upload-CSV-File)

## Get CSV File

CSV 파일을 클라이언트에 전송

|    Title    |               Get CSV File                |
|-------------|-------------------------------------------|
| Method      | GET                                       |
| URL         | /                                         |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **None**                                  |
| Data Params | **None**                                  |

`success response 200: ok`

```json
CSV 파일

고유번호,소속,사용자,비품종류,모델명,취득일,태그,가격,비고,상태
맥북_00001,새로운 셀!!!!,유웅조,맥북,MacBook Pro A1990,19.10.01,개발자용/인하우스,2000000,,대여
맥북_00002,글로벌 TF,조규한,맥북,MacBook Pro A1991,19.10.02,디자이너용/현재 없음,2000000,,지급
...
```

## Upload CSV File

CSV File을 데이터 베이스에 업로드

|    Title    |             Upload CSV File               |
|-------------|-------------------------------------------|
| Method      | GET                                       |
| URL         | /                                         |
| Headers     | **Required**: { Authorization: [string] } |
| URL Params  | **None**                                  |
| Data Params | **Required**: `data = [formData]`         |

`success response 200: ok`

```json
{
    "status": "success",
    "totalItems": 88
}
```
 
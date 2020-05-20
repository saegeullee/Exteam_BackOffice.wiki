# slack
- [Get Email Info from Slack API](#Get-Email-from-Slack-API)

## Get Email from Slack API

Slack API를 통해 사용자의 Email 정보를 GET

|Title | Get Email from Slack API |
|-------|------------------------- |
|URL    | /slack                   |

`success response 200: ok`

```js
{
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1ZGU3YjEwNjBjYjg0NWM0NWJjNmVlYTAiLCJpYXQiOjE1Nzc3NjMzMjR9.Vfs4aHSLvipNU1eVUyGGyP9oefuh3VOiToEJI5fu0cE",
    "message": "success"
}
```
`error response 401: Unauthorized`

```js
{
    "message": "Auth Failed",
    "status": "error"
}
```
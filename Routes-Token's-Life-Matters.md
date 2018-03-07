Location : [URL-server]/api/token

# [GET]

Pour savoir si un token et bon ou pas

## Request

### Header

```
 Authorization = "Bearer {token}"
```

## Response

### 200 OK

```json
{
   "token_status": "OK | Expired or not valid",
   "token": "tokenString"
}
```

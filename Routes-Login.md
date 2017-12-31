Location [URL-Server]/api/login

# [POST]

Connexion

## Request

### Payload

```json
{
 "email": "string-emailFormat",
 "password": "string"
}
```

## Response

### 200 OK

```json
{
 "token": "string",
 "user": {
    "user_id": 27,
    "firstname": "string",
    "lastname": "string",
    "email": "string-emailFormat",
    "photoUrl": "string-urlFormat",
    "role": "C/M/R",
    "sub_user_id": 21
 }
}
```

### 400 Bad Request

Erreur dans le payload

### 401 Unauthorized

Mauvais identifiants
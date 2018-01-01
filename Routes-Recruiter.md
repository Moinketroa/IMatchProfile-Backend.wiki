Location : [URL-server]/api/recruiters

# [POST]

Inscription Recruteur : Ajout d'un recruteur

## Request

### Payload

```json
{
 "lastname": "string", 
 "firstname": "string",     
 "email": "string-emailFormat",
 "password": "string",
 "photoUrl": "string-urlFormat"
}
```

## Response

### 201 Created

```json
{
 "user_id": 12,
 "lastname": "string", 
 "firstname": "string",     
 "email": "string-emailFormat",
 "photoUrl": "string-urlFormat",
 "recruiter_id": 45,
 "description": "",
 "company": ""
}
```

### 400 Bad Request

Erreur dans le payload

### 412 Precondition Failed

Email déjà pris

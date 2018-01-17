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

# [GET] /me //Non accessible visiteur

Consultation de mon profil recruteur

## Request

### Header

```
 Authorization = "Bearer token"
```

## Response

### 200 OK

Fournit un nouveau token

```json
{
    "recruiter": {
		"user_id": 44,
		"recruiter_id": 1,
        "lastname": "string",
        "firstname": "string",
		"description": "string",
        "company": "string",
        "email": "string-emailFormat",
        "photoUrl": "string-urlFormat",
        "jobs": [
            {
                "jod_id": 3,
                "description": "string",
                "recruiter_id": 1,
                "title": "string",
                "create_date": "2018-01-16 19:57:36"
            },
            {
                "jod_id": 12,
                "description": "string",
                "recruiter_id": 1,
                "title": "string",
                "create_date": "2018-01-16 21:06:09"
            }
        ],
    },
    "token": "tokenstring"
}
```

### 401 Unauthorized 

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur n'est pas recruteur
Location : [URL-server]/api/recruiters

# [GET] /me

_**Non accessible visiteur**_

Consultation de mon profil recruteur

## Request

### Header

```
 Authorization = "Bearer token"
```

## Response

### 200 OK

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
                "title": "string",
                "create_date": "2018-01-16 19:57:36"
            },
            {
                "jod_id": 12,
                "description": "string",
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




# [POST]

_**Accessible visiteur**_

Inscription Recruteur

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

Fournit un nouveau token

```json
{
	"user": {
		"user_id": 12,
		"lastname": "string", 
		"firstname": "string",     
		"email": "string-emailFormat",
		"photoUrl": "string-urlFormat",
		"role": "R",
		"recruiter_id": 45,
		"description": "",
		"company": ""
	},
	"token": "stringToken"
}
```

### 400 Bad Request

Erreur dans le payload

### 412 Precondition Failed

Email déjà pris

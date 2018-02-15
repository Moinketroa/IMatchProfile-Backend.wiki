Location : [URL-server]/api/candidates

# [GET] /me 

_**Non accessible visiteur**_

Consultation de mon profil candidat

## Request

### Header

```
 Authorization = "Bearer {token}"
```

## Response

### 200 OK

```json
{
    "candidate": {
        "candidate_id": 33,
        "firstname": "string",
        "lastname": "string",
        "visibility": true,
        "user_id": 45,
        "company": "string",
        "email": "string-emailFormat",
        "description": "string",
        "title": "string",
        "photoUrl": "string-urlFormat",
        "trainings": [
            {
                "end_date": "2018-01-18 12:02:13",
                "training_id": 1,
                "description": "string",
                "institute": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            },
            {
                "end_date": "2018-01-18 12:02:13",
                "training_id": 2,
                "description": "string",
                "institute": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            }
        ],
        "experiences": [
            {
                "experience_id": 1,
                "end_date": "2018-01-18 12:02:13",
                "description": "string",
                "company": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            },
            {
                "experience_id": 2,
                "end_date": "2018-01-18 12:02:13",
                "description": "string",
                "company": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            }
        ],
        "skills": [
            {
                "skill_id": 2,
                "title": "string"
            },
            {
                "skill_id": 1,
                "title": "string"
            },
            {
                "skill_id": 3,
                "title": "string"
            }
        ],
        "medias": [
            {
                "path": "string-urlFormat",
		"filename": "string",
                "media_id": 2
            },
            {
                "path": "string-urlFormat",
		"filename": "string",
                "media_id": 1
            }
        ]
    },
    "token": "tokenstring"
}
```

### 401 Unauthorized 

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur n'est pas candidat



# [GET] /{id}

_**Non accessible visiteur**_

Consultation d'un profil candidat

## Request

### Header

```
 Authorization = "Bearer {token}"
```

## Response

### 200 OK

```json
{
    "candidate": {
        "candidate_id": 33,
        "firstname": "string",
        "lastname": "string",
        "visibility": true,
        "user_id": 45,
        "company": "string",
        "email": "string-emailFormat",
        "description": "string",
        "title": "string",
        "photoUrl": "string-urlFormat",
        "trainings": [
            {
                "end_date": "2018-01-18 12:02:13",
                "training_id": 1,
                "description": "string",
                "institute": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            },
            {
                "end_date": "2018-01-18 12:02:13",
                "training_id": 2,
                "description": "string",
                "institute": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            }
        ],
        "experiences": [
            {
                "experience_id": 1,
                "end_date": "2018-01-18 12:02:13",
                "description": "string",
                "company": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            },
            {
                "experience_id": 2,
                "end_date": "2018-01-18 12:02:13",
                "description": "string",
                "company": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            }
        ],
        "skills": [
            {
                "skill_id": 2,
                "title": "string"
            },
            {
                "skill_id": 1,
                "title": "string"
            },
            {
                "skill_id": 3,
                "title": "string"
            }
        ],
        "medias": [
            {
                "path": "string-urlFormat",
		"filename": "string",
                "media_id": 2
            },
            {
                "path": "string-urlFormat",
		"filename": "string",
                "media_id": 1
            }
        ]
    },
    "token": "tokenstring"
}
```

### 400 Bad Request

Mauvais paramètre dans l'URL

### 401 Unauthorized 

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

### 404 Not Found

L'id ne correspond pas à un candidat existant


# [GET] /{pagenumber}/{entitiesperpage}

_**Accessible visiteur**_

Consultation des candidats, par système de pagination

## Response 

### 200 OK

Retourne un token si un token valide a été fournit dans la requête

```json
{
    "candidates": [
        {
            "candidate_id": 19,
            "photoUrl": "string-urlFormat",
            "firstname": "string",
            "title": "string",
            "lastname": "string"
        },
        {
            "candidate_id": 20,
            "photoUrl": "string-urlFormat",
            "firstname": "string",
            "title": "string",
            "lastname": "string"
        },
        {
            "candidate_id": 21,
            "photoUrl": "string-urlFormat",
            "firstname": "string",
            "title": "string",
            "lastname": "string"
        }
    ],
    "token": "tokenstring"
}
```

### 204 No Content

Pas de candidat pour la page voulue

### 400 Bad Request

Mauvais paramètre dans l'URL



# [GET] /search/{title}/{pagenumber}/{entitiesperpage}

_**Accessible visiteur**_

Recherche de candidats, par titre et par système de pagination

## Response 

### 200 OK

Retourne un token si un token valide a été fournit dans la requête

```json
{
    "candidates": [
        {
            "candidate_id": 19,
            "photoUrl": "string-urlFormat",
            "firstname": "string",
            "title": "string",
            "lastname": "string"
        },
        {
            "candidate_id": 20,
            "photoUrl": "string-urlFormat",
            "firstname": "string",
            "title": "string",
            "lastname": "string"
        },
        {
            "candidate_id": 21,
            "photoUrl": "string-urlFormat",
            "firstname": "string",
            "title": "string",
            "lastname": "string"
        }
    ],
    "token": "tokenstring"
}
```

### 204 No Content

Pas de candidat pour la page voulue

### 400 Bad Request

Mauvais paramètre dans l'URL



# [POST]

_**Accessible visiteur**_

Inscription Candidat

### Payload

2 format de payload sont acceptés

Ci-dessous, le payload avec une photo de profil externe

```json
{
	"lastname": "string", 
	"firstname": "string",     
	"email": "string-emailFormat",
	"password": "string",
	"photoUrl": "string-urlFormat"
}
```

Ci-dessous, le payload pour importer une photo de profil

```json
{
	"lastname": "string", 
	"firstname": "string",     
	"email": "string-emailFormat",
	"password": "string",
	"avatar": {
		"filename": "string",
		"filetype": "image/png|image/jpeg",
		"value": "string-base64Format"
	}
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
                "role": "C",
		"candidate_id": 45,
		"description": "",
		"title": "",
		"company": "",
		"visibility": true
	},
	"token": "stringToken"
}
```

### 400 Bad Request

Erreur dans le payload

### 412 Precondition Failed

Email déjà pris


# [PUT]

_**Non accessible visiteur**_

Editer les informations basic d'un candidat

## Request

### Header

```
 Authorization = "Bearer token"
```

### Payload

2 format de payload sont acceptés

Ci-dessous, le payload avec une photo de profil externe

```json
{
 "lastname": "string", 
 "firstname": "string",     
 "email": "string-emailFormat",
 "photoUrl": "string-urlFormat",
 "title": "string",
 "description": "string",
 "company": "string",
 "visibility": true,
}
```

Ci-dessous, le payload pour importer une photo de profil

```json
{
 "lastname": "string", 
 "firstname": "string",     
 "email": "string-emailFormat",
 "avatar": {
	"filename": "string",
	"filetype": "image/png|image/jpeg",
	"value": "string-base64Format"
 },
 "title": "string",
 "description": "string",
 "company": "string",
 "visibility": true,
}
```


## Response

### 200 OK

```json
{
	"candidate": {
		"user_id": 12,
		"lastname": "string", 
		"firstname": "string",     
		"email": "string-emailFormat",
		"photoUrl": "string-urlFormat",
                "role": "C",
		"candidate_id": 45,
		"description": "",
		"title": "",
		"company": "",
		"visibility": true
	},
	"token": "stringToken"
}
```

### 400 Bad Request

Erreur dans le payload

### 401 Unauthorized

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse
Location : [URL-server]/api/candidates

# [POST] //Accessible Visiteur

Inscription Candidat : Ajout d'un candidat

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

# [GET] //Accessible visiteur

Récupération de tout les candidats.

## Request

### Header (Optional)

```
 Authorization = "Bearer token"
```

## Response

### 200 OK

Le nouveau token n'est disponible que si un token valide a été fournit dans les headers

```json
{
    "candidates": [
        {
            "candidate_id": 9,
            "photoUrl": "string-urlFormat",
            "firstname": "string",
            "title": "string",
            "lastname": "string"
        },
        {
            "candidate_id": 10,
            "photoUrl": "string-urlFormat",
            "firstname": "string",
            "title": "string",
            "lastname": "string"
        }
    ],
    "token": "string"
}
```

# [GET] /me //Non accessible visiteur

Consultation de mon profil candidat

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
                "media_id": 2
            },
            {
                "path": "string-urlFormat",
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
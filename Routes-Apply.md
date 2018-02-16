Location : [URL-server]/api/applies

# [POST] /{jobID}

_**Non accessible visiteur**_

Candidater à une offre

## Request

### Header

```
 Authorization = "Bearer {token}"
```

## Response

### 201 Created

```json
{
    "apply": {
		"apply_id": 1,
        "candidate": {
            "candidate_id": 22,
            "photoUrl": "string-urlFormat",
            "firstname": "string",
            "role": "C",
            "visibility": true,
            "user_id": 29,
            "description": "string",
            "company": "string",
            "title": "string",
            "email": "string-emailFormat",
            "lastname": "string"
        },
        "job": {
            "jod_id": 3,
            "description": "string",
            "recruiter_id": 1,
            "title": "string",
            "create_date": "2018-02-12 19:47:17"
        }
    },
    "token": "tokenString"
}
```

### 401 Unauthorized 

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur n'est pas candidat

### 412 Precondition Failed

Si le candidat a déjà candidaté, l'action ne peut aboutir

# [GET] /candidate/{jobID}

_**Non accessible visiteur et candidat**_

Recevoir les candidats postulant à une offre

## Request

### Header

```
 Authorization = "Bearer {token}"
```

## Response

### 201 Created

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


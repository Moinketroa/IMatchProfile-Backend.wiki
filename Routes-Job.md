Location : [URL-server]/api/jobs

# [POST]

Ajout d'une offre de recrutement

## Request

### Payload

```json
{
 "token": "string", 
 "title": "string",     
 "description": "string"
}
```

## Response

### 201 Created

```json
{
    "job": {
        "jod_id": 9,
        "description": "string",
        "recruiter_id": 1,
        "title": "string",
        "create_date": "2018-01-16 19:21:26.382"
    },
    "token": "string"
}
```

### 400 Bad Request

Erreur dans le payload

### 401 Unauthorized

Token manquant ou expiré regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur n'est pas recruteur

# [GET]

Récupération de tout les jobs.

## Request

### Payload

```json
{
}
```

## Response

```json
[
{
"jobId": "Integer",
"recruiter": {
"recruteurId": "Integer",
"description": "String",
"user":{"photoUrl":"String","firstname":"String","role":"String","user_id":Integer,"sub_user_id":Integer,"email":"String","lastname":"String"},
"company": "String"
},
"title": "String",
"description": "String"
},
{
"jobId": "Integer",
"recruiter": {
"recruteurId": "Integer",
"description": "String",
"user":{"photoUrl":"String","firstname":"String","role":"String","user_id":Integer,"sub_user_id":Integer,"email":"String","lastname":"String"},
"company": "String"
},
"title": "String",
"description": "String"
},
...
]

# [GET]/{id}

Récupération d'un job.

## Request

### Payload

```json
{
   "id":Integer
}
```

## Response

```json
[
{
"jobId": "ID",
"recruiter": {
"recruteurId": "Integer",
"description": "String",
"user":{"photoUrl":"String","firstname":"String","role":"String","user_id":Integer,"sub_user_id":Integer,"email":"String","lastname":"String"},
"company": "String"
},
"title": "String",
"description": "String"
}
]
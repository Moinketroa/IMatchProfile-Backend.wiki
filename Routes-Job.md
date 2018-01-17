Location : [URL-server]/api/jobs

# [POST] //Non accessible visiteur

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

## Response

```json
[
{
   "jod_id":2,
   "company":"company",
   "title":"titlejob",
   "create_date":"2018-01-15 22:22:22"},
{
   "jod_id":3,
   "company":"company",
   "title":"nouveau job",
   "create_date":"2018-01-16 19:57:36"},
   ...
}]
```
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
```

### 400 Bad Request

Erreur dans le payload
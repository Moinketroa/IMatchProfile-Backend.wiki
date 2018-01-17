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

Ajout d'une offre de recrutement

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
"jobId": "2",
"recruiter": {
"recruteurId": "1",
"description": "descr",
"user":{"photoUrl":"http://google.com","firstname":"recruteur","role":"R","user_id":44,"sub_user_id":1,"email":"recru@recru.re","lastname":"recruteur"},
"company": "company"
},
"title": "titlejob",
"description": "pon job"
},
{
"jobId": "3",
"recruiter": {
"recruteurId": "1",
"description": "descr",
"user":{"photoUrl":"http://google.com","firstname":"recruteur","role":"R","user_id":44,"sub_user_id":1,"email":"recru@recru.re","lastname":"recruteur"},
"company": "company"
},
"title": "nouveau job",
"description": "nouvelle description"
},
...
]
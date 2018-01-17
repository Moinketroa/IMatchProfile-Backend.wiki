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

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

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
{
   "recuiter:{
      "photoUrl":"http://google.com",
      "firstname":"recruteur",
      "user_id":44,
      "description":"descr",
      "company":"company",
      "recruiter_id":1,
      "email":"recru@recru.re",
      "lastname":"recruteur"
   },
   "jod_id":2,
   "company":"company",
   "title":"titlejob",
   "create_date":"2018-01-15 22:22:22"
}
```
### 400 Bad Request

Erreur dans le payload
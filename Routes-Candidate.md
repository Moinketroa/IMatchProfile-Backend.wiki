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
}
```

### 400 Bad Request

Erreur dans le payload

### 412 Precondition Failed

Email déjà pris

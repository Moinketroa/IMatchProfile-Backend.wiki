Location : [URL-server]/api/moderators

# [GET] /me //Non accessible visiteur

Consultation de mon profil modérateur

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
    "moderator": {
        "user_id": 48,
        "moderator_id": 1, 
        "firstname": "string",
        "lastname": "string",
        "email": "string-emailFormat",
        "photoUrl": "string-urlFormat"
    },
    "token": "tokenstring"
}
```

### 401 Unauthorized 

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur n'est pas un modérateur
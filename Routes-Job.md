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

### 400 Bad Request

Erreur dans le payload

### 401 Unauthorized

Token manquant ou expiré regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur n'est pas recruteur
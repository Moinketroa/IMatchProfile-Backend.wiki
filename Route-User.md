Location : [URL-server]/api/users

# [PUT] /{id}

_**Non accessible visiteur**_

Editer les informations basic d'un utilisateur

## Request

### Header

```
 Authorization = "Bearer token"
```

### Payload

```json
{
 "lastname": "string", 
 "firstname": "string",     
 "email": "string"
}
```

## Response

### 200 OK

```json
{
	"user": {
		"user_id": 12,
		"lastname": "string", 
		"firstname": "string",     
		"email": "string-emailFormat",
		"photoUrl": "string-urlFormat",
                "role": "C/M/R",
		"sub_user_id": 21
	},
	"token": "stringToken"
}
```

### 400 Bad Request

Erreur dans le payload

### 401 Unauthorized

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse


# [PUT] /pwd/{id}

_**Non accessible visiteur**_

Editer les informations basic d'un utilisateur

## Request

### Header

```
 Authorization = "Bearer token"
```

### Payload

```json
{
 "password": "string", 
 "newPassword1": "string",     
 "newPassword1": "string"
}
```

## Response

### 200 OK

```json
{
	"user": {
		"user_id": 12,
		"lastname": "string", 
		"firstname": "string",     
		"email": "string-emailFormat",
		"photoUrl": "string-urlFormat",
                "role": "C/M/R",
		"sub_user_id": 21
	},
	"token": "stringToken"
}
```

### 400 Bad Request

Erreur dans le payload

### 401 Unauthorized

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

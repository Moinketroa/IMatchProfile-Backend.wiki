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

Fournit un nouveau token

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

# [GET] //Accessible visiteur

Récupération de tout les jobs.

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
    "jobs": [
        {
            "jod_id": 2,
            "company": "string",
            "title": "string",
            "create_date": "2018-01-15 22:22:22"
        },
        {
            "jod_id": 3,
            "company": "string",
            "title": "string",
            "create_date": "2018-01-16 19:57:36"
        }
    ],
    "token": "stringToken"
}
```

# [GET]/{id} //Non accessible visiteur

Récupération d'un job.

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
	"job": {
		"recuiter": {
			  "photoUrl": "string-urlFormat",
			  "firstname": "string",
			  "user_id": 44,
			  "description": "string",
			  "company": "string",
			  "recruiter_id": 1,
			  "email": "string-emailFormat",
			  "lastname": "string"
		},
		"jod_id": 2,
		"company": "string",
	    "title": "string",
	    "description": "string",
 	    "create_date": "2018-01-15 22:22:22"
	},
	"token": "stringToken"
}
```

### 204 No Content

Job non trouvé

### 400 Bad Request

Erreur dans l'url

### 401 Unauthorized 

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur n'est pas candidat

# [POST]/edit //Non accessible visiteur

Editer une offre de recrutement

## Request

### Payload

```json
{
 "job_id": "integer", 
 "title": "string",     
 "description": "string"
}
```

## Response

### 200 OK

Fournit un nouveau token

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
Location : [URL-server]/api/jobs

# [GET]/{id}

_**Non accessible visiteur**_

Récupération d'un job.

## Request

### Header

```
 Authorization = "Bearer token"
```

## Response

### 200 OK

```json
{
    "job": {
         "needs": [
            {
                "skill_id": 3,
                "title": "string"
            },
            {
                "skill_id": 2,
                "title": "string"
            },
            {
                "skill_id": 7,
                "title": "string"
            }
        ],
        "visibility": true,
        "jod_id": 1,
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
		"company": "string",
	        "title": "string",
	        "description": "string",
                "has_applied": false,
 	        "create_date": "2018-01-15 22:22:22"
	},
	"token": "stringToken"
}
```

### 400 Bad Request

Erreur dans l'url

### 401 Unauthorized 

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur n'est pas candidat

### 404 Not Found

Job non trouvé



# [GET] /{pagenumber}/{entitiesperpage}

_**Non accessible visiteur**_

Récupération des jobs, par système de pagination.

## Response

### 200 OK

Le nouveau token n'est disponible que si un token valide a été fournit dans la requête.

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

### 204 No Content

Pas d'offre pour la page voulue

### 400 Bad Request

Mauvais paramètre dans l'URL







# [GET] /search/{title}/{pagenumber}/{entitiesperpage}

_**Accessible visiteur**_

Recherche d'offres, par titre et par système de pagination

## Response 

### 200 OK

Le nouveau token n'est disponible que si un token valide a été fournit dans la requête.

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

### 204 No Content

Pas d'offre pour la page voulue

### 400 Bad Request

Mauvais paramètre dans l'URL







# [GET] /recent/{pagenumber}/{entitiesperpage}

_**Accessible visiteur**_

Recupération des dernières offres, par système de pagination

## Response 

### 200 OK

Le nouveau token n'est disponible que si un token valide a été fournit dans la requête.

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

### 204 No Content

Pas d'offre pour la page voulue

### 400 Bad Request

Mauvais paramètre dans l'URL









# [POST] 

_**Non accessible visiteur**_

Ajout d'une offre de recrutement

## Request

### Header

```
 Authorization = "Bearer token"
```

### Payload

```json
{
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











# [PUT] /{id}

_**Non accessible visiteur**_

Editer une offre de recrutement

## Request

### Header

```
 Authorization = "Bearer token"
```

### Payload

```json
{
 "title": "string",     
 "description": "string",
 "visibility": true
}
```

## Response

### 200 OK

```json
{
    "job": {
        "jod_id": 9,
        "description": "string",
        "recruiter_id": 1,
        "title": "string",
        "visibility": true,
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

### 404 Not Found

Offre non trouvée

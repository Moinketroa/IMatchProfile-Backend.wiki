Location : [URL-server]/api/medias

# [POST]

_**Non accessible visiteur**_

Ajouter un media à mon profil (format .png, .jpeg ou .pdf)

## Request

### Header

```
 Authorization = "Bearer {token}"
```

### Payload

Le payload est constitué de maximum 3 descriptions de fichiers à emporter

```json
[
	{
		"filename": "string",
		"filetype": "image/png|image/jpeg|application/pdf",
		"value": "string-base64Format"
	},
	{
		"filename": "string",
		"filetype": "image/png|image/jpeg|application/pdf",
		"value": "string-base64Format"
	},
	{
		"filename": "string",
		"filetype": "image/png|image/jpeg|application/pdf",
		"value": "string-base64Format"
	}
]
```

## Response

### 201 Created

```json
{
    "medias": [
        {
            "path": "string-urlFormat",
	    "filename": "string",
            "media_id": 4
        },
        {
            "path": "string-urlFormat",
	    "filename": "string",
            "media_id": 5
        },
        {
            "path": "string-urlFormat",
	    "filename": "string",
            "media_id": 6
        }
    ],
    "token": "tokenstring"
}
```

### 400 Bad Request

Mauvais format du payload, plus de 3 fichiers à importer, ou le total des fichiers importés pour l'utilisateur actuel dépassera 3 au total

### 401 Unauthorized 

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur n'est pas candidat




# [DELETE] /{id}

_**Non accessible visiteur**_

Supprimer un média de mon profil

## Request

### Header

```
 Authorization = "Bearer {token}"
```

## Response 

### 200 OK

```json

{
    "token": "tokenstring"
}

```

### 400 Bad Request

Mauvais format du paramètre de l'URL

### 401 Unauthorized 

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur n'est pas candidat ou si il n'est pas propriétaire de la ressource
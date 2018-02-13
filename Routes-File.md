Location : [URL-server]/api/files

# [GET] /avatar/{filename}

_**Accessible visiteur**_

Consulter une photo de profil

## Response

### 200 OK

Retourne l'image associé au nom précisé

# [GET] /upload/{filename}

_**Non accessible visiteur**_

Consulter un media importé

## Request

### Header

```
 Authorization = "Bearer {token}"
```

## Response

### 200 OK

Retourne le media associé au nom précisé

### 401 Unauthorized 

Token mauvais, manquant ou expiré. Regarder le champ error dans la réponse

### 403 Forbidden

Non autorisé si l'utilisateur est supprimé
Location : [URL-server]/api/profil/{id}

# [POST] //Accessible Users

Acceder profil candidat 

## Request

### Payload

```json
{
 "id": "integer"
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
 "description": "string",
 "title": "string",
 "company": "string",
 "visibility": true
},
{
"experience_id": "integer");
"title": "string");
"description": "string");
"startDate": "Date");
"endDate": "Date");
"company": "string");
},
{
"training_id":"integer");
"title": "string");
"description": "string");
"startDate": "Date");
"endDate": "Date");
"institute": "string");
}

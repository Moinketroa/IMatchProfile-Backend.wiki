Location : [URL-server]/api/skills

#  [POST] /1

_Ajouter une compétence_

## Request : 


### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
    {
       "skill": {
          "skill_id": "skill_id",
         "title": "name_skill"
       },
      "token": "token"
   } 
  ```

Location : [URL-server]/api/skills/2

#  [POST]  /2

_Supprimer une compétence_

## Request : 


### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
  {
    "candidate": {
        "candidate_id": "candidate_id",
        "photoUrl": "string",
        "firstname": "string",
        "role": "string",
        "visibility": "boolean",
        "user_id": "user_id",
        "description": "string",
        "company": "string",
        "title": "string",
        "email": "mailformat",
        "lastname": "string"
    },
    "token": "token"
}
```
Location : [URL-server]/api/masters

#  [POST] 

_Ajouter une compétence_

## Request : 
 ```json
{
	"candidate_id":"candidate_id" ,
	"skill": "skillname"

}

``` 

### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
   {
    "skill": {
        "skill_id": "skill_id",
        "title": "skilltitle"
    },
    "token": "token"
}
  ```


#  [DELETE] {skill_id}

_Supprimer une compétence_


``` 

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
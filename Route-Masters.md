Location : [URL-server]/api/masters

#  [POST] 

_Ajouter une compétence (pour un candidat)_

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

_Supprimer une compétence (pour un candidat)_

### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
  {
    "token": "token"
  }
```
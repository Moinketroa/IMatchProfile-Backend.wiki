Location : [URL-server]/api/needs

#  [POST] 

_Ajouter une compétence (pour une offre)_

## Request : 
 ```json
{
	"job_id": "job_id",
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


#  [DELETE] {job_id}/{skill_id}

_Supprimer une compétence (pour une offre)_


### Header:
  ``` Authorization = "Bearer {token}"```


## Response:
### 201 Created
  ```json
{
    "token": "token"
}
```
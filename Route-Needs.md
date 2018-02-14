Location : [URL-server]/api/needs

#  [POST] 

_Ajouter une compétence_

## Request : 
 ```json
{
	"job_id":"candidate_id" ,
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

_Supprimer une compétence_


``` 

### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
 {
    "candidate": {
        "jod_id": "job_id",
        "description": "string",
        "recruiter_id": "recruiter_id",
        "title": "string",
        "create_date": "2018-03-19 08:00:00"
    },
    "token": "token"
}
```
Location : [URL-server]/api/masters

#  [POST] 

_Ajouter une Experience

## Request : 
 ```json
{
    "title": "title",
    "description": "description",
    "company": "company",
    "startDate":"yyyy-mm",
    "endDate": "yyyy-mm"

}

``` 

### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
{
    "experience": {
        "experience_id": 15,
        "endDate": "2018-01-18 12:02:13",
        "description": "description",
        "company": "company",
        "title": "title",
        "startDate": "2018-01-18 12:02:13"
    },
    "token": "token"
}
  ```


#  [DELETE] {experience_id}

_Supprimer une experience_
 

### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
  {
    "token": "token"
}
```

#  [PUT] {experience_id}

_Editer une experience_


## Request : 
 ```json
{
    "title": "title",
    "description": "description",
    "company": "company",
    "startDate":"yyyy-mm",
    "endDate": "yyyy-mm"

}

``` 

### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
{
    "experience": {
        "experience_id": 13,
        "endDate": "2018-01-18 12:02:13",
        "description": "description",
        "company": "company",
        "title": "title",
        "startDate": "2018-01-18 12:02:13"
    },
    "token": "token"
}
  ```

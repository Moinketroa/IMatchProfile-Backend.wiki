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
        "experience_id": experience_id,
        "endDate": "Mon Feb 01 14:59:08 CET 2016",
        "description": "description",
        "company": "company",
        "title": "title",
        "startDate": "Tue Jan 01 14:59:08 CET 2019"
    },
    "token": "token"
}
  ```


#  [DELETE] {experience_id}

_Supprimer une experience_


``` 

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
        "experience_id": experience_id,
        "endDate": "Mon Feb 01 14:59:08 CET 2016",
        "description": "description",
        "company": "company",
        "title": "title",
        "startDate": "Tue Jan 01 14:59:08 CET 2019"
    },
    "token": "token"
}
  ```

Location : [URL-server]/api/masters

#  [POST] 

_Ajouter une Experience

## Request : 
 ```json
{
    "title": "pepito",
    "description": "pepito de la pepito de ta race",
    "company": "pppppeeeeeeeepito",
    "startDate":"2018-12",
    "endDate": "2016-1"

}

``` 

### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
{
    "experience": {
        "experience_id": 2,
        "endDate": "Mon Feb 01 14:59:08 CET 2016",
        "description": "pepito de la pepito de ta race",
        "company": "pppppeeeeeeeepito",
        "title": "pepito",
        "startDate": "Tue Jan 01 14:59:08 CET 2019"
    },
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoyOCwiZXhwIjoxNTE4NjE4NTQ4fQ.jXuKq_qBIbosI7apGwpHQLCAJQpMR2Vp52wy4Y_KLT8"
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
    "title": "pepito",
    "description": "pepito de la pepito de ta race",
    "company": "pppppeeeeeeeepito",
    "startDate":"2018-12",
    "endDate": "2016-1"

}

``` 

### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
{
    "experience": {
        "experience_id": 2,
        "endDate": "Mon Feb 01 14:59:08 CET 2016",
        "description": "pepito de la pepito de ta race",
        "company": "pppppeeeeeeeepito",
        "title": "pepito",
        "startDate": "Tue Jan 01 14:59:08 CET 2019"
    },
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoyOCwiZXhwIjoxNTE4NjE4NTQ4fQ.jXuKq_qBIbosI7apGwpHQLCAJQpMR2Vp52wy4Y_KLT8"
}
  ```

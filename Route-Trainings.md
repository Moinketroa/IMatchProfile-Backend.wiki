Location : [URL-server]/api/trainings

#  [POST] 

_Ajouter une formation_

## Request : 
 ```json
{
          "end_date": "yyyy-MM",
          "description": "string",
          "institute": "string",
          "title": "string",
          "start_date": "yyyy-MM"
}

``` 

### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
  {
    "training": {
        "endDate": "string",
        "training_id": "idtraining",
        "description": "string",
        "institute": "string",
        "title": "string",
        "startDate": "string"
    },
    "token": "token"
  }
  ```

#  [DELETE] {training_id} 

Supprimer une formation


### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
{
    "token": "token"
}
  ```

#  [PUT] {training_id} 

Modifier une formation


### Header:
  ``` Authorization = "Bearer {token}"```

## Request : 
 ```json
{
          "end_date": "yyyy-MM",
          "description": "string",
          "institute": "string",
          "title": "string",
          "start_date": "yyyy-MM"
}

``` 

## Response:
### 201 Created
  ```json
 {
    "training": {
        "endDate": "string",
        "training_id": "idtraining",
        "description": "string",
        "institute": "string",
        "title": "string",
        "startDate": "string"
    },
    "token": "token"
  }
 ```



Location : [URL-server]/api/matching

#  [GET] {job_id}

_Ajouter une compétence (pour un candidat)_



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

Location : [URL-server]/api/matching

#  [GET] /job_id

_Ajouter une compétence (pour un candidat)_



### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
  {
    "candidate": {
        "candidate_id": 33,
        "firstname": "string",
        "lastname": "string",
        "visibility": true,
        "user_id": 45,
        "company": "string",
        "email": "string-emailFormat",
        "description": "string",
        "title": "string",
        "photoUrl": "string-urlFormat",
        "trainings": [
            {
                "end_date": "2018-01-18 12:02:13",
                "training_id": 1,
                "description": "string",
                "institute": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            },
            {
                "end_date": "2018-01-18 12:02:13",
                "training_id": 2,
                "description": "string",
                "institute": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            }
        ],
        "experiences": [
            {
                "experience_id": 1,
                "end_date": "2018-01-18 12:02:13",
                "description": "string",
                "company": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            },
            {
                "experience_id": 2,
                "end_date": "2018-01-18 12:02:13",
                "description": "string",
                "company": "string",
                "title": "string",
                "start_date": "2018-01-18 12:02:13"
            }
        ],
        "skills": [
            {
                "skill_id": 2,
                "title": "string"
            },
            {
                "skill_id": 1,
                "title": "string"
            },
            {
                "skill_id": 3,
                "title": "string"
            }
        ],
        "medias": [
            {
                "path": "string-urlFormat",
		"filename": "string",
                "media_id": 2
            },
            {
                "path": "string-urlFormat",
		"filename": "string",
                "media_id": 1
            }
        ]
    },
    "token": "tokenstring"
}
  ```

Location : [URL-server]/api/matching

#  [GET] /job_id

-Matching Job with Candidates-



### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
  [
    {
        "firstname": "string",
        "role": "C",
        "visibility": true,
        "trainings": [
            {
                "end_date": "date",
                "training_id": "id",
                "description": "string",
                "institute": "string",
                "title": "string",
                "start_date": "date"
            }
        ],
        "description": "",
        "title": "",
        "experiences": [
            {
                "experience_id": "id",
                "end_date": "date",
                "description": "string",
                "company": "string",
                "title": "string",
                "start_date": "date"
            }
        ],
        "lastname": "string",
        "candidate_id": "id",
        "skills": [
            {
                "skill_id": "id",
                "title": "string"
            },
            {
                "skill_id": "id",
                "title": "string"
            }
        ],
        "photoUrl": "string",
        "medias": [],
        "user_id": "id",
        "company": "string",
        "email": "string"
    },
  
    {
        "firstname": "string",
        "role": "C",
        "visibility": true,
        "trainings": [
            {
                "end_date": "date",
                "training_id": "id",
                "description": "string",
                "institute": "string",
                "title": "string",
                "start_date": "date"
            }
        ],
        "description": "",
        "title": "",
        "experiences": [
            {
                "experience_id": "id",
                "end_date": "date",
                "description": "string",
                "company": "string",
                "title": "string",
                "start_date": "date"
            }
        ],
        "lastname": "string",
        "candidate_id": "id",
        "skills": [
            {
                "skill_id": "id",
                "title": "string"
            },
            {
                "skill_id": "id",
                "title": "string"
            }
        ],
        "photoUrl": "string",
        "medias": [],
        "user_id": "id",
        "company": "string",
        "email": "string"
    },
   
    {
        "firstname": "string",
        "role": "C",
        "visibility": true,
        "trainings": [
            {
                "end_date": "date",
                "training_id": "id",
                "description": "string",
                "institute": "string",
                "title": "string",
                "start_date": "date"
            }
        ],
        "description": "",
        "title": "",
        "experiences": [
            {
                "experience_id": "id",
                "end_date": "date",
                "description": "string",
                "company": "string",
                "title": "string",
                "start_date": "date"
            }
        ],
        "lastname": "string",
        "candidate_id": "id",
        "skills": [
            {
                "skill_id": "id",
                "title": "string"
            },
            {
                "skill_id": "id",
                "title": "string"
            }
        ],
        "photoUrl": "string",
        "medias": [],
        "user_id": "id",
        "company": "string",
        "email": "string"
    },
   
    {
        "firstname": "string",
        "role": "C",
        "visibility": true,
        "trainings": [
            {
                "end_date": "date",
                "training_id": "id",
                "description": "string",
                "institute": "string",
                "title": "string",
                "start_date": "date"
            }
        ],
        "description": "",
        "title": "",
        "experiences": [
            {
                "experience_id": "id",
                "end_date": "date",
                "description": "string",
                "company": "string",
                "title": "string",
                "start_date": "date"
            }
        ],
        "lastname": "string",
        "candidate_id": "id",
        "skills": [
            {
                "skill_id": "id",
                "title": "string"
            },
            {
                "skill_id": "id",
                "title": "string"
            }
        ],
        "photoUrl": "string",
        "medias": [],
        "user_id": "id",
        "company": "string",
        "email": "string"
    }
   
]
  ```
#  [GET] 

-Matching Candidates with Job-



### Header:
  ``` Authorization = "Bearer {token}"```

## Response:
### 201 Created
  ```json
    [
    {
        "visibility": "bool",
        "jod_id": "id",
        "description": "String",
        "recruiter_id": "id",
        "title": "string",
        "create_date": "date"
    },
    {
        "visibility": "bool",
        "jod_id": "id",
        "description": "String",
        "recruiter_id": "id",
        "title": "string",
        "create_date": "date"
    }
]
```
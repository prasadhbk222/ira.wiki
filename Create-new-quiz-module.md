# Add a quiz module to the course

Add a quiz module to the course if the course belongs to the logged-in instructor.

**URL:** `/api/instructor/course/:courseId/module/quiz`

**URL Parameters** : `courseId=[integer]` where `courseId` is the ID of the course to which module needs to be added.

**Method:** `POST`

**Authorization required:** Yes

**Content-Type:** `application/json`

**Request**
```json
{

    "title": "Module 1",
    "questions": [{
        "content": "what is your name",
        "options": [{
            "content": "option 1 Nikhil",
            "isCorrect": false
        }, {
            "content": "option 2 Prasad",
            "isCorrect": true
        }]
    }, {
        "content": "Which course you want to take",
        "options": [{
            "content": "option 1 AOA",
            "isCorrect": true
        }, {
            "content": "option 2 NN",
            "isCorrect": false
        }]
    }]
}
```



## Success Response

### Condition: If everything goes well and the quiz module is created.

**Code** : `201 Created`

**Example:**

```json
{
    "ID": 13,
    "CreatedAt": "2022-03-29T12:41:30.253096172-04:00",
    "UpdatedAt": "2022-03-29T12:41:30.253096172-04:00",
    "DeletedAt": null,
    "title": "Module 1",
    "type": "quiz",
    "isPrivate": true,
    "courseId": 1,
    "Video": {
        "ID": 0,
        "CreatedAt": "0001-01-01T00:00:00Z",
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "DeletedAt": null,
        "url": "",
        "moduleId": 0
    },
    "Quiz": {
        "ID": 12,
        "CreatedAt": "2022-03-29T12:41:31.153142728-04:00",
        "UpdatedAt": "2022-03-29T12:41:31.153142728-04:00",
        "DeletedAt": null,
        "moduleId": 13,
        "numOfQuestions": 2,
        "questions": [
            {
                "ID": 15,
                "CreatedAt": "2022-03-29T12:41:31.22327997-04:00",
                "UpdatedAt": "2022-03-29T12:41:31.22327997-04:00",
                "DeletedAt": null,
                "quizId": 12,
                "content": "what is your name",
                "options": [
                    {
                        "ID": 25,
                        "CreatedAt": "2022-03-29T12:41:31.293017553-04:00",
                        "UpdatedAt": "2022-03-29T12:41:31.293017553-04:00",
                        "DeletedAt": null,
                        "questionId": 15,
                        "content": "option 1 Nikhil",
                        "isCorrect": false
                    },
                    {
                        "ID": 26,
                        "CreatedAt": "2022-03-29T12:41:31.362770571-04:00",
                        "UpdatedAt": "2022-03-29T12:41:31.362770571-04:00",
                        "DeletedAt": null,
                        "questionId": 15,
                        "content": "option 2 Prasad",
                        "isCorrect": true
                    }
                ]
            },
            {
                "ID": 16,
                "CreatedAt": "2022-03-29T12:41:31.428961561-04:00",
                "UpdatedAt": "2022-03-29T12:41:31.428961561-04:00",
                "DeletedAt": null,
                "quizId": 12,
                "content": "Which course you want to take",
                "options": [
                    {
                        "ID": 27,
                        "CreatedAt": "2022-03-29T12:41:31.49818678-04:00",
                        "UpdatedAt": "2022-03-29T12:41:31.49818678-04:00",
                        "DeletedAt": null,
                        "questionId": 16,
                        "content": "option 1 AOA",
                        "isCorrect": true
                    },
                    {
                        "ID": 28,
                        "CreatedAt": "2022-03-29T12:41:31.568019588-04:00",
                        "UpdatedAt": "2022-03-29T12:41:31.568019588-04:00",
                        "DeletedAt": null,
                        "questionId": 16,
                        "content": "option 2 NN",
                        "isCorrect": false
                    }
                ]
            }
        ]
    }
}

```

## Error Responses

### Condition: If the input request does not satisfy data constraints.

**Code:** `400 Bad Request`

**Example:**
```json
{
    "error": "incorrect parameters"
}
```

### Condition: If the JWT-token is not present in the request headers.

**Code:** `401 Unauthorized`

**Example:**
```json
{
    "error": "token not found"
}
```

### Condition: If the JWT-token is expired.

**Code:** `401 Unauthorized`

**Example:**
```json
{
    "error": "user unauthorized"
}
```




### Condition: If the course Id does not exist or does not belong to the logged-in instructor.

**Code:** `404 Bad Request`

**Example:**
```json
{
    "error": "course not found"
}
```

### Condition: Unknown error.

**Code:** `500 Internal Server Error`

**Example:**
```json
{
    "error": "internal server error"
}
```
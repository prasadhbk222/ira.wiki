# Get module details

Returns the course module details for the valid course id and module id.

**URL:** `/courses/:courseId/module/:moduleId`

**URL Parameters** : `courseId=[integer]` where `courseId` is the ID of the course and `moduleId=[integer]` where `moduleId` is the ID of the module which needs to be retrieved.

**Method:** `GET`

**Authorization required:** Yes

## Success Response

### Condition: If everything goes well and video module details are returned.

**Code** : `200 Ok`

**Example:**

```json
{
    "module": {
        "ID": 1,
        "CreatedAt": "2022-03-29T14:14:27.192313455-04:00",
        "UpdatedAt": "2022-03-29T14:14:27.192313455-04:00",
        "DeletedAt": null,
        "title": "My first video",
        "type": "video",
        "isPrivate": true,
        "courseId": 1,
        "video": {
            "ID": 1,
            "CreatedAt": "2022-03-29T14:14:27.198598076-04:00",
            "UpdatedAt": "2022-03-29T14:14:27.198598076-04:00",
            "DeletedAt": null,
            "key": "xyz@abc.com/1/20220329141424_correctFile.mkv",
            "moduleId": 1
        },
        "quiz": {
            "ID": 0,
            "CreatedAt": "0001-01-01T00:00:00Z",
            "UpdatedAt": "0001-01-01T00:00:00Z",
            "DeletedAt": null,
            "moduleId": 0,
            "numOfQuestions": 0,
            "Questions": null
        }
    },
    "presignedUrl": "https://ira-elearning-platform.s3.us-east-1.amazonaws.com/xyz%40abc.com/1/20220329141424_correctFile.mkv?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIARYGCJUBUKQYHD3XU%2F20220329%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20220329T221816Z&X-Amz-Expires=900&X-Amz-SignedHeaders=host&x-id=GetObject&X-Amz-Signature=8cdaa1078772a83f4c1f53dac5f4b9fca5661dc9358a822051a80e9506779a5a"
}
```

### Condition: If everything goes well and quiz module details are returned.

**Code** : `200 Ok`

**Example:**

```json
{
    "ID": 3,
    "CreatedAt": "2022-03-29T15:59:30.720816273-04:00",
    "UpdatedAt": "2022-03-29T15:59:30.720816273-04:00",
    "DeletedAt": null,
    "title": "My first quiz",
    "type": "quiz",
    "isPrivate": true,
    "courseId": 1,
    "video": {
        "ID": 0,
        "CreatedAt": "0001-01-01T00:00:00Z",
        "UpdatedAt": "0001-01-01T00:00:00Z",
        "DeletedAt": null,
        "key": null,
        "moduleId": 0
    },
    "quiz": {
        "ID": 1,
        "CreatedAt": "2022-03-29T15:59:30.724672313-04:00",
        "UpdatedAt": "2022-03-29T15:59:30.724672313-04:00",
        "DeletedAt": null,
        "moduleId": 3,
        "numOfQuestions": 2,
        "Questions": [
            {
                "ID": 1,
                "CreatedAt": "2022-03-29T15:59:30.728504683-04:00",
                "UpdatedAt": "2022-03-29T15:59:30.728504683-04:00",
                "DeletedAt": null,
                "quizId": 1,
                "content": "Question no 1",
                "options": [
                    {
                        "ID": 1,
                        "CreatedAt": "2022-03-29T15:59:30.73140761-04:00",
                        "UpdatedAt": "2022-03-29T15:59:30.73140761-04:00",
                        "DeletedAt": null,
                        "questionId": 1,
                        "content": "Que 1 Option 1",
                        "isCorrect": true
                    },
                    {
                        "ID": 2,
                        "CreatedAt": "2022-03-29T15:59:30.735281479-04:00",
                        "UpdatedAt": "2022-03-29T15:59:30.735281479-04:00",
                        "DeletedAt": null,
                        "questionId": 1,
                        "content": "Que 1 Option 2",
                        "isCorrect": false
                    }
                ]
            },
            {
                "ID": 2,
                "CreatedAt": "2022-03-29T15:59:30.738947724-04:00",
                "UpdatedAt": "2022-03-29T15:59:30.738947724-04:00",
                "DeletedAt": null,
                "quizId": 1,
                "content": "Question no 2",
                "options": [
                    {
                        "ID": 3,
                        "CreatedAt": "2022-03-29T15:59:30.744589346-04:00",
                        "UpdatedAt": "2022-03-29T15:59:30.744589346-04:00",
                        "DeletedAt": null,
                        "questionId": 2,
                        "content": "Que 2 Option 1",
                        "isCorrect": false
                    },
                    {
                        "ID": 4,
                        "CreatedAt": "2022-03-29T15:59:30.747562509-04:00",
                        "UpdatedAt": "2022-03-29T15:59:30.747562509-04:00",
                        "DeletedAt": null,
                        "questionId": 2,
                        "content": "Que 2 Option 2",
                        "isCorrect": true
                    },
                    {
                        "ID": 5,
                        "CreatedAt": "2022-03-29T15:59:30.751027907-04:00",
                        "UpdatedAt": "2022-03-29T15:59:30.751027907-04:00",
                        "DeletedAt": null,
                        "questionId": 2,
                        "content": "Que 2 Option 3",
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

### Condition: If the course with course id is not present.

**Code:** `404 Not Found`

**Example:**
```json
{
    "error": "course id not found"
}
```

### Condition: If the module with module id is not present for the course.

**Code:** `404 Not Found`

**Example:**
```json
{
    "error": "module id not found"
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
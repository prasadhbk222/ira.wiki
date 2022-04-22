# Get course details

Returns the course details for the course with a valid course id.

**URL:** `/api/courses/:courseId`

**URL Parameters** : `courseId=[integer]` where `courseId` is the ID of the course to which module needs to be added.

**Method:** `GET`

**Authorization required:** No

## Success Response

### Condition: If everything goes well and course details are returned.

**Code** : `200 Ok`

**Example:**

```json
{
    "ID": 1,
    "CreatedAt": "2022-03-29T14:12:29.767771669-04:00",
    "UpdatedAt": "2022-03-29T14:12:29.767771669-04:00",
    "DeletedAt": null,
    "title": "My first course",
    "description": null,
    "isPublished": true,
    "publishedAt": null,
    "instructorId": 1,
    "modules": [
        {
            "ID": 1,
            "CreatedAt": "2022-03-29T14:14:27.192313455-04:00",
            "UpdatedAt": "2022-03-29T14:14:27.192313455-04:00",
            "DeletedAt": null,
            "title": "My first video",
            "type": "video",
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
                "ID": 0,
                "CreatedAt": "0001-01-01T00:00:00Z",
                "UpdatedAt": "0001-01-01T00:00:00Z",
                "DeletedAt": null,
                "moduleId": 0,
                "numOfQuestions": 0,
                "Questions": null
            }
        },
        {
            "ID": 2,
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
                "ID": 0,
                "CreatedAt": "0001-01-01T00:00:00Z",
                "UpdatedAt": "0001-01-01T00:00:00Z",
                "DeletedAt": null,
                "moduleId": 0,
                "numOfQuestions": 0,
                "Questions": null
            }
        }
    ]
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

### Condition: If the course with course id is not present.

**Code:** `404 Not Found`

**Example:**
```json
{
    "error": "course id not found"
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
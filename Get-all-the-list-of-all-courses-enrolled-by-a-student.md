# Check if the student is enrolled in a particular course

Returns json with isEnrolled parameter as True or False

**URL:** `student/courses`

**Method:** `GET`

**Authorization required:** Yes

## Success Response


### Condition: If student is enrolled in some courses

**Code** : `200 Ok`

**Example:**

```json
{
    "courses": [
        {
            "ID": 1,
            "CreatedAt": "2022-02-21T18:57:52.136246883-05:00",
            "UpdatedAt": "2022-02-21T19:00:30.266110218-05:00",
            "DeletedAt": null,
            "title": "SE",
            "description": "welcome!",
            "isPublished": false,
            "publishedAt": null,
            "instructorId": 1,
            "Enrollments": null,
            "Modules": null
        },
        {
            "ID": 2,
            "CreatedAt": "2022-02-23T16:48:26.772784446-05:00",
            "UpdatedAt": "2022-03-04T23:58:49.248346849-05:00",
            "DeletedAt": null,
            "title": "DBI",
            "description": "updated description",
            "isPublished": false,
            "publishedAt": null,
            "instructorId": 3,
            "Enrollments": null,
            "Modules": null
        },
        {
            "ID": 3,
            "CreatedAt": "2022-02-23T16:48:34.753837183-05:00",
            "UpdatedAt": "2022-03-04T23:22:59.020143257-05:00",
            "DeletedAt": null,
            "title": "Neural",
            "description": "welcome! This is Neural Networks Course",
            "isPublished": false,
            "publishedAt": null,
            "instructorId": 3,
            "Enrollments": null,
            "Modules": null
        }
        
    ]
}

```

## Error Responses

### Condition: If the input request url has course which has not created.

**Code:** `404 not found`

**Example:**
```json
{
    "error": "course not found"
}
```
### Condition: If the email of the student is not present

**Code:** `404 not found`

**Example:**
```json
{
    "error": "student not found"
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

### Condition: Unknown error.

**Code:** `500 Internal Server Error`

**Example:**
```json
{
    "error": "internal server error"
}
```
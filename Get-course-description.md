# Get the description of the course for the instructor 

Returns json  with course details

**URL:** `/api/instructor/course/<courseId>/description`

**Method:** `GET`

**Authorization required:** Yes

## Success Response




### Condition: when instructor gets course description
**Code** : `200 Ok`

**Example:**

```json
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
### Condition: If the instructor and course doesnot match.

**Code:** `401 Unauthorized`

**Example:**
```json
{
    "error": "Unauthorised access for this course"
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
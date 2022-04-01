# Enroll a student into a particular course 

Returns json with Enrollment details

**URL:** `student/course/:courseId/enroll`

**Method:** `POST`

**Authorization required:** Yes

## Success Response

### Condition: If student enrolls in the course 

**Code** : `200 Ok`

**Example:**

```json
{
    "ID": 0,
    "CreatedAt": "2022-03-29T19:08:02.952073342-04:00",
    "UpdatedAt": "2022-03-29T19:08:02.952073342-04:00",
    "DeletedAt": null,
    "studentId": 12,
    "courseId": 4,
    "Enrolled_on": "0001-01-01T00:00:00Z"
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
### Condition: If the student is already registered into the course.

**Code:** `400 not found`

**Example:**
```json
{
    "error": "Already Registered"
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
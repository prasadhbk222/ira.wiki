# Check if the student is enrolled in a particular course

Returns json with isEnrolled parameter as True or False

**URL:** `student/course/:courseId/enroll`

**Method:** `GET`

**Authorization required:** Yes

## Success Response

### Condition: If Student is Enrolled in the course

**Code** : `200 Ok`

**Example:**

```json
{
    "isEnrolled": true
}

```
### Condition: If Student is not Enrolled in the course

**Code** : `200 Ok`

**Example:**

```json
{
    "isEnrolled": false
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
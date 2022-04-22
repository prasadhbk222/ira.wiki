# Create a course

Create a course corresponding to the logged-in instructor.

**URL:** `/api/instructor/course/`

**Method:** `POST`

**Authorization required:** Yes

**Content-Type:** `application/json`

**Data constraints:**

```json
{
    "title": "String with minimum length 1"
}
```

**Example:**

```json
{
    "title": "My First Course"
}
```

## Success Response

### Condition: If everything goes well and the course is created.

**Code** : `201 Created`

**Example:**

```json
{
    "ID": 1,
    "CreatedAt": "2022-03-29T16:40:00.762424068-04:00",
    "UpdatedAt": "2022-03-29T16:40:00.762424068-04:00",
    "DeletedAt": null,
    "title": "My first course",
    "description": null,
    "isPublished": false,
    "publishedAt": null,
    "instructorId": 1,
    "modules": null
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

### Condition: Unknown error.

**Code:** `500 Internal Server Error`

**Example:**
```json
{
    "error": "internal server error"
}
```
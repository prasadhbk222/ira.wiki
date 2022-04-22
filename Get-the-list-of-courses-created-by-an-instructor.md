# Get the list of courses created by an instructor

Returns the list of courses (published and unpublished) created by the logged-in instructor.

**URL:** `/api/instructor/courses`

**Method:** `GET`

**Authorization required:** Yes

## Success Response

### Condition: If everything goes well and a list of the courses created by an instructor is returned.

**Code** : `200 Ok`

**Example:**

```json
{
    "courses": {
        "published": [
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
                "modules": null
            }
        ],
        "unpublished": [
            {
                "ID": 2,
                "CreatedAt": "2022-03-29T16:40:00.762424068-04:00",
                "UpdatedAt": "2022-03-29T16:40:00.762424068-04:00",
                "DeletedAt": null,
                "title": "My second course",
                "description": null,
                "isPublished": false,
                "publishedAt": null,
                "instructorId": 1,
                "modules": null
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

### Condition: Unknown error.

**Code:** `500 Internal Server Error`

**Example:**
```json
{
    "error": "internal server error"
}
```
# Create an instructor account

Creates an instructor account if the account for that instructor does not already exist. Each email ID can have only one instructor account.

**URL:** `/api/instructor/register/`

**Method:** `POST`

**Authorization required:** No

**Content-Type:** `application/json`

**Data constraints:**

```json
{
    "email": "Valid email ID format",
    "password": "Minimum length of 8 characters"
}
```

**Example:**

```json
{
    "email": "abc@xyz.com",
    "password": "12345678"
}
```

## Success Response

### Condition: If everything goes well and the instructor account is created.

**Code** : `201 Created`

**Example:**

```json
{
    "ID": 1,
    "CreatedAt": "2022-03-28T18:24:07.829382631-04:00",
    "UpdatedAt": "2022-03-28T18:24:07.829382631-04:00",
    "DeletedAt": null,
    "email": "xyz@abc.com"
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

### Condition: If the instructor account already exists.

**Code:** `400 Bad Request`

**Example:**
```json
{
    "error": "user with email already exists"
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
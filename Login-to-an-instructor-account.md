# Login to an instructor account

Logins to an instructor account and returns the JWT-token if the account is present.

**URL:** `/api/instructor/login/`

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
    "token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2NDg1OTM2NDUsInN1YiI6Im5tLnNhb2ppQGdtYWlsLmNvbSIsImVtYWlsIjoibm0uc2FvamlAZ21haWwuY29tIn0.nyy89NsAqHWmBnY6Tb0sc30RcGvLm3BswR6VfoQ1_3w1638XMUnAKuZ0TjPkcMIeB-oGGLIHpMDZjmVrxP3RFQ"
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

### Condition: If the instructor account does not exists.

**Code:** `404 Not Found`

**Example:**
```json
{
    "error": "user not found"
}
```
### Condition: If the password does not match the registered instructor's password.

**Code:** `401 Unauthorized`

**Example:**
```json
{
    "error": "wrong password"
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
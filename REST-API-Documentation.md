## Instructor Registration
### Endpoint
`"http://localhost:8080" + "/instructor/register"`
### Request
Method: `POST`

Fields:
| Elements | Type | Required |
| -------- | ---- | -------- |
| Email | Text | True |
| Password | Text | True |

Example:
```
{
    "email": "abc@xyz.com",
    "password": "12345678"
}
```
Response:
Possible status: `200`, `400`, `500`

## Instructor Login
### Endpoint
`"http://localhost:8080" + "/instructor/login"`
### Request
Method: `POST`

Fields:
| Elements | Type | Required |
| -------- | ---- | -------- |
| Email | Text | True |
| Password | Text | True |

Example:
```
{
    "email": "abc@xyz.com",
    "password": "12345678"
}
```
Response:
Possible status: `200`, `400`, `500`

## Student Registration
### Endpoint
`"http://localhost:8080" + "/student/register"`
### Request
Method: `POST`

Fields:
| Elements | Type | Required |
| -------- | ---- | -------- |
| Email | Text | True |
| Password | Text | True |

Example:
```
{
    "email": "abc@xyz.com",
    "password": "12345678"
}
```
Response:
Possible status: `200`, `400`, `500`

## Student Login
### Endpoint
`"http://localhost:8080" + "/student/login"`
### Request
Method: `POST`

Fields:
| Elements | Type | Required |
| -------- | ---- | -------- |
| Email | Text | True |
| Password | Text | True |

Example:
```
{
    "email": "abc@xyz.com",
    "password": "12345678"
}
```
Response:
Possible status: `200`, `400`, `500`

## Course Creation
### Endpoint
`"http://localhost:8080" + "/course"`
### Request
Method: `POST`

Fields:
| Elements | Type | Required |
| -------- | ---- | -------- |
| Title | Text | True |

Example:
```
{
    "title": "My first course"
}
```
Response:
Possible status: `200`, `400`, `500`

## Get instructor course description
### Endpoint
`"http://localhost:8080" + "/instructor/course/:courseId/description"`
### Request
Method: `GET`

Response:
Possible status: `200`, `400`, `500`

## Update instructor course description
### Endpoint
`"http://localhost:8080" + "/instructor/course/:courseId/description"`
### Request
Method: `PUT`

Fields:
| Elements | Type | Required |
| -------- | ---- | -------- |
| Description | Text | True |

Example:
```
{
    "description": "My first course description"
}
```

Response:
Possible status: `200`, `400`, `500`


## Get student course enrollment status
### Endpoint
`"http://localhost:8080" + "/student/course/:courseId/enroll"`
### Request
Method: `GET`

Response:
Possible status: `200`, `400`, `500`


## Enroll student in a course
### Endpoint
`"http://localhost:8080" + "/student/course/:courseId/enroll"`
### Request
Method: `POST`

Response:
Possible status: `200`, `400`, `500`


## Get the list of courses enrolled by a student
### Endpoint
`"http://localhost:8080" + "/student/courses"`
### Request
Method: `GET`

Response:
Possible status: `200`, `400`, `500`


## Get all available courses
### Endpoint
`"http://localhost:8080" + "/courses"`
### Request
Method: `GET`

Response:
Possible status: `200`, `400`, `500`
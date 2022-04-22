# Get the list of all courses

Returns the list of all courses (published) available for students to enroll.

**URL:** `/api/courses`

**Method:** `GET`

**Authorization required:** No

## Success Response

### Condition: If everything goes well and a list of all courses available to enroll is retrieved.

**Code** : `200 Ok`

**Example:**

```json
{
    "courses": [
        {
            "ID": 1,
            "CreatedAt": "2022-03-29T23:11:30.510395975-04:00",
            "UpdatedAt": "2022-03-29T23:11:30.80831566-04:00",
            "DeletedAt": null,
            "title": "Pants directional 1080p",
            "description": "Aut sed sed ipsum ut nihil. Aut ipsum nemo. Itaque cum quam officia tempore soluta. Aut sint et ullam sunt amet exercitationem est est. Ut beatae quidem molestiae beatae. Magnam quisquam fugiat nesciunt.\n \rQuo qui nisi reiciendis. Minus iusto earum modi ut odio. Maxime distinctio hic molestiae ratione vitae.\n \rNulla non officiis eaque ut. Sed facere tempore ut at voluptatem minima autem ipsam earum. Delectus est non sunt qui. Non deleniti ratione et architecto molestias quisquam nemo. Exercitationem corrupti excepturi veniam ullam iste inventore.",
            "isPublished": true,
            "publishedAt": null,
            "instructorId": 7,
            "modules": null
        }
    ]
}
```

## Error Responses

**Code:** `500 Internal Server Error`

**Example:**
```json
{
    "error": "internal server error"
}
```
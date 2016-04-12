# Structure

This API deals with `Enrollment` records in the `enrollments` table. The structure of an `Enrollment` record roughly follows this structure (subject to change):

- **id:** the identifier of the enrollment record
- **lesson_id:** the corresponding lesson for which the student is enrolled.
- **student_id:** a user (student, by business logic) who is enrolled in the given lesson
- **current_module:** the module which the student has yet to complete in the lesson
- **complete:** whether or not the lesson, as a whole, has been completed
- **created_at** & **updated_at:** self-explanatory timestamps.

# API Endpoints

Enrollment records are not usually exposed directly as a resource, but are used as a means by which we can get the lessons for which a student is enrolled. Note that the structure of these objects closely resembles, but is not equivalent to, the `Pond\Lesson` model structure. The following endpoints are valid given proper headers and bodies:

## User's Enrolled Lessons Collection

### `GET /api/users/{user_id}/enrolled`
Retrieves the list of lessons in which the referenced user is enrolled.

**Parameters:** 
- `user_id` is either:
 - the related user's ID, or
 - the string `me`, for the token-bearing user

**Request:**
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

**Response:**
- **Case:** Good Input
```
HTTP/1.1 200 OK
```
```json
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "name": "Test",
            "published": true,
            "created_at": null,
            "updated_at": null,
            "creator": {
                "id": 1,
                "email": "mail@me.com",
                "name": "Teacher Name",
                "validated": true,
                "is_teacher": true,
                "is_student": false
            },
            "pivot": {
                "student_id": 1,
                "lesson_id": 1
            }
        }
    ],
    "message": "Here are this user's enrolled lessons"
}
```
- **Case:** Not authenticated
```
HTTP/1.1 401 Unauthorized
```
- **Case:** Given user does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidUser",
    "message": "User not found."
}
```

## Lesson's Enrolled Students Collection

### `POST /api/lessons/{lesson_id}/students`
Enrolls student(s) in a lesson. Requires the authenticated user to be the authoring teacher and for the target user(s) to be of student type.

**Parameters:** 
- `lesson_id` is the ID of the Lesson

**Request:**
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

```json
{
    "emails": ["student1@mail.com", "student2@mail.com"]
}
```

**Response:**
- **Case:** Good Input - `emails` is an array of one or more valid email addresses which belong to users who are students, and authenticated user is the authoring teacher.
```
HTTP/1.1 200 OK
```
- **Case:** At least one user is already enrolled
```
HTTP/1.1 409 Conflict
```
- **Case:** Not authenticated
```
HTTP/1.1 401 Unauthorized
```
- **Case:** At least one user does not exist
```
HTTP/1.1 404 Not Found
```
**Nota Bene:** any one of these breaking cases _should_ rollback the batch enrollment transaction, i.e. if the Request contains an array of fifty user emails and the fiftieth email is invalid, the first 49 users _should not_ be enrolled, as an attempt to retry after fixing the email would otherwise result in the `Conflict` case.
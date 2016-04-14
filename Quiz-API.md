# API Endpoints

## Quizzes Collection for a Lesson

### `POST /api/lessons/{lesson_id}/quizzes`
Creates a new quiz in the quizzes collection for a lesson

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
            "created_at": null,
            "updated_at": null,
            
        }
    ],
    "message": "You have started a new quiz."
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
## Individual quizzes

### `GET /api/lessons/{lesson_id}/quizzes/{quiz_id}`
Retrieves a specific quiz for a lesson
```
HTTP/1.1 200 OK
```
```json
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "created_at": null,
            "updated_at": null,
            
        }
    ],
    "message": "Here is the quiz."
}
```
### `PUT /api/lessons/{lesson_id}/quizzes/{quiz_id}`
Update a specific quiz.
```
HTTP/1.1 200 OK
```
```json
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "created_at": null,
            "updated_at": "just now",
            
        }
    ],
    "message": "The quiz has been updated."
}
```
### `DELETE /api/lessons/{lesson_id}/quizzes/{quiz_id}
Delete a specific quiz.
```
HTTP/1.1 200 OK
```
```json
{
    "status": "success",
    "data": [],
    "message": "The quiz has been deleted."
}
```

 


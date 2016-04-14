# API Endpoints

## Quizzes Collection for a Lesson

### `POST /api/lessons/{lesson_id}/quizzes`
Creates a new quiz in the quizzes collection for a lesson

**Parameters:** 
- lesson_id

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
- **Case:** Given lesson does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidLesson",
    "message": "Lesson not found."
}
```
## Individual quizzes

### `GET /api/lessons/{lesson_id}/quizzes/{quiz_id}`
Retrieves a specific quiz for a lesson
**Parameters:** 
- lesson_id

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
    "message": "Here is the quiz."
}
```
```
- **Case:** Not authenticated
```
HTTP/1.1 401 Unauthorized
```
- **Case:** Given lesson does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidLesson",
    "message": "Lesson not found."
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
### `DELETE /api/lessons/{lesson_id}/quizzes/{quiz_id}`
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

## Questions for a quiz
### `POST /api/lessons/{lesson_id}/quizzes/{quiz_id}/questions/{question_id}`
Create a new question for a quiz.
```
HTTP/1.1 200 OK
```
```json
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "quiz_id":1,
            "text":"What is the square root of infinity?",
            "created_at": null,
            "updated_at": null,
            
        }
    ],
    "message": "The question has been added."
}
```


 


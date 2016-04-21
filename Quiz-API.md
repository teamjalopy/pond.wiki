# API Endpoints

## Questions for a Quiz

### `POST /api/lessons/{lesson_id}/quizzes/{module_id}/questions`
Make a new question for a quiz of a lesson. Receives the text of the question.

**Parameters:** 
- lesson_id
- module_id

**Request:**
- `Content-Type: application/json`
- `Authorization: Bearer <token>`
```json
{
    "text": "What is the square root of infinity?"
}
```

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
            "quiz_id": 1,
            "text": "What is the square root of infinity?",
            "created_at": "0000-00-00",
            "updated_at": "0000-00-00"
            
        }
    ],
    "message": "Question successfully created."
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
- **Case:** Given quiz does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidQuiz",
    "message": "Quiz not found."
}
```

### `PUT /api/lessons/{lesson_id}/quizzes/{module_id}/questions/{question_id}`
Modify a question in a quiz. Can update the text of the question.

**Parameters:** 
- lesson_id
- module_id
- question_id

**Request:**
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

```json
{
    "text": "What is the character that indicates a variable?"
}
```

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
            "quiz_id": 1,
            "text": "What is the character that indicates a variable?",
            "created_at": "0000-00-00",
            "updated_at": "just now"
            
        }
    ],
    "message": "Question successfully updated."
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
- **Case:** Given quiz does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidQuiz",
    "message": "Quiz not found."
}
```

- **Case:** Given question does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidQuestion",
    "message": "Question not found."
}
```

### `DELETE /api/lessons/{lesson_id}/quizzes/{module_id}/questions/{question_id}`
Remove a question in a quiz.

**Parameters:** 
- lesson_id
- module_id
- question_id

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
    "data": {},
    "message": "Question successfully deleted."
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
- **Case:** Given quiz does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidQuiz",
    "message": "Quiz not found."
}
```

- **Case:** Given question does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidQuestion",
    "message": "Question not found."
}
```

### `GET /api/lessons/{lesson_id}/quizzes/{module_id}/questions/{question_id}`
Retrieve a question in a quiz.

**Parameters:** 
- lesson_id
- module_id
- question_id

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
            "quiz_id": 1,
            "text": "What is the character that indicates a variable?",
            "created_at": "0000-00-00",
            "updated_at": "0000-00-00"
            
        }
    ],
    "message": "Here is the requested question."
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
- **Case:** Given quiz does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidQuiz",
    "message": "Quiz not found."
}
```

- **Case:** Given question does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidQuestion",
    "message": "Question not found."
}
```




 

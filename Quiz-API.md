# API Endpoints

## Quizzes Collection for a Lesson

### `POST /api/lessons/{lesson_id}/quizzes`
Creates a new quiz in the quizzes collection for a lesson. Requires user authentication and a valid lesson id.

**Parameters:** 
- lesson_id

**Request:**
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

**Response:**
- **Case:** Good Input
```
HTTP/1.1 201 Created
```
```json
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "created_at": "0000-00-00 00:00:00",
            "updated_at": "0000-00-00 00:00:00"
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
Retrieves a specific quiz for a lesson. Requires authentication and valid lesson/quiz id's.

**Parameters:** 
- lesson_id
- quiz_id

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
    "data": {
            "id": 1,
            "created_at": "0000-00-00 00:00:00",
            "updated_at": "0000-00-00 00:00:00"
    },
    "message": "Here is the requested quiz."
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

### `PUT /api/lessons/{lesson_id}/quizzes/{quiz_id}`
Update a quiz for a lesson

**Parameters:** 
- lesson_id
- quiz_id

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
    "data": {
            "id": 1,
            "created_at": "0000-00-00 00:00:00",
            "updated_at": "0000-00-00 00:00:00"
    },
    "message": "The lesson has been updated."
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

### `DELETE /api/lessons/{lesson_id}/quizzes/{quiz_id}`
Remove a quiz for a lesson

**Parameters:** 
- lesson_id
- quiz_id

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
    "data": [],
    "message": "The lesson has been deleted."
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
## Questions for a Quiz

### `POST /api/lessons/{lesson_id}/quizzes/{quiz_id}/questions`
Make a new question for a quiz of a lesson.

**Parameters:** 
- lesson_id
- quiz_id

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
            "text": "What is the square root of infinity?",
            "created_at": null,
            "updated_at": null,
            
        }
    ],
    "message": "Added a new question."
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

### `POST /api/lessons/{lesson_id}/quizzes/{quiz_id}/questions`
Make a new question for a quiz of a lesson.

**Parameters:** 
- lesson_id
- quiz_id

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
            "text": "What is the square root of infinity?",
            "created_at": null,
            "updated_at": null,
            
        }
    ],
    "message": "Added a new question."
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

### `PUT /api/lessons/{lesson_id}/quizzes/{quiz_id}/questions/{question_id}`
Modify a question in a quiz.

**Parameters:** 
- lesson_id
- quiz_id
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
            "created_at": null,
            "updated_at": "just now",
            
        }
    ],
    "message": "The question has been changed."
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

### `DELETE /api/lessons/{lesson_id}/quizzes/{quiz_id}/questions/{question_id}`
Remove a question in a quiz.

```
HTTP/1.1 200 OK
```
```json
{
    "status": "success",
    "data": [],
    "message": "The question has been deleted."
}
```

### `GET /api/lessons/{lesson_id}/quizzes/{quiz_id}/questions/{question_id}`
Retrieve a question in a quiz.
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
            "created_at": null,
            "updated_at": null,
            
        }
    ],
    "message": "Here is the requested question."
}
```




 

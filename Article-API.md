# API Endpoints

## Articles Collection for a Lesson

### `POST /api/lessons/{lesson_id}/modules`
Creates a new article as part of the modules of a lesson.

**Parameters:** 
- lesson_id

**Request:**
- `Content-Type: application/json`
- `Authorization: Bearer <token>`
```json
{
  "type":"article",
  "name":"Article One",
  "text":"This is the text of the article.",
  "description":"I am describing the description."
}
```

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
            "lesson_id": 1,
            "created_at": "0000-00-00 00:00:00",
            "updated_at": "0000-00-00 00:00:00",
            "id": 1,
            "content":{
                         "name":"Article One",
                         "order": 2,
                         "text":"This is the text of the article.",
                         "description":"I am describing the description of the article."
                      }
        }
    ],
    "message": "You have started a new article."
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
### `GET /api/lessons/{lesson_id}/modules/{module_id}`
Retrieve an article for a lesson. 

**Parameters:** 
- lesson_id
- module_id

**Request:**
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

**Response:**
- **Case:** Good Input
```
HTTP/1.1 201 Received
```
```json
{
    "status": "success",
    "data": [
        {
            "lesson_id": 1,
            "created_at": "0000-00-00 00:00:00",
            "updated_at": "0000-00-00 00:00:00",
            "id": 1,
            "content":{
                         "name":"Article One",
                         "order": 2,
                         "text":"This is the text of the article.",
                         "description":"I am describing the description of the article."
                      }
        }
    ],
    "message": "Here is the requested article."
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
- **Case:** Given article does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidArticle",
    "message": "Article not found."
}
```

### `DELETE /api/lessons/{lesson_id}/modules/{module_id}`
Remove an article for a lesson.

**Parameters:** 
- lesson_id
- module_id

**Request:**
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

**Response:**
- **Case:** Good Input
```
HTTP/1.1 201 Trashed
```
```json
{
    "status": "success",
    "data": {},
    "message": "The article has been deleted."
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
- **Case:** Given article does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidArticle",
    "message": "Article not found."
}
```

### `PUT /api/lessons/{lesson_id}/modules/{module_id}`
Modify an article of a lesson.

**Parameters:** 
- lesson_id
- module_id

**Request:**
- `Content-Type: application/json`
- `Authorization: Bearer <token>`
```json
{
  "type":"article",
  "name":"Name change",
  "text":"This is the changed text.",
  "description":"This is the changed description."
}
```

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
            "lesson_id": 1,
            "created_at": "0000-00-00 00:00:00",
            "updated_at": "0000-00-00 00:00:00",
            "id": 1,
            "content":{
                         "name":"Name change",
                         "order": 2,
                         "text":"This is the changed text.",
                         "description":"This is the changed description."
                      }
        }
    ],
    "message": "You have modified the article."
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
- **Case:** Given article does not exist
```
HTTP/1.1 404 Not Found
```
```json
{
    "status": "error",
    "data": {},
    "type": "InvalidArticle",
    "message": "Article not found."
}
```



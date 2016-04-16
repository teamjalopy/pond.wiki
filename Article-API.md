# API Endpoints

## Articles Collection for a Lesson

### `POST /api/lessons/{lesson_id}/articles`
Creates a new article as part of the modules of a lesson.

**Parameters:** 
- lesson_id

**Request:**
- `Content-Type: application/json`
- `Authorization: Bearer <token>`
```json
{
  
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
            "id": 1,
            "created_at": "0000-00-00 00:00:00",
            "updated_at": "0000-00-00 00:00:00"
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
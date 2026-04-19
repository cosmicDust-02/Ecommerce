# Social Media Web App API - Complete Documentation

## Base URL
```
http://localhost:5000
```

## Authentication
All endpoints marked with 🔒 require JWT token in the Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

---

## 📋 TABLE OF CONTENTS
1. [Authentication](#authentication)
2. [User Management](#user-management)
3. [Posts](#posts)
4. [File Upload](#file-upload)
5. [Error Handling](#error-handling)

---

## 🔐 AUTHENTICATION

### 1. Register New User
**POST** `/auth/register`

**Description:** Create a new user account

**Request Body:**
```json
{
  "email": "user@gmail.com",
  "password": "securePassword123",
  "confirmpass": "securePassword123",
  "firstname": "John",
  "lastname": "Doe"
}
```

**Response (200 OK):**
```json
{
  "user": {
    "_id": "69e540f6746a613601345016f",
    "email": "user@gmail.com",
    "firstname": "John",
    "lastname": "Doe",
    "isAdmin": false,
    "followers": [],
    "following": [],
    "createdAt": "2025-04-20T10:30:00Z",
    "updatedAt": "2025-04-20T10:30:00Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InVzZXJAZ21haWwuY29tIiwiaWQiOiI2OWU1NDBmNjc0NmE2MTM2MDEzNDUwMTZmIiwiaWF0IjoxNzc2NjMyMDU0fQ.svp1eJ6o3fHtJJUonF0_g1KIYKGMj8UbAcQ4AHLWkpo"
}
```

**Error (400):**
```json
{
  "message": "Please provide all required fields: email, password, firstname, lastname"
}
```

**Error (400):**
```json
{
  "message": "This User already exists!"
}
```

---

### 2. Login User
**POST** `/auth/login`

**Description:** Authenticate user and receive JWT token

**Request Body:**
```json
{
  "email": "user@gmail.com",
  "password": "securePassword123"
}
```

**Response (200 OK):**
```json
{
  "user": {
    "_id": "69e540f6746a613601345016f",
    "email": "user@gmail.com",
    "firstname": "John",
    "lastname": "Doe",
    "isAdmin": false,
    "followers": [],
    "following": [],
    "createdAt": "2025-04-20T10:30:00Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Error (400/404):**
```
Sorry, Please enter the correct email or password!
```

---

## 👥 USER MANAGEMENT

### 3. Get All Users
**GET** `/user`

**Description:** Retrieve list of all users (passwords excluded)

**Response (200 OK):**
```json
[
  {
    "_id": "69e540f6746a613601345016f",
    "email": "user@gmail.com",
    "firstname": "John",
    "lastname": "Doe",
    "isAdmin": false,
    "profilePicture": "url...",
    "followers": ["user2_id", "user3_id"],
    "following": ["user4_id"],
    "createdAt": "2025-04-20T10:30:00Z"
  },
  ...
]
```

---

### 4. Get User by ID
**GET** `/user/{id}`

**Description:** Get specific user profile information

**Path Parameters:**
- `id` (required): MongoDB user ID

**Response (200 OK):**
```json
{
  "_id": "69e540f6746a613601345016f",
  "email": "user@gmail.com",
  "firstname": "John",
  "lastname": "Doe",
  "isAdmin": false,
  "profilePicture": "url...",
  "coverPicture": "url...",
  "about": "Software developer",
  "livesin": "New York",
  "worksAt": "Tech Company",
  "country": "USA",
  "relationship": "single",
  "followers": ["user2_id"],
  "following": ["user3_id"],
  "createdAt": "2025-04-20T10:30:00Z"
}
```

**Error (404):**
```
Please, Try again it is invaild user!
```

---

### 5. Update User Profile 🔒
**PUT** `/user/{id}`

**Description:** Update user information (requires authentication)

**Path Parameters:**
- `id` (required): User ID

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Request Body:**
```json
{
  "_id": "69e540f6746a613601345016f",
  "firstname": "John",
  "lastname": "Doe",
  "password": "newPassword123",
  "profilePicture": "https://example.com/pic.jpg",
  "coverPicture": "https://example.com/cover.jpg",
  "about": "Updated bio",
  "livesin": "Los Angeles",
  "worksAt": "New Company",
  "country": "USA",
  "relationship": "married"
}
```

**Response (200 OK):**
```json
{
  "user": {
    "_id": "69e540f6746a613601345016f",
    "email": "user@gmail.com",
    "firstname": "John",
    "lastname": "Doe",
    "profilePicture": "https://example.com/pic.jpg",
    "about": "Updated bio",
    "createdAt": "2025-04-20T10:30:00Z",
    "updatedAt": "2025-04-20T11:00:00Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Error (403):**
```
Access Denied! You can only update your own profile
```

---

### 6. Delete User 🔒
**DELETE** `/user/{id}`

**Description:** Delete user account (can only delete own account or admin)

**Path Parameters:**
- `id` (required): User ID to delete

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Request Body:**
```json
{
  "_id": "69e540f6746a613601345016f",
  "currentUserAdminStatus": false
}
```

**Response (200 OK):**
```
User deleted successfully
```

**Error (403):**
```
Access Denied! You can only update your own profile
```

---

### 7. Follow User 🔒
**PUT** `/user/{id}/follow`

**Description:** Follow another user (cannot follow yourself)

**Path Parameters:**
- `id` (required): ID of user to follow

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Request Body:**
```json
{
  "_id": "69e540f6746a613601345016f"
}
```

**Response (200 OK):**
```
User Followed!
```

**Error (403):**
```
Action forbidden
```

or

```
User is Already followed by you
```

---

### 8. Unfollow User 🔒
**PUT** `/user/{id}/unfollow`

**Description:** Unfollow a user (cannot unfollow yourself)

**Path Parameters:**
- `id` (required): ID of user to unfollow

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Request Body:**
```json
{
  "_id": "69e540f6746a613601345016f"
}
```

**Response (200 OK):**
```
User Unfollowed!
```

**Error (403):**
```
Action forbidden
```

or

```
User is not followed by you
```

---

## 📝 POSTS

### 9. Create Post
**POST** `/post`

**Description:** Create a new post with description and optional image

**Request Body:**
```json
{
  "userId": "69e540f6746a613601345016f",
  "desc": "This is my first post!",
  "image": "https://example.com/image.jpg"
}
```

**Response (200 OK):**
```json
{
  "_id": "69e540f6746a613601345016g",
  "userId": "69e540f6746a613601345016f",
  "desc": "This is my first post!",
  "image": "https://example.com/image.jpg",
  "likes": [],
  "createdAt": "2025-04-20T11:00:00Z",
  "updatedAt": "2025-04-20T11:00:00Z"
}
```

---

### 10. Get Post by ID
**GET** `/post/{id}`

**Description:** Retrieve a specific post

**Path Parameters:**
- `id` (required): Post ID

**Response (200 OK):**
```json
{
  "_id": "69e540f6746a613601345016g",
  "userId": "69e540f6746a613601345016f",
  "desc": "This is my first post!",
  "image": "https://example.com/image.jpg",
  "likes": ["user2_id", "user3_id"],
  "createdAt": "2025-04-20T11:00:00Z"
}
```

---

### 11. Update Post
**PUT** `/post/{id}`

**Description:** Update post (can only update own posts)

**Path Parameters:**
- `id` (required): Post ID

**Request Body:**
```json
{
  "userId": "69e540f6746a613601345016f",
  "desc": "Updated post content",
  "image": "https://example.com/new-image.jpg"
}
```

**Response (200 OK):**
```
Post Updated Successfully!
```

**Error (403):**
```
Action forbidden
```

---

### 12. Delete Post
**DELETE** `/post/{id}`

**Description:** Delete a post (can only delete own posts)

**Path Parameters:**
- `id` (required): Post ID

**Request Body:**
```json
{
  "userId": "69e540f6746a613601345016f"
}
```

**Response (200 OK):**
```
Post deleted Successfully!
```

**Error (403):**
```
Action forbidden
```

---

### 13. Like/Unlike Post
**PUT** `/post/{id}/like_dislike`

**Description:** Toggle like status on post. If already liked, removes like. If not liked, adds like.

**Path Parameters:**
- `id` (required): Post ID

**Request Body:**
```json
{
  "userId": "69e540f6746a613601345016f"
}
```

**Response (200 OK):**
```
Post liked.
```

or

```
Post unliked.
```

---

### 14. Get User Timeline
**GET** `/post/{id}/timeline`

**Description:** Get all posts from user and users they follow, sorted by newest first

**Path Parameters:**
- `id` (required): User ID

**Response (200 OK):**
```json
[
  {
    "_id": "69e540f6746a613601345016g",
    "userId": "69e540f6746a613601345016f",
    "desc": "Post from someone I follow",
    "likes": ["user2_id"],
    "createdAt": "2025-04-20T11:30:00Z"
  },
  {
    "_id": "69e540f6746a613601345016h",
    "userId": "69e540f6746a613601345016f",
    "desc": "My own post",
    "likes": [],
    "createdAt": "2025-04-20T11:00:00Z"
  }
]
```

---

## 📤 FILE UPLOAD

### 15. Upload File
**POST** `/upload`

**Description:** Upload image or video file

**Headers:**
```
Content-Type: multipart/form-data
```

**Form Data:**
- `file` (required): File binary
- `name` (required): Filename

**Response (200 OK):**
```
File Upload Successfully
```

**Example using cURL:**
```bash
curl -X POST http://localhost:5000/upload \
  -F "file=@/path/to/file.jpg" \
  -F "name=profile_pic"
```

**Example using fetch:**
```javascript
const formData = new FormData();
formData.append('file', fileInput.files[0]);
formData.append('name', 'profile_pic');

fetch('http://localhost:5000/upload', {
  method: 'POST',
  body: formData
})
.then(response => response.json())
.then(data => console.log(data));
```

---

## ⚠️ ERROR HANDLING

### Common Error Responses

**400 Bad Request:**
```json
{
  "message": "Invalid request parameters"
}
```

**403 Forbidden:**
```json
{
  "message": "Access denied"
}
```

**404 Not Found:**
```json
{
  "message": "Resource not found"
}
```

**500 Internal Server Error:**
```json
{
  "message": "Internal server error"
}
```

---

## 🔑 JWT Token Structure

The JWT token returned contains:
```json
{
  "email": "user@gmail.com",
  "id": "69e540f6746a613601345016f",
  "iat": 1776632054
}
```

**Token Validity:** Tokens never expire in this implementation (consider adding expiration for production)

---

## 📚 TESTING WITH POSTMAN

1. **Import Swagger File:**
   - Open Postman
   - Click "Import"
   - Select `swagger.json` from the project

2. **Setup Authorization:**
   - Create environment variable: `jwt_token`
   - After login/register, copy token and set in environment
   - Use `{{jwt_token}}` in Authorization headers

3. **Test Workflow:**
   ```
   1. POST /auth/register (create user)
   2. POST /auth/login (get token)
   3. GET /user (list all users)
   4. PUT /user/{id} (update profile)
   5. POST /post (create post)
   6. PUT /post/{id}/like_dislike (like post)
   7. GET /post/{id}/timeline (view timeline)
   ```

---

## 🔄 Required .env Variables

```env
PORT=5000
MONGO_DB=mongodb://localhost:27017/ecom2
JWT_SECRET=supersecretkey
```

---

## 📞 Support

For API issues or questions, check:
- Backend console logs
- MongoDB connection status
- JWT token validity
- User authentication status

Generated: April 20, 2025
Version: 1.0.0

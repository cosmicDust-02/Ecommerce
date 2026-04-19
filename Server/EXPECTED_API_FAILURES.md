# Social Media App - Expected API Failures & Test Cases

## Overview
This document lists all endpoints that are **expected to fail** under specific conditions. Use these scenarios to validate your automated testing framework.

---

## 🔴 AUTHENTICATION ENDPOINTS

### 1. POST `/auth/register` - EXPECTED FAILURES

#### ❌ Failure Case 1.1: Duplicate Email
**Status Code:** `400 Bad Request`
```json
Request Body:
{
  "email": "existing@gmail.com",
  "password": "password123",
  "firstname": "John",
  "lastname": "Doe"
}

Response:
{
  "message": "This User already exists!"
}
```
**Why:** Email field has unique constraint in MongoDB. Same email cannot be registered twice.

---

#### ❌ Failure Case 1.2: Missing Required Fields
**Status Code:** `400 Bad Request`
```json
Request Body:
{
  "email": "user@gmail.com",
  "password": "password123"
  // Missing firstname and lastname
}

Response:
{
  "message": "Please provide all required fields: email, password, firstname, lastname"
}
```
**Why:** Backend validates all 4 fields are required. Controller explicitly checks this.

---

#### ❌ Failure Case 1.3: Empty Password
**Status Code:** `400 Bad Request`
```json
Request Body:
{
  "email": "user@gmail.com",
  "password": "",
  "firstname": "John",
  "lastname": "Doe"
}

Response:
{
  "message": "Please provide all required fields: email, password, firstname, lastname"
}
```
**Why:** Password validation checks for non-empty value.

---

#### ❌ Failure Case 1.4: Invalid Email Format (Optional - No validation in code)
**Status Code:** `200 OK` ⚠️ WILL SUCCEED
```json
Request Body:
{
  "email": "invalid-email",
  "password": "password123",
  "firstname": "John",
  "lastname": "Doe"
}
```
**Why:** Backend doesn't validate email format. Will create user even with invalid email.

---

### 2. POST `/auth/login` - EXPECTED FAILURES

#### ❌ Failure Case 2.1: User Not Found
**Status Code:** `404 Not Found`
```json
Request Body:
{
  "email": "nonexistent@gmail.com",
  "password": "password123"
}

Response:
"Sorry, Please enter the correct email or password!"
```
**Why:** `UserModel.findOne({ email })` returns null when user doesn't exist.

---

#### ❌ Failure Case 2.2: Wrong Password
**Status Code:** `400 Bad Request`
```json
Request Body:
{
  "email": "user@gmail.com",
  "password": "wrongpassword"
}

Response:
"Sorry, Please enter the correct email or password!"
```
**Why:** bcrypt.compare() returns false when password doesn't match hash.

---

#### ❌ Failure Case 2.3: Missing Email Field
**Status Code:** `500 Internal Server Error`
```json
Request Body:
{
  "password": "password123"
}

Response:
{
  "message": "Cannot read property 'email' of undefined"
}
```
**Why:** Code destructures `{ email, password }` without null check. If missing, causes TypeError.

---

---

## 🔴 USER MANAGEMENT ENDPOINTS

### 3. GET `/user/{id}` - EXPECTED FAILURES

#### ❌ Failure Case 3.1: Invalid MongoDB ObjectId
**Status Code:** `500 Internal Server Error`
```
URL: /user/invalidid123
Response:
{
  "Cast to ObjectId failed for value \"invalidid123\" at path \"_id\""
}
```
**Why:** MongoDB throws casting error for invalid ObjectId format. Backend doesn't validate ID format before query.

---

#### ❌ Failure Case 3.2: User Not Found
**Status Code:** `404 Not Found`
```
URL: /user/507f1f77bcf86cd799439011
Response:
"Please, Try again it is invaild user!"
```
**Why:** `UserModel.findById(id)` returns null for non-existent IDs.

---

### 4. PUT `/user/{id}` - UPDATE PROFILE - EXPECTED FAILURES

#### ❌ Failure Case 4.1: Missing JWT Token
**Status Code:** `401 Unauthorized` (implicit - authMiddleWare fails)
```
Headers: (no Authorization header)
Response:
{
  "message": "Cannot read property 'split' of undefined"
}
```
**Why:** AuthMiddleWare tries to split authorization header without null check.

---

#### ❌ Failure Case 4.2: ID Mismatch (Unauthorized Update)
**Status Code:** `403 Forbidden`
```json
Path: /user/user_123_id
Request Body:
{
  "_id": "different_user_456_id",
  "firstname": "Hacker"
}

Response:
"Access Denied! You can only update your own profile"
```
**Why:** Code checks `if (id === _id)`. If they don't match, user can't update.

---

#### ❌ Failure Case 4.3: Invalid ObjectId in Path
**Status Code:** `500 Internal Server Error`
```
Path: /user/invalidid
Request Body:
{
  "_id": "invalidid",
  "firstname": "John"
}

Response:
{
  "Cast to ObjectId failed..."
}
```
**Why:** MongoDB can't cast invalid ID format.

---

### 5. DELETE `/user/{id}` - EXPECTED FAILURES

#### ❌ Failure Case 5.1: User Not Authorized
**Status Code:** `403 Forbidden`
```json
Path: /user/user_123_id
Request Body:
{
  "_id": "different_user_456_id",
  "currentUserAdminStatus": false
}

Response:
"Access Denied! You can only update your own profile"
```
**Why:** Code checks `if (_id === id || currentUserAdminStatus)`. Only account owner or admin can delete.

---

#### ❌ Failure Case 5.2: Non-existent User ID
**Status Code:** `200 OK` ⚠️ SUCCEEDS ANYWAY
```
Path: /user/507f1f77bcf86cd799439011
Request Body:
{
  "_id": "507f1f77bcf86cd799439011",
  "currentUserAdminStatus": false
}

Response:
"User deleted successfully"
```
**Why:** `findByIdAndDelete()` doesn't throw error for non-existent ID. Silently succeeds.

---

### 6. PUT `/user/{id}/follow` - EXPECTED FAILURES

#### ❌ Failure Case 6.1: Follow Yourself
**Status Code:** `403 Forbidden`
```json
Path: /user/user_123_id/follow
Request Body:
{
  "_id": "user_123_id"
}

Response:
"Action forbidden"
```
**Why:** Code explicitly checks `if (_id === id)` and rejects.

---

#### ❌ Failure Case 6.2: Already Following User
**Status Code:** `403 Forbidden`
```json
Path: /user/user_456_id/follow
Request Body:
{
  "_id": "user_123_id"
}

Response:
"User is Already followed by you"
```
**Why:** Code checks `if (!followUser.followers.includes(_id))`. If already following, rejects.

---

#### ❌ Failure Case 6.3: User to Follow Doesn't Exist
**Status Code:** `500 Internal Server Error`
```
Path: /user/nonexistent_id/follow
Request Body:
{
  "_id": "user_123_id"
}

Response:
{
  "Cannot read property 'followers' of null"
}
```
**Why:** `UserModel.findById(id)` returns null. Code tries to access `.followers` on null.

---

### 7. PUT `/user/{id}/unfollow` - EXPECTED FAILURES

#### ❌ Failure Case 7.1: Unfollow Yourself
**Status Code:** `403 Forbidden`
```json
Path: /user/user_123_id/unfollow
Request Body:
{
  "_id": "user_123_id"
}

Response:
"Action forbidden"
```
**Why:** Same validation as follow - can't unfollow yourself.

---

#### ❌ Failure Case 7.2: Not Following User
**Status Code:** `403 Forbidden`
```json
Path: /user/user_456_id/unfollow
Request Body:
{
  "_id": "user_123_id"
}

Response:
"User is not followed by you"
```
**Why:** Code checks `if (followUser.followers.includes(_id))`. If not following, rejects.

---

#### ❌ Failure Case 7.3: User Doesn't Exist
**Status Code:** `500 Internal Server Error`
```
Path: /user/nonexistent_id/unfollow
Response:
{
  "Cannot read property 'followers' of null"
}
```
**Why:** No null check after `findById()`.

---

---

## 🔴 POST ENDPOINTS

### 8. POST `/post` - CREATE POST - EXPECTED FAILURES

#### ❌ Failure Case 8.1: Missing userId
**Status Code:** `500 Internal Server Error`
```json
Request Body:
{
  "desc": "My post",
  "image": "url..."
}

Response:
{
  "message": "User does not exist"
}
```
**Why:** UserModel schema requires userId. Save fails validation.

---

#### ❌ Failure Case 8.2: Invalid userId (User Doesn't Exist)
**Status Code:** `500 Internal Server Error` (silent fail)
```json
Request Body:
{
  "userId": "nonexistent_user_id",
  "desc": "My post"
}

Response:
{
  "message": "Post created successfully"
}
```
**Why:** Backend doesn't validate if userId exists before creating post. Post created orphaned.

---

### 9. GET `/post/{id}` - EXPECTED FAILURES

#### ❌ Failure Case 9.1: Invalid Post ID Format
**Status Code:** `500 Internal Server Error`
```
URL: /post/invalidid
Response:
{
  "Cast to ObjectId failed for value \"invalidid\""
}
```
**Why:** MongoDB casting error on invalid ObjectId.

---

#### ❌ Failure Case 9.2: Post Doesn't Exist
**Status Code:** `200 OK` ⚠️ WITH NULL DATA
```
URL: /post/507f1f77bcf86cd799439011
Response:
null
```
**Why:** `findById()` returns null but code doesn't check. Returns null instead of 404.

---

### 10. PUT `/post/{id}` - UPDATE POST - EXPECTED FAILURES

#### ❌ Failure Case 10.1: Not Post Owner
**Status Code:** `403 Forbidden`
```json
Path: /post/post_123_id
Request Body:
{
  "userId": "different_user_id",
  "desc": "Updated content"
}

Response:
"Action forbidden"
```
**Why:** Code checks `if (post.userId === userId)`. Only owner can update.

---

#### ❌ Failure Case 10.2: Post Doesn't Exist
**Status Code:** `500 Internal Server Error`
```
Path: /post/nonexistent_id
Request Body:
{
  "userId": "user_123_id",
  "desc": "Updated"
}

Response:
{
  "Cannot read property 'userId' of null"
}
```
**Why:** No null check after `findById()`.

---

### 11. DELETE `/post/{id}` - EXPECTED FAILURES

#### ❌ Failure Case 11.1: Not Post Owner
**Status Code:** `403 Forbidden`
```json
Path: /post/post_123_id
Request Body:
{
  "userId": "different_user_id"
}

Response:
"Action forbidden"
```
**Why:** Only post owner can delete.

---

#### ❌ Failure Case 11.2: Post Doesn't Exist
**Status Code:** `500 Internal Server Error`
```
Path: /post/nonexistent_id
Response:
{
  "Cannot read property 'userId' of null"
}
```
**Why:** No null check for deleted post.

---

### 12. PUT `/post/{id}/like_dislike` - EXPECTED FAILURES

#### ❌ Failure Case 12.1: Post Doesn't Exist
**Status Code:** `500 Internal Server Error`
```
Path: /post/nonexistent_id
Request Body:
{
  "userId": "user_123_id"
}

Response:
{
  "Cannot read property 'likes' of null"
}
```
**Why:** No null check after `findById()`.

---

#### ❌ Failure Case 12.2: Invalid Post ID
**Status Code:** `500 Internal Server Error`
```
Path: /post/invalidid/like_dislike
Response:
{
  "Cast to ObjectId failed..."
}
```

---

### 13. GET `/post/{id}/timeline` - EXPECTED FAILURES

#### ❌ Failure Case 13.1: Invalid User ID
**Status Code:** `500 Internal Server Error`
```
Path: /post/invalidid/timeline
Response:
{
  "Invalid ObjectId"
}
```
**Why:** `new mongoose.Types.ObjectId(userId)` throws on invalid format.

---

#### ❌ Failure Case 13.2: User Doesn't Exist
**Status Code:** `200 OK` ⚠️ RETURNS EMPTY ARRAY
```
Path: /post/507f1f77bcf86cd799439011/timeline
Response:
[]
```
**Why:** Aggregation completes but returns empty array. No error thrown.

---

---

## 🔴 FILE UPLOAD ENDPOINT

### 14. POST `/upload` - EXPECTED FAILURES

#### ❌ Failure Case 14.1: No File Provided
**Status Code:** `500 Internal Server Error`
```
Form Data: (no file)
Response:
{
  "message": "file is required"
}
```
**Why:** Multer middleware throws error when file missing.

---

#### ❌ Failure Case 14.2: No Filename Provided
**Status Code:** `200 OK` ⚠️ UPLOAD SUCCEEDS
```
Form Data:
  file: <file_binary>
  name: (empty)

Response:
"File Upload Successfully"
```
**Why:** Backend doesn't validate name field. Multer uses empty string as filename.

---

#### ❌ Failure Case 14.3: Upload Directory Doesn't Exist
**Status Code:** `500 Internal Server Error`
```
Response:
{
  "ENOENT: no such file or directory"
}
```
**Why:** Destination `"public/images"` must exist. No auto-creation in multer config.

---

---

## 📊 SUMMARY TABLE

| Endpoint | Total Failure Cases | Critical Issues |
|----------|-------------------|-----------------|
| POST /auth/register | 3 | Duplicate email, missing fields |
| POST /auth/login | 3 | User not found, wrong password |
| GET /user/{id} | 2 | Invalid ID, not found returns 404 |
| PUT /user/{id} | 3 | Auth required, ID mismatch, invalid ID |
| DELETE /user/{id} | 2 | Not authorized, silent success on missing user |
| PUT /user/{id}/follow | 3 | Self-follow, already following, user not found |
| PUT /user/{id}/unfollow | 3 | Self-unfollow, not following, user not found |
| POST /post | 2 | Missing userId, orphaned posts |
| GET /post/{id} | 2 | Invalid ID, returns null instead of 404 |
| PUT /post/{id} | 2 | Not owner, post not found |
| DELETE /post/{id} | 2 | Not owner, post not found |
| PUT /post/{id}/like_dislike | 2 | Post not found, invalid ID |
| GET /post/{id}/timeline | 2 | Invalid user ID, missing user |
| POST /upload | 3 | No file, no name, missing directory |
| **TOTAL** | **36 test cases** | **8 critical null-check issues** |

---

## 🔥 CRITICAL BUGS TO FIX

### High Priority (500 errors from null checks):
1. **AuthMiddleWare** - No null check for authorization header
2. **User Update/Delete** - No null check when user not found
3. **Post CRUD** - No null checks when post not found
4. **Follow/Unfollow** - No null check when user not found
5. **Timeline** - Should return 404 for missing user

### Medium Priority (Validation):
1. **Register** - No email format validation
2. **Login** - No field validation
3. **Post Creation** - No userId existence validation

### Low Priority (Silent failures):
1. **Delete User** - Succeeds even if user doesn't exist
2. **Timeline** - Returns empty array instead of 404
3. **Upload** - No validation for name field

---

## Testing Strategy for Your Startup

1. **Run all 36 test cases** and verify expected failures
2. **Verify error status codes** match documentation
3. **Check for unhandled null references** (500 errors)
4. **Validate error messages** are consistent
5. **Test authentication workflow** - register → login → protected endpoints
6. **Test authorization** - ensure users can't modify others' data
7. **Test edge cases** - empty strings, invalid IDs, missing required fields


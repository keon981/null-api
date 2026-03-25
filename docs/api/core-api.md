# Core API

## 1. Authentication

### POST - `/api/user/register`

**Head**

| name         | Type   | Required | Description  | Field |
| ------------ | ------ | -------- | ------------ | ----- |
| Content-Type | string | true     | application/json | --- |

**Body**

| name     | Type   | Required | Description          | Field |
| -------- | ------ | -------- | -------------------- | ----- |
| username | string | true     | Unique username      | ---   |
| password | string | true     | Min 8 characters     | ---   |
| email    | string | false    | User email address   | ---   |

**Body Example**

```json
{
  "username": "johndoe",
  "password": "securepass123",
  "email": "john@example.com"
}
```

**Success Response**

| name    | Type    | Required | Description                    | Field |
| ------- | ------- | -------- | ------------------------------ | ----- |
| success | boolean | true     | `true`                         |       |
| message | string  | true     | Registration result message    |       |
| data    | Object  | true     | User object without password   |       |
|     id  | integer | true     | User ID                        |       |
|     username    | string  | true  | Username                |       |
|     display_name | string | true  | Display name           |       |
|     role       | integer | true   | User role              |       |
|     status     | integer | true   | Account status         |       |
|     email      | string  | true   | Email address          |       |

**Success Example**

```json
{
  "success": true,
  "message": "user registered successfully",
  "data": {
    "id": 1,
    "username": "johndoe",
    "display_name": "johndoe",
    "role": 1,
    "status": 1,
    "email": "john@example.com"
  }
}
```

**Error Response**

| Code | Status               | Description                        |     |
| ---- | -------------------- | ---------------------------------- | --- |
| 400  | Bad Request          | Username already exists            |     |
| 422  | Unprocessable Entity | Validation error (e.g. password < 8 chars) |     |

**Error 400 Example**

```json
{
  "success": false,
  "message": "username already exists"
}
```

**Error 422 Example**

```json
{
  "success": false,
  "message": "validation error",
  "errors": ["password must be at least 8 characters"]
}
```

---

### POST - `/api/user/login`

**Head**

| name         | Type   | Required | Description      | Field |
| ------------ | ------ | -------- | ---------------- | ----- |
| Content-Type | string | true     | application/json | ---   |

**Body**

| name     | Type   | Required | Description | Field |
| -------- | ------ | -------- | ----------- | ----- |
| username | string | true     | Username    | ---   |
| password | string | true     | Password    | ---   |

**Body Example**

```json
{
  "username": "johndoe",
  "password": "securepass123"
}
```

**Success Response**

| name           | Type    | Required | Description              | Field |
| -------------- | ------- | -------- | ------------------------ | ----- |
| success        | boolean | true     | `true`                   |       |
| message        | string  | true     | Login result message     |       |
| data           | Object  | true     |                          |       |
|     token      | string  | true     | JWT token                |       |
|     user       | Object  | true     | User object              |       |
|         id     | integer | true     | User ID                  |       |
|         username     | string  | true  | Username           |       |
|         display_name | string  | true  | Display name       |       |
|         role         | integer | true  | User role          |       |
|         status       | integer | true  | Account status     |       |
|         email        | string  | true  | Email address      |       |
|         quota        | integer | true  | Total quota        |       |
|         used_quota   | integer | true  | Used quota         |       |
|         group        | string  | true  | User group         |       |

**Success Example**

```json
{
  "success": true,
  "message": "login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 1,
      "username": "johndoe",
      "display_name": "johndoe",
      "role": 1,
      "status": 1,
      "email": "john@example.com",
      "quota": 500000,
      "used_quota": 1200,
      "group": "default"
    }
  }
}
```

**Error Response**

| Code | Status    | Description                    |     |
| ---- | --------- | ------------------------------ | --- |
| 400  | Bad Request | Wrong username or password   |     |
| 403  | Forbidden   | Account disabled             |     |

**Error 400 Example**

```json
{
  "success": false,
  "message": "wrong username or password"
}
```

**Error 403 Example**

```json
{
  "success": false,
  "message": "account has been disabled"
}
```

---

### GET - `/api/user/logout`

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token | ---   |

**Param**

_No parameters._

**Param Example**

```
/api/user/logout
```

**Success Response**

| name    | Type    | Required | Description           | Field |
| ------- | ------- | -------- | --------------------- | ----- |
| success | boolean | true     | `true`                |       |
| message | string  | true     | Logout result message |       |

**Success Example**

```json
{
  "success": true,
  "message": "logged out"
}
```

**Error Response**

| Code | Status       | Description  |     |
| ---- | ------------ | ------------ | --- |
| 401  | Unauthorized | Not authenticated |     |

**Error 401 Example**

```json
{
  "success": false,
  "message": "unauthorized"
}
```

---

## 2. User Management

### GET - `/api/user/self`

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token | ---   |

**Param**

_No parameters._

**Param Example**

```
/api/user/self
```

**Success Response**

| name           | Type    | Required | Description          | Field |
| -------------- | ------- | -------- | -------------------- | ----- |
| success        | boolean | true     | `true`               |       |
| data           | Object  | true     | Full user object     |       |
|     id         | integer | true     | User ID              |       |
|     username   | string  | true     | Username             |       |
|     display_name | string | true    | Display name         |       |
|     role       | integer | true     | User role            |       |
|     status     | integer | true     | Account status       |       |
|     email      | string  | true     | Email address        |       |
|     quota      | integer | true     | Total quota          |       |
|     used_quota | integer | true     | Used quota           |       |
|     group      | string  | true     | User group           |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "id": 1,
    "username": "johndoe",
    "display_name": "John Doe",
    "role": 1,
    "status": 1,
    "email": "john@example.com",
    "quota": 500000,
    "used_quota": 1200,
    "group": "default"
  }
}
```

**Error Response**

| Code | Status       | Description       |     |
| ---- | ------------ | ----------------- | --- |
| 401  | Unauthorized | Not authenticated |     |

**Error 401 Example**

```json
{
  "success": false,
  "message": "unauthorized"
}
```

---

### GET - `/api/user/`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |

**Param**

| name      | Type    | Required | Description        | Field |
| --------- | ------- | -------- | ------------------ | ----- |
| p         | integer | false    | Page number, default: 1  | ---   |
| page_size | integer | false    | Items per page, default: 20 | --- |

**Param Example**

```
/api/user/?p=1&page_size=20
/api/user/?p=2&page_size=10
```

**Success Response**

| name       | Type     | Required | Description      | Field |
| ---------- | -------- | -------- | ---------------- | ----- |
| success    | boolean  | true     | `true`           |       |
| data       | Object   | true     |                  |       |
|     users  | Object[] | true     | Array of user objects |  |
|     total  | integer  | true     | Total user count |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": 1,
        "username": "admin",
        "display_name": "Admin",
        "role": 100,
        "status": 1,
        "email": "admin@example.com",
        "quota": 0,
        "used_quota": 0,
        "group": "default"
      },
      {
        "id": 2,
        "username": "johndoe",
        "display_name": "John Doe",
        "role": 1,
        "status": 1,
        "email": "john@example.com",
        "quota": 500000,
        "used_quota": 1200,
        "group": "default"
      }
    ],
    "total": 2
  }
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |

**Error 403 Example**

```json
{
  "success": false,
  "message": "insufficient permissions"
}
```

---

### GET - `/api/user/search`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |

**Param**

| name    | Type   | Required | Description           | Field |
| ------- | ------ | -------- | --------------------- | ----- |
| keyword | string | true     | Search keyword        | ---   |
| group   | string | false    | Filter by user group  | ---   |

**Param Example**

```
/api/user/search?keyword=john
/api/user/search?keyword=john&group=default
```

**Success Response**

| name      | Type     | Required | Description          | Field |
| --------- | -------- | -------- | -------------------- | ----- |
| success   | boolean  | true     | `true`               |       |
| data      | Object   | true     |                      |       |
|     users | Object[] | true     | Array of matched users |     |

**Success Example**

```json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": 2,
        "username": "johndoe",
        "display_name": "John Doe",
        "role": 1,
        "status": 1,
        "email": "john@example.com",
        "quota": 500000,
        "used_quota": 1200,
        "group": "default"
      }
    ]
  }
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |

**Error 403 Example**

```json
{
  "success": false,
  "message": "insufficient permissions"
}
```

---

### POST - `/api/user/`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |
| Content-Type  | string | true     | application/json         | ---   |

**Body**

| name         | Type    | Required | Description        | Field |
| ------------ | ------- | -------- | ------------------ | ----- |
| username     | string  | true     | Username           | ---   |
| password     | string  | true     | Password           | ---   |
| display_name | string  | false    | Display name       | ---   |
| role         | integer | false    | User role          | ---   |
| status       | integer | false    | Account status     | ---   |
| email        | string  | false    | Email address      | ---   |
| quota        | integer | false    | Quota allocation   | ---   |
| group        | string  | false    | User group         | ---   |

**Body Example**

```json
{
  "username": "newuser",
  "password": "securepass123",
  "display_name": "New User",
  "role": 1,
  "status": 1,
  "email": "new@example.com",
  "quota": 100000,
  "group": "default"
}
```

**Success Response**

| name    | Type    | Required | Description       | Field |
| ------- | ------- | -------- | ----------------- | ----- |
| success | boolean | true     | `true`            |       |
| data    | Object  | true     | Created user object |     |

**Success Example**

```json
{
  "success": true,
  "data": {
    "id": 3,
    "username": "newuser",
    "display_name": "New User",
    "role": 1,
    "status": 1,
    "email": "new@example.com",
    "quota": 100000,
    "used_quota": 0,
    "group": "default"
  }
}
```

**Error Response**

| Code | Status               | Description            |     |
| ---- | -------------------- | ---------------------- | --- |
| 401  | Unauthorized         | Not authenticated      |     |
| 403  | Forbidden            | Insufficient permissions |   |
| 422  | Unprocessable Entity | Validation error       |     |

**Error 422 Example**

```json
{
  "success": false,
  "message": "validation error",
  "errors": ["username is required"]
}
```

---

### PUT - `/api/user/`

**Head**

| name          | Type   | Required | Description                  | Field |
| ------------- | ------ | -------- | ---------------------------- | ----- |
| Authorization | string | true     | Bearer token (Admin or self) | ---   |
| Content-Type  | string | true     | application/json             | ---   |

**Body**

| name         | Type    | Required | Description        | Field |
| ------------ | ------- | -------- | ------------------ | ----- |
| id           | integer | true     | User ID to update  | ---   |
| display_name | string  | false    | Display name       | ---   |
| password     | string  | false    | New password       | ---   |
| email        | string  | false    | Email address      | ---   |
| quota        | integer | false    | Quota allocation   | ---   |
| group        | string  | false    | User group         | ---   |

**Body Example**

```json
{
  "id": 2,
  "display_name": "John Updated",
  "email": "john_new@example.com"
}
```

**Success Response**

| name    | Type    | Required | Description        | Field |
| ------- | ------- | -------- | ------------------ | ----- |
| success | boolean | true     | `true`             |       |
| data    | Object  | true     | Updated user object |      |

**Success Example**

```json
{
  "success": true,
  "data": {
    "id": 2,
    "username": "johndoe",
    "display_name": "John Updated",
    "role": 1,
    "status": 1,
    "email": "john_new@example.com",
    "quota": 500000,
    "used_quota": 1200,
    "group": "default"
  }
}
```

**Error Response**

| Code | Status               | Description            |     |
| ---- | -------------------- | ---------------------- | --- |
| 401  | Unauthorized         | Not authenticated      |     |
| 403  | Forbidden            | Insufficient permissions |   |
| 404  | Not Found            | User not found         |     |
| 422  | Unprocessable Entity | Validation error       |     |

**Error 404 Example**

```json
{
  "success": false,
  "message": "resource not found"
}
```

---

### DELETE - `/api/user/{id}`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |

**Param**

| name | Type    | Required | Description          | Field |
| ---- | ------- | -------- | -------------------- | ----- |
| id   | integer | true     | User ID (path param) | ---   |

**Param Example**

```
/api/user/3
```

**Success Response**

| name    | Type    | Required | Description            | Field |
| ------- | ------- | -------- | ---------------------- | ----- |
| success | boolean | true     | `true`                 |       |
| message | string  | true     | Deletion result message |      |

**Success Example**

```json
{
  "success": true,
  "message": "user deleted"
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 400  | Bad Request  | Cannot delete self     |     |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |
| 404  | Not Found    | User not found         |     |

**Error 400 Example**

```json
{
  "success": false,
  "message": "cannot delete self"
}
```

---

### POST - `/api/user/manage`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |
| Content-Type  | string | true     | application/json         | ---   |

**Body**

| name   | Type    | Required | Description                                                  | Field |
| ------ | ------- | -------- | ------------------------------------------------------------ | ----- |
| id     | integer | true     | Target user ID                                               | ---   |
| action | string  | true     | Action: `enable` \| `disable` \| `delete` \| `promote` \| `demote` | ---   |

**Body Example**

```json
{
  "id": 2,
  "action": "disable"
}
```

**Success Response**

| name    | Type    | Required | Description          | Field |
| ------- | ------- | -------- | -------------------- | ----- |
| success | boolean | true     | `true`               |       |
| message | string  | true     | Action result message |      |

**Success Example**

```json
{
  "success": true,
  "message": "user has been disabled"
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |
| 404  | Not Found    | User not found         |     |
| 422  | Unprocessable Entity | Invalid action   |     |

**Error 422 Example**

```json
{
  "success": false,
  "message": "validation error",
  "errors": ["invalid action"]
}
```

---

## 3. Channel Management

### GET - `/api/channel/`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |

**Param**

| name      | Type    | Required | Description                | Field |
| --------- | ------- | -------- | -------------------------- | ----- |
| p         | integer | false    | Page number, default: 1    | ---   |
| page_size | integer | false    | Items per page, default: 20 | ---  |
| status    | integer | false    | Filter by channel status   | ---   |
| tag       | string  | false    | Filter by tag              | ---   |

**Param Example**

```
/api/channel/?p=1&page_size=20
/api/channel/?status=1&tag=premium
/api/channel/?p=2&page_size=10&status=1
```

**Success Response**

| name          | Type     | Required | Description             | Field |
| ------------- | -------- | -------- | ----------------------- | ----- |
| success       | boolean  | true     | `true`                  |       |
| data          | Object   | true     |                         |       |
|     channels  | Object[] | true     | Array of channel objects |      |
|     total     | integer  | true     | Total channel count     |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "channels": [
      {
        "id": 1,
        "type": 1,
        "name": "OpenAI Primary",
        "key": "sk-****abcd",
        "base_url": "https://api.openai.com",
        "models": "gpt-4,gpt-3.5-turbo",
        "group": "default",
        "weight": 1,
        "priority": 0,
        "model_mapping": "",
        "auto_ban": 1,
        "tag": "premium",
        "status": 1,
        "balance": 12.50,
        "response_time": 150
      }
    ],
    "total": 1
  }
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |

**Error 403 Example**

```json
{
  "success": false,
  "message": "insufficient permissions"
}
```

---

### GET - `/api/channel/{id}`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |

**Param**

| name | Type    | Required | Description             | Field |
| ---- | ------- | -------- | ----------------------- | ----- |
| id   | integer | true     | Channel ID (path param) | ---   |

**Param Example**

```
/api/channel/1
```

**Success Response**

| name             | Type    | Required | Description                      | Field |
| ---------------- | ------- | -------- | -------------------------------- | ----- |
| success          | boolean | true     | `true`                           |       |
| data             | Object  | true     | Channel object with key masked   |       |
|     id           | integer | true     | Channel ID                       |       |
|     type         | integer | true     | Provider type                    |       |
|     name         | string  | true     | Channel name                     |       |
|     key          | string  | true     | API key (masked)                 |       |
|     base_url     | string  | true     | Base URL                         |       |
|     models       | string  | true     | Comma-separated model names      |       |
|     group        | string  | true     | Channel group                    |       |
|     weight       | integer | true     | Load balancing weight            |       |
|     priority     | integer | true     | Channel priority                 |       |
|     model_mapping | string | true     | JSON model mapping               |       |
|     auto_ban     | integer | true     | Auto-ban on failure              |       |
|     tag          | string  | true     | Channel tag                      |       |
|     status       | integer | true     | Channel status                   |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "id": 1,
    "type": 1,
    "name": "OpenAI Primary",
    "key": "sk-****abcd",
    "base_url": "https://api.openai.com",
    "models": "gpt-4,gpt-3.5-turbo",
    "group": "default",
    "weight": 1,
    "priority": 0,
    "model_mapping": "",
    "auto_ban": 1,
    "tag": "premium",
    "status": 1
  }
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |
| 404  | Not Found    | Channel not found      |     |

**Error 404 Example**

```json
{
  "success": false,
  "message": "resource not found"
}
```

---

### POST - `/api/channel/`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |
| Content-Type  | string | true     | application/json         | ---   |

**Body**

| name          | Type    | Required | Description                      | Field |
| ------------- | ------- | -------- | -------------------------------- | ----- |
| type          | integer | true     | Provider type                    | ---   |
| name          | string  | true     | Channel name                     | ---   |
| key           | string  | true     | API key                          | ---   |
| base_url      | string  | false    | Provider base URL                | ---   |
| models        | string  | false    | Comma-separated model names      | ---   |
| group         | string  | false    | Channel group, default: `default` | ---  |
| weight        | integer | false    | Load balancing weight, default: 0 | ---  |
| priority      | integer | false    | Channel priority, default: 0     | ---   |
| model_mapping | string  | false    | JSON string for model mapping    | ---   |
| auto_ban      | integer | false    | Auto-ban on failure, default: 1  | ---   |
| tag           | string  | false    | Channel tag                      | ---   |

**Body Example**

```json
{
  "type": 1,
  "name": "OpenAI Primary",
  "key": "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "base_url": "https://api.openai.com",
  "models": "gpt-4,gpt-3.5-turbo",
  "group": "default",
  "weight": 1,
  "priority": 0,
  "model_mapping": "{\"gpt-4\": \"gpt-4-0613\"}",
  "auto_ban": 1,
  "tag": "premium"
}
```

**Success Response**

| name    | Type    | Required | Description          | Field |
| ------- | ------- | -------- | -------------------- | ----- |
| success | boolean | true     | `true`               |       |
| data    | Object  | true     | Created channel object |     |

**Success Example**

```json
{
  "success": true,
  "data": {
    "id": 2,
    "type": 1,
    "name": "OpenAI Primary",
    "key": "sk-****xxxx",
    "base_url": "https://api.openai.com",
    "models": "gpt-4,gpt-3.5-turbo",
    "group": "default",
    "weight": 1,
    "priority": 0,
    "model_mapping": "{\"gpt-4\": \"gpt-4-0613\"}",
    "auto_ban": 1,
    "tag": "premium",
    "status": 1
  }
}
```

**Error Response**

| Code | Status               | Description            |     |
| ---- | -------------------- | ---------------------- | --- |
| 401  | Unauthorized         | Not authenticated      |     |
| 403  | Forbidden            | Insufficient permissions |   |
| 422  | Unprocessable Entity | Validation error       |     |

**Error 422 Example**

```json
{
  "success": false,
  "message": "validation error",
  "errors": ["type is required", "name is required", "key is required"]
}
```

---

### PUT - `/api/channel/`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |
| Content-Type  | string | true     | application/json         | ---   |

**Body**

| name          | Type    | Required | Description                      | Field |
| ------------- | ------- | -------- | -------------------------------- | ----- |
| id            | integer | true     | Channel ID to update             | ---   |
| type          | integer | false    | Provider type                    | ---   |
| name          | string  | false    | Channel name                     | ---   |
| key           | string  | false    | API key                          | ---   |
| base_url      | string  | false    | Provider base URL                | ---   |
| models        | string  | false    | Comma-separated model names      | ---   |
| group         | string  | false    | Channel group                    | ---   |
| weight        | integer | false    | Load balancing weight            | ---   |
| priority      | integer | false    | Channel priority                 | ---   |
| model_mapping | string  | false    | JSON string for model mapping    | ---   |
| auto_ban      | integer | false    | Auto-ban on failure              | ---   |
| tag           | string  | false    | Channel tag                      | ---   |

**Body Example**

```json
{
  "id": 1,
  "name": "OpenAI Primary Updated",
  "models": "gpt-4,gpt-4-turbo,gpt-3.5-turbo",
  "weight": 2
}
```

**Success Response**

| name    | Type    | Required | Description           | Field |
| ------- | ------- | -------- | --------------------- | ----- |
| success | boolean | true     | `true`                |       |
| data    | Object  | true     | Updated channel object |      |

**Success Example**

```json
{
  "success": true,
  "data": {
    "id": 1,
    "type": 1,
    "name": "OpenAI Primary Updated",
    "key": "sk-****abcd",
    "base_url": "https://api.openai.com",
    "models": "gpt-4,gpt-4-turbo,gpt-3.5-turbo",
    "group": "default",
    "weight": 2,
    "priority": 0,
    "model_mapping": "",
    "auto_ban": 1,
    "tag": "premium",
    "status": 1
  }
}
```

**Error Response**

| Code | Status               | Description            |     |
| ---- | -------------------- | ---------------------- | --- |
| 401  | Unauthorized         | Not authenticated      |     |
| 403  | Forbidden            | Insufficient permissions |   |
| 404  | Not Found            | Channel not found      |     |
| 422  | Unprocessable Entity | Validation error       |     |

**Error 404 Example**

```json
{
  "success": false,
  "message": "resource not found"
}
```

---

### DELETE - `/api/channel/{id}`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |

**Param**

| name | Type    | Required | Description              | Field |
| ---- | ------- | -------- | ------------------------ | ----- |
| id   | integer | true     | Channel ID (path param)  | ---   |

**Param Example**

```
/api/channel/1
```

**Success Response**

| name    | Type    | Required | Description             | Field |
| ------- | ------- | -------- | ----------------------- | ----- |
| success | boolean | true     | `true`                  |       |
| message | string  | true     | Deletion result message |       |

**Success Example**

```json
{
  "success": true,
  "message": "channel deleted"
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |
| 404  | Not Found    | Channel not found      |     |

**Error 404 Example**

```json
{
  "success": false,
  "message": "resource not found"
}
```

---

### GET - `/api/channel/{id}/test`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |

**Param**

| name | Type    | Required | Description              | Field |
| ---- | ------- | -------- | ------------------------ | ----- |
| id   | integer | true     | Channel ID (path param)  | ---   |

**Param Example**

```
/api/channel/1/test
```

**Success Response**

| name              | Type    | Required | Description                 | Field |
| ----------------- | ------- | -------- | --------------------------- | ----- |
| success           | boolean | true     | `true`                      |       |
| data              | Object  | true     |                             |       |
|     response_time | integer | true     | Response time in ms         |       |
|     model         | string  | true     | Model used for test         |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "response_time": 150,
    "model": "gpt-4"
  }
}
```

**Error Response**

| Code | Status              | Description            |     |
| ---- | ------------------- | ---------------------- | --- |
| 401  | Unauthorized        | Not authenticated      |     |
| 403  | Forbidden           | Insufficient permissions |   |
| 404  | Not Found           | Channel not found      |     |
| 500  | Internal Server Error | Test failed           |     |

**Error 500 Example**

```json
{
  "success": false,
  "message": "channel test failed: connection timeout"
}
```

---

### POST - `/api/channel/update_balance`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |
| Content-Type  | string | true     | application/json         | ---   |

**Body**

| name | Type    | Required | Description          | Field |
| ---- | ------- | -------- | -------------------- | ----- |
| id   | integer | true     | Channel ID           | ---   |

**Body Example**

```json
{
  "id": 1
}
```

**Success Response**

| name         | Type    | Required | Description         | Field |
| ------------ | ------- | -------- | ------------------- | ----- |
| success      | boolean | true     | `true`              |       |
| data         | Object  | true     |                     |       |
|     balance  | number  | true     | Updated balance     |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "balance": 12.50
  }
}
```

**Error Response**

| Code | Status              | Description            |     |
| ---- | ------------------- | ---------------------- | --- |
| 401  | Unauthorized        | Not authenticated      |     |
| 403  | Forbidden           | Insufficient permissions |   |
| 404  | Not Found           | Channel not found      |     |
| 500  | Internal Server Error | Failed to fetch balance |   |

**Error 500 Example**

```json
{
  "success": false,
  "message": "internal server error"
}
```

---

### POST - `/api/channel/batch_delete`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |
| Content-Type  | string | true     | application/json         | ---   |

**Body**

| name | Type      | Required | Description                  | Field |
| ---- | --------- | -------- | ---------------------------- | ----- |
| ids  | integer[] | true     | Array of channel IDs to delete | ---  |

**Body Example**

```json
{
  "ids": [1, 2, 3]
}
```

**Success Response**

| name    | Type    | Required | Description             | Field |
| ------- | ------- | -------- | ----------------------- | ----- |
| success | boolean | true     | `true`                  |       |
| message | string  | true     | Deletion result message |       |

**Success Example**

```json
{
  "success": true,
  "message": "deleted 3 channels"
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |
| 422  | Unprocessable Entity | Validation error |     |

**Error 422 Example**

```json
{
  "success": false,
  "message": "validation error",
  "errors": ["ids is required"]
}
```

---

## 4. Token Management

### GET - `/api/token/`

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token | ---   |

**Param**

| name      | Type    | Required | Description                  | Field |
| --------- | ------- | -------- | ---------------------------- | ----- |
| p         | integer | false    | Page number, default: 1      | ---   |
| page_size | integer | false    | Items per page, default: 20  | ---   |
| status    | integer | false    | Filter by token status       | ---   |

**Param Example**

```
/api/token/?p=1&page_size=20
/api/token/?status=1
/api/token/?p=2&page_size=10&status=1
```

**Success Response**

| name        | Type     | Required | Description                 | Field |
| ----------- | -------- | -------- | --------------------------- | ----- |
| success     | boolean  | true     | `true`                      |       |
| data        | Object   | true     |                             |       |
|     tokens  | Object[] | true     | Array of tokens (key masked) |      |
|     total   | integer  | true     | Total token count           |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "tokens": [
      {
        "id": 1,
        "name": "My Token",
        "key": "sk-****wxyz",
        "status": 1,
        "expired_time": -1,
        "remain_quota": 0,
        "unlimited_quota": true,
        "model_limits_enabled": false,
        "model_limits": "",
        "group": "default",
        "used_quota": 5000,
        "created_time": 1700000000
      }
    ],
    "total": 1
  }
}
```

**Error Response**

| Code | Status       | Description       |     |
| ---- | ------------ | ----------------- | --- |
| 401  | Unauthorized | Not authenticated |     |

**Error 401 Example**

```json
{
  "success": false,
  "message": "unauthorized"
}
```

---

### GET - `/api/token/{id}`

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token | ---   |

**Param**

| name | Type    | Required | Description            | Field |
| ---- | ------- | -------- | ---------------------- | ----- |
| id   | integer | true     | Token ID (path param)  | ---   |

**Param Example**

```
/api/token/1
```

**Success Response**

| name                   | Type    | Required | Description                    | Field |
| ---------------------- | ------- | -------- | ------------------------------ | ----- |
| success                | boolean | true     | `true`                         |       |
| data                   | Object  | true     | Token object                   |       |
|     id                 | integer | true     | Token ID                       |       |
|     name               | string  | true     | Token name                     |       |
|     key                | string  | true     | Token key (masked)             |       |
|     status             | integer | true     | Token status                   |       |
|     expired_time       | integer | true     | Expiration timestamp, -1=never |       |
|     remain_quota       | integer | true     | Remaining quota                |       |
|     unlimited_quota    | boolean | true     | Unlimited quota flag           |       |
|     model_limits_enabled | boolean | true   | Model limits enabled           |       |
|     model_limits       | string  | true     | JSON array of allowed models   |       |
|     group              | string  | true     | Token group                    |       |
|     used_quota         | integer | true     | Used quota                     |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "My Token",
    "key": "sk-****wxyz",
    "status": 1,
    "expired_time": -1,
    "remain_quota": 0,
    "unlimited_quota": true,
    "model_limits_enabled": false,
    "model_limits": "",
    "group": "default",
    "used_quota": 5000,
    "created_time": 1700000000
  }
}
```

**Error Response**

| Code | Status       | Description       |     |
| ---- | ------------ | ----------------- | --- |
| 401  | Unauthorized | Not authenticated |     |
| 404  | Not Found    | Token not found   |     |

**Error 404 Example**

```json
{
  "success": false,
  "message": "resource not found"
}
```

---

### POST - `/api/token/`

**Head**

| name          | Type   | Required | Description      | Field |
| ------------- | ------ | -------- | ---------------- | ----- |
| Authorization | string | true     | Bearer token     | ---   |
| Content-Type  | string | true     | application/json | ---   |

**Body**

| name                  | Type    | Required | Description                              | Field |
| --------------------- | ------- | -------- | ---------------------------------------- | ----- |
| name                  | string  | true     | Token name                               | ---   |
| expired_time          | integer | false    | Expiration timestamp, -1=never           | ---   |
| remain_quota          | integer | false    | Remaining quota, default: 0              | ---   |
| unlimited_quota       | boolean | false    | Unlimited quota flag, default: false     | ---   |
| model_limits_enabled  | boolean | false    | Enable model limits                      | ---   |
| model_limits          | string  | false    | JSON array of allowed models             | ---   |
| group                 | string  | false    | Token group                              | ---   |

**Body Example**

```json
{
  "name": "Production Token",
  "expired_time": -1,
  "remain_quota": 500000,
  "unlimited_quota": false,
  "model_limits_enabled": true,
  "model_limits": "[\"gpt-4\", \"gpt-3.5-turbo\"]",
  "group": "default"
}
```

**Success Response**

| name    | Type    | Required | Description                                  | Field |
| ------- | ------- | -------- | -------------------------------------------- | ----- |
| success | boolean | true     | `true`                                       |       |
| data    | Object  | true     | Token object (full key visible ONLY on create) |     |

**Success Example**

```json
{
  "success": true,
  "data": {
    "id": 2,
    "name": "Production Token",
    "key": "sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "status": 1,
    "expired_time": -1,
    "remain_quota": 500000,
    "unlimited_quota": false,
    "model_limits_enabled": true,
    "model_limits": "[\"gpt-4\", \"gpt-3.5-turbo\"]",
    "group": "default",
    "used_quota": 0,
    "created_time": 1700000000
  }
}
```

**Error Response**

| Code | Status               | Description       |     |
| ---- | -------------------- | ----------------- | --- |
| 401  | Unauthorized         | Not authenticated |     |
| 422  | Unprocessable Entity | Validation error  |     |

**Error 422 Example**

```json
{
  "success": false,
  "message": "validation error",
  "errors": ["name is required"]
}
```

---

### PUT - `/api/token/`

**Head**

| name          | Type   | Required | Description      | Field |
| ------------- | ------ | -------- | ---------------- | ----- |
| Authorization | string | true     | Bearer token     | ---   |
| Content-Type  | string | true     | application/json | ---   |

**Body**

| name                  | Type    | Required | Description                    | Field |
| --------------------- | ------- | -------- | ------------------------------ | ----- |
| id                    | integer | true     | Token ID to update             | ---   |
| name                  | string  | false    | Token name                     | ---   |
| expired_time          | integer | false    | Expiration timestamp, -1=never | ---   |
| remain_quota          | integer | false    | Remaining quota                | ---   |
| unlimited_quota       | boolean | false    | Unlimited quota flag           | ---   |
| model_limits_enabled  | boolean | false    | Enable model limits            | ---   |
| model_limits          | string  | false    | JSON array of allowed models   | ---   |
| status                | integer | false    | Token status                   | ---   |
| group                 | string  | false    | Token group                    | ---   |

**Body Example**

```json
{
  "id": 1,
  "name": "My Token Renamed",
  "remain_quota": 1000000,
  "status": 1
}
```

**Success Response**

| name    | Type    | Required | Description         | Field |
| ------- | ------- | -------- | ------------------- | ----- |
| success | boolean | true     | `true`              |       |
| data    | Object  | true     | Updated token object |      |

**Success Example**

```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "My Token Renamed",
    "key": "sk-****wxyz",
    "status": 1,
    "expired_time": -1,
    "remain_quota": 1000000,
    "unlimited_quota": false,
    "model_limits_enabled": false,
    "model_limits": "",
    "group": "default",
    "used_quota": 5000,
    "created_time": 1700000000
  }
}
```

**Error Response**

| Code | Status               | Description       |     |
| ---- | -------------------- | ----------------- | --- |
| 401  | Unauthorized         | Not authenticated |     |
| 404  | Not Found            | Token not found   |     |
| 422  | Unprocessable Entity | Validation error  |     |

**Error 404 Example**

```json
{
  "success": false,
  "message": "resource not found"
}
```

---

### DELETE - `/api/token/{id}`

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token | ---   |

**Param**

| name | Type    | Required | Description            | Field |
| ---- | ------- | -------- | ---------------------- | ----- |
| id   | integer | true     | Token ID (path param)  | ---   |

**Param Example**

```
/api/token/1
```

**Success Response**

| name    | Type    | Required | Description             | Field |
| ------- | ------- | -------- | ----------------------- | ----- |
| success | boolean | true     | `true`                  |       |
| message | string  | true     | Deletion result message |       |

**Success Example**

```json
{
  "success": true,
  "message": "token deleted"
}
```

**Error Response**

| Code | Status       | Description       |     |
| ---- | ------------ | ----------------- | --- |
| 401  | Unauthorized | Not authenticated |     |
| 404  | Not Found    | Token not found   |     |

**Error 404 Example**

```json
{
  "success": false,
  "message": "resource not found"
}
```

---

## 5. Logs

### GET - `/api/log/`

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token | ---   |

**Param**

| name            | Type    | Required | Description                    | Field |
| --------------- | ------- | -------- | ------------------------------ | ----- |
| p               | integer | false    | Page number, default: 1        | ---   |
| page_size       | integer | false    | Items per page, default: 20    | ---   |
| type            | integer | false    | Filter by log type             | ---   |
| username        | string  | false    | Filter by username             | ---   |
| model_name      | string  | false    | Filter by model name           | ---   |
| channel_id      | integer | false    | Filter by channel ID           | ---   |
| token_id        | integer | false    | Filter by token ID             | ---   |
| start_timestamp | integer | false    | Start time (unix timestamp)    | ---   |
| end_timestamp   | integer | false    | End time (unix timestamp)      | ---   |

**Param Example**

```
/api/log/?p=1&page_size=20
/api/log/?username=johndoe&model_name=gpt-4
/api/log/?start_timestamp=1700000000&end_timestamp=1700100000
/api/log/?channel_id=1&token_id=2&p=1
```

**Success Response**

| name     | Type     | Required | Description          | Field |
| -------- | -------- | -------- | -------------------- | ----- |
| success  | boolean  | true     | `true`               |       |
| data     | Object   | true     |                      |       |
|     logs | Object[] | true     | Array of log entries |       |
|     total | integer | true     | Total log count      |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "logs": [
      {
        "id": 1,
        "user_id": 2,
        "username": "johndoe",
        "channel_id": 1,
        "channel_name": "OpenAI Primary",
        "token_id": 1,
        "token_name": "My Token",
        "model_name": "gpt-4",
        "type": 1,
        "prompt_tokens": 100,
        "completion_tokens": 50,
        "quota": 1500,
        "created_at": 1700000000
      }
    ],
    "total": 1
  }
}
```

**Error Response**

| Code | Status       | Description       |     |
| ---- | ------------ | ----------------- | --- |
| 401  | Unauthorized | Not authenticated |     |

**Error 401 Example**

```json
{
  "success": false,
  "message": "unauthorized"
}
```

---

### GET - `/api/log/search`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |

**Param**

| name      | Type    | Required | Description                | Field |
| --------- | ------- | -------- | -------------------------- | ----- |
| keyword   | string  | true     | Search keyword             | ---   |
| p         | integer | false    | Page number, default: 1    | ---   |
| page_size | integer | false    | Items per page, default: 20 | ---  |

**Param Example**

```
/api/log/search?keyword=error
/api/log/search?keyword=gpt-4&p=1&page_size=50
```

**Success Response**

| name     | Type     | Required | Description          | Field |
| -------- | -------- | -------- | -------------------- | ----- |
| success  | boolean  | true     | `true`               |       |
| data     | Object   | true     |                      |       |
|     logs | Object[] | true     | Array of log entries |       |
|     total | integer | true     | Total matched count  |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "logs": [
      {
        "id": 5,
        "user_id": 2,
        "username": "johndoe",
        "channel_id": 1,
        "channel_name": "OpenAI Primary",
        "token_id": 1,
        "token_name": "My Token",
        "model_name": "gpt-4",
        "type": 2,
        "prompt_tokens": 200,
        "completion_tokens": 0,
        "quota": 0,
        "created_at": 1700050000
      }
    ],
    "total": 1
  }
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |

**Error 403 Example**

```json
{
  "success": false,
  "message": "insufficient permissions"
}
```

---

## 6. Statistics

### GET - `/api/data/`

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token | ---   |

**Param**

| name            | Type    | Required | Description                 | Field |
| --------------- | ------- | -------- | --------------------------- | ----- |
| start_timestamp | integer | false    | Start time (unix timestamp) | ---   |
| end_timestamp   | integer | false    | End time (unix timestamp)   | ---   |

**Param Example**

```
/api/data/
/api/data/?start_timestamp=1700000000&end_timestamp=1700100000
```

**Success Response**

| name              | Type     | Required | Description               | Field |
| ----------------- | -------- | -------- | ------------------------- | ----- |
| success           | boolean  | true     | `true`                    |       |
| data              | Object   | true     |                           |       |
|     quota         | integer  | true     | Total quota consumed      |       |
|     request_count | integer  | true     | Total request count       |       |
|     token_count   | integer  | true     | Total token count         |       |
|     models        | Object[] | true     | Per-model breakdown       |       |
|         model_name | string  | true     | Model name                |       |
|         quota     | integer  | true     | Quota consumed by model   |       |
|         count     | integer  | true     | Request count for model   |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "quota": 150000,
    "request_count": 1200,
    "token_count": 500000,
    "models": [
      {
        "model_name": "gpt-4",
        "quota": 120000,
        "count": 400
      },
      {
        "model_name": "gpt-3.5-turbo",
        "quota": 30000,
        "count": 800
      }
    ]
  }
}
```

**Error Response**

| Code | Status       | Description       |     |
| ---- | ------------ | ----------------- | --- |
| 401  | Unauthorized | Not authenticated |     |

**Error 401 Example**

```json
{
  "success": false,
  "message": "unauthorized"
}
```

---

### GET - `/api/data/dashboard`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |

**Param**

_No parameters._

**Param Example**

```
/api/data/dashboard
```

**Success Response**

| name              | Type    | Required | Description           | Field |
| ----------------- | ------- | -------- | --------------------- | ----- |
| success           | boolean | true     | `true`                |       |
| data              | Object  | true     |                       |       |
|     user_count    | integer | true     | Total user count      |       |
|     channel_count | integer | true     | Total channel count   |       |
|     token_count   | integer | true     | Total token count     |       |
|     total_quota   | integer | true     | Total quota allocated |       |
|     total_used_quota | integer | true  | Total quota consumed  |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "user_count": 50,
    "channel_count": 5,
    "token_count": 120,
    "total_quota": 10000000,
    "total_used_quota": 3500000
  }
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |

**Error 403 Example**

```json
{
  "success": false,
  "message": "insufficient permissions"
}
```

---

## 7. Settings

### GET - `/api/option/`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |

**Param**

_No parameters._

**Param Example**

```
/api/option/
```

**Success Response**

| name    | Type    | Required | Description                  | Field |
| ------- | ------- | -------- | ---------------------------- | ----- |
| success | boolean | true     | `true`                       |       |
| data    | Object  | true     | Key-value pairs of settings  |       |

**Success Example**

```json
{
  "success": true,
  "data": {
    "ServerAddress": "https://api.example.com",
    "TopUpLink": "",
    "ChatLink": "",
    "QuotaPerUnit": "500000",
    "RetryTimes": "0",
    "DisplayInCurrencyEnabled": "true",
    "DisplayTokenStatEnabled": "true"
  }
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |

**Error 403 Example**

```json
{
  "success": false,
  "message": "insufficient permissions"
}
```

---

### PUT - `/api/option/`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin only) | ---   |
| Content-Type  | string | true     | application/json         | ---   |

**Body**

| name  | Type   | Required | Description                              | Field |
| ----- | ------ | -------- | ---------------------------------------- | ----- |
| (key) | string | true     | Arbitrary key-value pairs to update      | ---   |

**Body Example**

```json
{
  "ServerAddress": "https://api.example.com",
  "TopUpLink": "https://pay.example.com",
  "RetryTimes": "3"
}
```

**Success Response**

| name    | Type    | Required | Description          | Field |
| ------- | ------- | -------- | -------------------- | ----- |
| success | boolean | true     | `true`               |       |
| message | string  | true     | Update result message |      |

**Success Example**

```json
{
  "success": true,
  "message": "settings updated"
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 403  | Forbidden    | Insufficient permissions |   |

**Error 403 Example**

```json
{
  "success": false,
  "message": "insufficient permissions"
}
```

---

## 8. AI Proxy (OpenAI Compatible)

### POST - `/v1/chat/completions`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer sk-xxx (Token key) | ---  |
| Content-Type  | string | true     | application/json         | ---   |

**Body**

| name              | Type           | Required | Description                                  | Field |
| ----------------- | -------------- | -------- | -------------------------------------------- | ----- |
| model             | string         | true     | Model ID (e.g. `gpt-4`)                     | ---   |
| messages          | Object[]       | true     | Array of `{role, content}` message objects   | ---   |
| temperature       | number         | false    | Sampling temperature, 0-2, default: 1        | ---   |
| top_p             | number         | false    | Nucleus sampling, 0-1, default: 1            | ---   |
| n                 | integer        | false    | Number of completions, default: 1            | ---   |
| stream            | boolean        | false    | Enable SSE streaming, default: false         | ---   |
| stop              | string\|array  | false    | Stop sequence(s)                             | ---   |
| max_tokens        | integer        | false    | Max tokens to generate                       | ---   |
| presence_penalty  | number         | false    | Presence penalty, -2 to 2                    | ---   |
| frequency_penalty | number         | false    | Frequency penalty, -2 to 2                   | ---   |

**Body Example**

```json
{
  "model": "gpt-4",
  "messages": [
    { "role": "system", "content": "You are a helpful assistant." },
    { "role": "user", "content": "Hello!" }
  ],
  "temperature": 0.7,
  "max_tokens": 1000,
  "stream": false
}
```

**Success Response (non-streaming)**

| name       | Type     | Required | Description                  | Field |
| ---------- | -------- | -------- | ---------------------------- | ----- |
| id         | string   | true     | Completion ID                |       |
| object     | string   | true     | `chat.completion`            |       |
| created    | integer  | true     | Unix timestamp               |       |
| model      | string   | true     | Model used                   |       |
| choices    | Object[] | true     | Array of completion choices  |       |
|     index  | integer  | true     | Choice index                 |       |
|     message | Object  | true     | `{role, content}`            |       |
|     finish_reason | string | true | `stop`, `length`, etc.      |       |
| usage      | Object   | true     | Token usage                  |       |
|     prompt_tokens | integer | true | Input token count           |       |
|     completion_tokens | integer | true | Output token count       |       |
|     total_tokens | integer | true | Total token count            |       |

**Success Example (non-streaming)**

```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1700000000,
  "model": "gpt-4",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Hello! How can I help you today?"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 20,
    "completion_tokens": 10,
    "total_tokens": 30
  }
}
```

**Success Response (streaming)**

| name       | Type     | Required | Description                    | Field |
| ---------- | -------- | -------- | ------------------------------ | ----- |
| id         | string   | true     | Completion ID                  |       |
| object     | string   | true     | `chat.completion.chunk`        |       |
| choices    | Object[] | true     | Array of delta choices         |       |
|     index  | integer  | true     | Choice index                   |       |
|     delta  | Object   | true     | `{role?, content?}`            |       |
|     finish_reason | string | false | `stop` when done, null otherwise |    |

**Success Example (streaming)**

```
data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","created":1700000000,"model":"gpt-4","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","created":1700000000,"model":"gpt-4","choices":[{"index":0,"delta":{"content":"Hello"},"finish_reason":null}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","created":1700000000,"model":"gpt-4","choices":[{"index":0,"delta":{"content":"!"},"finish_reason":null}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","created":1700000000,"model":"gpt-4","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

**Error Response**

| Code | Status              | Description            |     |
| ---- | ------------------- | ---------------------- | --- |
| 401  | Unauthorized        | Invalid API key        |     |
| 402  | Payment Required    | Insufficient quota     |     |
| 429  | Too Many Requests   | Rate limit exceeded    |     |
| 503  | Service Unavailable | No available channel   |     |

**Error 401 Example**

```json
{
  "error": {
    "message": "Invalid API key provided.",
    "type": "invalid_request_error",
    "param": null,
    "code": "invalid_api_key"
  }
}
```

**Error 402 Example**

```json
{
  "error": {
    "message": "Insufficient quota. Please check your plan and billing details.",
    "type": "insufficient_quota",
    "param": null,
    "code": "insufficient_quota"
  }
}
```

**Error 429 Example**

```json
{
  "error": {
    "message": "Rate limit reached. Please slow down your requests.",
    "type": "rate_limit_error",
    "param": null,
    "code": "rate_limit_exceeded"
  }
}
```

**Error 503 Example**

```json
{
  "error": {
    "message": "No available channel for the requested model.",
    "type": "server_error",
    "param": null,
    "code": "no_available_channel"
  }
}
```

---

### GET - `/v1/models`

**Head**

| name          | Type   | Required | Description              | Field |
| ------------- | ------ | -------- | ------------------------ | ----- |
| Authorization | string | true     | Bearer sk-xxx (Token key) | ---  |

**Param**

_No parameters._

**Param Example**

```
/v1/models
```

**Success Response**

| name          | Type     | Required | Description            | Field |
| ------------- | -------- | -------- | ---------------------- | ----- |
| object        | string   | true     | `list`                 |       |
| data          | Object[] | true     | Array of model objects |       |
|     id        | string   | true     | Model ID               |       |
|     object    | string   | true     | `model`                |       |
|     created   | integer  | true     | Unix timestamp         |       |
|     owned_by  | string   | true     | Model owner            |       |

**Success Example**

```json
{
  "object": "list",
  "data": [
    {
      "id": "gpt-4",
      "object": "model",
      "created": 1687882411,
      "owned_by": "openai"
    },
    {
      "id": "gpt-3.5-turbo",
      "object": "model",
      "created": 1677610602,
      "owned_by": "openai"
    },
    {
      "id": "claude-3-opus",
      "object": "model",
      "created": 1709510400,
      "owned_by": "anthropic"
    }
  ]
}
```

**Error Response**

| Code | Status       | Description     |     |
| ---- | ------------ | --------------- | --- |
| 401  | Unauthorized | Invalid API key |     |

**Error 401 Example**

```json
{
  "error": {
    "message": "Invalid API key provided.",
    "type": "invalid_request_error",
    "param": null,
    "code": "invalid_api_key"
  }
}
```

---

## Common Error Responses

All management APIs (`/api/*`) share these error patterns:

| Code | Status               | Description            |
| ---- | -------------------- | ---------------------- |
| 401  | Unauthorized         | Not authenticated      |
| 403  | Forbidden            | Insufficient permissions |
| 404  | Not Found            | Resource not found     |
| 422  | Unprocessable Entity | Validation error       |
| 500  | Internal Server Error | Internal server error |

**Common Error Format**

```json
{
  "success": false,
  "message": "error description here"
}
```

**Validation Error Format (422)**

```json
{
  "success": false,
  "message": "validation error",
  "errors": ["field1 is required", "field2 must be a valid email"]
}
```

---

AI Proxy APIs (`/v1/*`) follow the OpenAI error format:

| Code | Status              | Description          |
| ---- | ------------------- | -------------------- |
| 401  | Unauthorized        | Invalid API key      |
| 402  | Payment Required    | Insufficient quota   |
| 429  | Too Many Requests   | Rate limit exceeded  |
| 503  | Service Unavailable | No available channel |

**OpenAI Error Format**

```json
{
  "error": {
    "message": "Error description here.",
    "type": "error_type",
    "param": null,
    "code": "error_code"
  }
}
```

# Advanced API

Optional features that extend the core system. Implement these after completing core functionality.

---

## OAuth Authentication

### GET - `/api/oauth/{provider}`

Redirects the user to the OAuth provider's authorization page.

**Param**

| name     | Type   | Required | Description                                    | Field |
| -------- | ------ | -------- | ---------------------------------------------- | ----- |
| provider | string | true     | OAuth provider: `github`, `discord`, `oidc`, `lark` | path  |

**Param Example**

```
/api/oauth/github
/api/oauth/discord
/api/oauth/lark
```

**Success Response**

| name     | Type   | Required | Description                              | Field |
| -------- | ------ | -------- | ---------------------------------------- | ----- |
| redirect | string | true     | HTTP 302 redirect to provider's auth URL |       |

**Success Example**

```
HTTP/1.1 302 Found
Location: https://github.com/login/oauth/authorize?client_id=xxx&redirect_uri=xxx&scope=user:email&state=xxx
```

**Error Response**

| Code | Status            | Description              |     |
| ---- | ----------------- | ------------------------ | --- |
| 400  | Bad Request       | Unsupported provider     |     |
| 500  | Internal Server Error | OAuth configuration error |     |

**Error 400 Example**

```json
{
  "success": false,
  "message": "unsupported oauth provider"
}
```

---

### GET - `/api/oauth/{provider}/callback`

Handles the OAuth callback after user authorizes. Exchanges the authorization code for user credentials and returns a JWT.

**Param**

| name     | Type   | Required | Description                                    | Field |
| -------- | ------ | -------- | ---------------------------------------------- | ----- |
| provider | string | true     | OAuth provider: `github`, `discord`, `oidc`, `lark` | path  |
| code     | string | true     | Authorization code from OAuth provider         | query |
| state    | string | true     | Anti-CSRF state parameter                      | query |

**Param Example**

```
/api/oauth/github/callback?code=abc123def456&state=random_state_string
/api/oauth/discord/callback?code=xyz789&state=random_state_string
```

**Success Response**

| name              | Type    | Required | Description                  | Field        |
| ----------------- | ------- | -------- | ---------------------------- | ------------ |
| success           | boolean | true     | `true`                       |              |
| data              | Object  | true     |                              |              |
|     token         | string  | true     | JWT authentication token     | data         |
|     user          | Object  | true     | User profile object          | data         |
|         id        | integer | true     | User ID                      | data.user    |
|         username  | string  | true     | Username                     | data.user    |
|         email     | string  | true     | Email address                | data.user    |
|         role      | integer | true     | User role level              | data.user    |

**Success Example**

```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 42,
      "username": "octocat",
      "email": "octocat@github.com",
      "role": 1
    }
  }
}
```

**Error Response**

| Code | Status    | Description                                  |     |
| ---- | --------- | -------------------------------------------- | --- |
| 400  | Bad Request | Invalid or expired authorization code       |     |
| 403  | Forbidden   | User registration is disabled via this provider |     |
| 500  | Internal Server Error | OAuth token exchange failed        |     |

**Error 400 Example**

```json
{
  "success": false,
  "message": "invalid authorization code"
}
```

**Error 403 Example**

```json
{
  "success": false,
  "message": "registration is disabled"
}
```

---

## Two-Factor Authentication (2FA)

### GET - `/api/user/2fa/status`

Check whether 2FA is enabled for the current user.

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token |       |

**Success Response**

| name        | Type    | Required | Description             | Field |
| ----------- | ------- | -------- | ----------------------- | ----- |
| success     | boolean | true     | `true`                  |       |
| data        | Object  | true     |                         |       |
|     enabled | boolean | true     | Whether 2FA is enabled  | data  |

**Success Example**

```json
{
  "success": true,
  "data": {
    "enabled": false
  }
}
```

**Error Response**

| Code | Status       | Description  |     |
| ---- | ------------ | ------------ | --- |
| 401  | Unauthorized | Not authenticated |     |
| 500  | Internal Server Error | Server error |     |

**Error 401 Example**

```json
{
  "success": false,
  "message": "unauthorized"
}
```

---

### POST - `/api/user/2fa/enable`

Begin 2FA setup. Returns a TOTP secret and QR code URL for the authenticator app.

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token |       |

**Body**

| name     | Type   | Required | Description                        | Field |
| -------- | ------ | -------- | ---------------------------------- | ----- |
| password | string | true     | Current password to verify identity |       |

**Body Example**

```json
{
  "password": "my_secure_password"
}
```

**Success Response**

| name        | Type   | Required | Description                          | Field |
| ----------- | ------ | -------- | ------------------------------------ | ----- |
| success     | boolean | true    | `true`                               |       |
| data        | Object | true     |                                      |       |
|     secret  | string | true     | TOTP secret key (base32 encoded)     | data  |
|     qr_url  | string | true     | `otpauth://` URI for QR code generation | data  |

**Success Example**

```json
{
  "success": true,
  "data": {
    "secret": "JBSWY3DPEHPK3PXP",
    "qr_url": "otpauth://totp/AnyRunner:user@example.com?secret=JBSWY3DPEHPK3PXP&issuer=AnyRunner"
  }
}
```

**Error Response**

| Code | Status       | Description          |     |
| ---- | ------------ | -------------------- | --- |
| 400  | Bad Request  | 2FA already enabled  |     |
| 401  | Unauthorized | Invalid password     |     |
| 500  | Internal Server Error | Server error  |     |

**Error 401 Example**

```json
{
  "success": false,
  "message": "invalid password"
}
```

---

### POST - `/api/user/2fa/verify`

Confirm 2FA setup by verifying a TOTP code from the authenticator app. Returns backup codes on success.

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token |       |

**Body**

| name | Type   | Required | Description        | Field |
| ---- | ------ | -------- | ------------------ | ----- |
| code | string | true     | 6-digit TOTP code  |       |

**Body Example**

```json
{
  "code": "482916"
}
```

**Success Response**

| name             | Type     | Required | Description                        | Field |
| ---------------- | -------- | -------- | ---------------------------------- | ----- |
| success          | boolean  | true     | `true`                             |       |
| data             | Object   | true     |                                    |       |
|     backup_codes | string[] | true     | One-time use recovery codes        | data  |

**Success Example**

```json
{
  "success": true,
  "data": {
    "backup_codes": [
      "a1b2c3d4",
      "e5f6g7h8",
      "i9j0k1l2",
      "m3n4o5p6",
      "q7r8s9t0",
      "u1v2w3x4",
      "y5z6a7b8",
      "c9d0e1f2"
    ]
  }
}
```

**Error Response**

| Code | Status       | Description        |     |
| ---- | ------------ | ------------------ | --- |
| 400  | Bad Request  | Invalid TOTP code  |     |
| 401  | Unauthorized | Not authenticated  |     |
| 500  | Internal Server Error | Server error |     |

**Error 400 Example**

```json
{
  "success": false,
  "message": "invalid verification code"
}
```

---

### DELETE - `/api/user/2fa`

Disable 2FA for the current user. Requires both password and a valid TOTP or backup code.

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token |       |

**Body**

| name     | Type   | Required | Description                    | Field |
| -------- | ------ | -------- | ------------------------------ | ----- |
| password | string | true     | Current password               |       |
| code     | string | true     | TOTP code or one-time backup code |       |

**Body Example**

```json
{
  "password": "my_secure_password",
  "code": "482916"
}
```

**Success Response**

| name    | Type    | Required | Description    | Field |
| ------- | ------- | -------- | -------------- | ----- |
| success | boolean | true     | `true`         |       |
| message | string  | true     | Status message |       |

**Success Example**

```json
{
  "success": true,
  "message": "2FA disabled"
}
```

**Error Response**

| Code | Status       | Description                    |     |
| ---- | ------------ | ------------------------------ | --- |
| 400  | Bad Request  | Invalid TOTP / backup code     |     |
| 401  | Unauthorized | Invalid password or not authenticated |     |
| 500  | Internal Server Error | Server error          |     |

**Error 400 Example**

```json
{
  "success": false,
  "message": "invalid code"
}
```

---

## Redemption Codes

### GET - `/api/redemption/`

List all redemption codes. Admin only.

**Head**

| name          | Type   | Required | Description        | Field |
| ------------- | ------ | -------- | ------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin) |       |

**Param**

| name      | Type    | Required | Description                           | Field |
| --------- | ------- | -------- | ------------------------------------- | ----- |
| p         | integer | false    | Page number, default: 1              | query |
| page_size | integer | false    | Items per page, default: 20          | query |
| status    | integer | false    | Filter by status (0=active, 1=used, 2=disabled) | query |

**Param Example**

```
/api/redemption/
/api/redemption/?p=2&page_size=10
/api/redemption/?status=0
/api/redemption/?p=1&page_size=50&status=1
```

**Success Response**

| name                   | Type     | Required | Description                      | Field              |
| ---------------------- | -------- | -------- | -------------------------------- | ------------------ |
| success                | boolean  | true     | `true`                           |                    |
| data                   | Object   | true     |                                  |                    |
|     redemptions        | Object[] | true     | Array of redemption code objects | data               |
|         id             | integer  | true     | Redemption ID                    | data.redemptions[] |
|         name           | string   | true     | Batch name                       | data.redemptions[] |
|         code           | string   | true     | The redemption code              | data.redemptions[] |
|         quota          | integer  | true     | Quota amount per code            | data.redemptions[] |
|         status         | integer  | true     | 0=active, 1=used, 2=disabled    | data.redemptions[] |
|         created_at     | string   | true     | ISO 8601 timestamp               | data.redemptions[] |
|         redeemed_at    | string   | false    | ISO 8601 timestamp, null if unused | data.redemptions[] |
|         expired_time   | integer  | true     | Unix timestamp, 0=never expires  | data.redemptions[] |
|     total              | integer  | true     | Total count of matching codes    | data               |

**Success Example**

```json
{
  "success": true,
  "data": {
    "redemptions": [
      {
        "id": 1,
        "name": "launch-promo",
        "code": "PROMO-A1B2C3D4",
        "quota": 1000,
        "status": 0,
        "created_at": "2026-03-01T00:00:00Z",
        "redeemed_at": null,
        "expired_time": 0
      },
      {
        "id": 2,
        "name": "launch-promo",
        "code": "PROMO-E5F6G7H8",
        "quota": 1000,
        "status": 1,
        "created_at": "2026-03-01T00:00:00Z",
        "redeemed_at": "2026-03-15T10:30:00Z",
        "expired_time": 0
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
| 403  | Forbidden    | Admin access required  |     |
| 500  | Internal Server Error | Server error    |     |

**Error 403 Example**

```json
{
  "success": false,
  "message": "insufficient permissions"
}
```

---

### POST - `/api/redemption/`

Generate new redemption codes. Admin only.

**Head**

| name          | Type   | Required | Description        | Field |
| ------------- | ------ | -------- | ------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin) |       |

**Body**

| name         | Type    | Required | Description                              | Field |
| ------------ | ------- | -------- | ---------------------------------------- | ----- |
| name         | string  | true     | Batch name for this group of codes       |       |
| quota        | integer | true     | Quota amount each code grants            |       |
| count        | integer | false    | Number of codes to generate, default: 1  |       |
| expired_time | integer | false    | Unix timestamp for expiry, 0=never       |       |

**Body Example**

```json
{
  "name": "launch-promo",
  "quota": 1000,
  "count": 5,
  "expired_time": 0
}
```

**Success Response**

| name      | Type     | Required | Description                  | Field |
| --------- | -------- | -------- | ---------------------------- | ----- |
| success   | boolean  | true     | `true`                       |       |
| data      | Object   | true     |                              |       |
|     codes | string[] | true     | Array of generated codes     | data  |

**Success Example**

```json
{
  "success": true,
  "data": {
    "codes": [
      "PROMO-A1B2C3D4",
      "PROMO-E5F6G7H8",
      "PROMO-I9J0K1L2",
      "PROMO-M3N4O5P6",
      "PROMO-Q7R8S9T0"
    ]
  }
}
```

**Error Response**

| Code | Status       | Description                |     |
| ---- | ------------ | -------------------------- | --- |
| 401  | Unauthorized | Not authenticated          |     |
| 403  | Forbidden    | Admin access required      |     |
| 422  | Validation Error | Missing required fields |     |
| 500  | Internal Server Error | Server error        |     |

**Error 422 Example**

```json
{
  "success": false,
  "message": "validation error",
  "errors": [
    "name is required",
    "quota must be a positive integer"
  ]
}
```

---

### DELETE - `/api/redemption/{id}`

Delete a redemption code. Admin only.

**Head**

| name          | Type   | Required | Description        | Field |
| ------------- | ------ | -------- | ------------------ | ----- |
| Authorization | string | true     | Bearer token (Admin) |       |

**Param**

| name | Type    | Required | Description    | Field |
| ---- | ------- | -------- | -------------- | ----- |
| id   | integer | true     | Redemption ID  | path  |

**Param Example**

```
/api/redemption/1
/api/redemption/42
```

**Success Response**

| name    | Type    | Required | Description    | Field |
| ------- | ------- | -------- | -------------- | ----- |
| success | boolean | true     | `true`         |       |
| message | string  | true     | Status message |       |

**Success Example**

```json
{
  "success": true,
  "message": "redemption deleted"
}
```

**Error Response**

| Code | Status       | Description           |     |
| ---- | ------------ | --------------------- | --- |
| 401  | Unauthorized | Not authenticated     |     |
| 403  | Forbidden    | Admin access required |     |
| 404  | Not Found    | Redemption not found  |     |
| 500  | Internal Server Error | Server error   |     |

**Error 404 Example**

```json
{
  "success": false,
  "message": "resource not found"
}
```

---

### POST - `/api/user/redeem`

Redeem a code to gain quota. Available to any authenticated user.

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token |       |

**Body**

| name | Type   | Required | Description        | Field |
| ---- | ------ | -------- | ------------------ | ----- |
| code | string | true     | The redemption code |       |

**Body Example**

```json
{
  "code": "PROMO-A1B2C3D4"
}
```

**Success Response**

| name       | Type    | Required | Description              | Field |
| ---------- | ------- | -------- | ------------------------ | ----- |
| success    | boolean | true     | `true`                   |       |
| data       | Object  | true     |                          |       |
|     quota  | integer | true     | Quota amount gained      | data  |

**Success Example**

```json
{
  "success": true,
  "data": {
    "quota": 1000
  }
}
```

**Error Response**

| Code | Status       | Description                          |     |
| ---- | ------------ | ------------------------------------ | --- |
| 400  | Bad Request  | Invalid, already used, or expired code |     |
| 401  | Unauthorized | Not authenticated                    |     |
| 500  | Internal Server Error | Server error                |     |

**Error 400 Example**

```json
{
  "success": false,
  "message": "redemption code is invalid or has been used"
}
```

---

## Subscription Billing

### GET - `/api/subscription/plans`

List all available subscription plans. Public endpoint, no authentication required.

**Success Response**

| name                    | Type     | Required | Description                     | Field        |
| ----------------------- | -------- | -------- | ------------------------------- | ------------ |
| success                 | boolean  | true     | `true`                          |              |
| data                    | Object[] | true     | Array of plan objects           |              |
|     id                  | integer  | true     | Plan ID                         | data[]       |
|     name                | string   | true     | Plan name                       | data[]       |
|     description         | string   | true     | Plan description                | data[]       |
|     price               | number   | true     | Price in base currency unit      | data[]       |
|     quota               | integer  | true     | Quota included with plan        | data[]       |
|     duration_days       | integer  | true     | Subscription duration in days   | data[]       |
|     features            | string[] | true     | List of feature descriptions    | data[]       |

**Success Example**

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Starter",
      "description": "For individual developers",
      "price": 9.99,
      "quota": 10000,
      "duration_days": 30,
      "features": [
        "10,000 API calls",
        "3 concurrent channels",
        "Email support"
      ]
    },
    {
      "id": 2,
      "name": "Pro",
      "description": "For teams and power users",
      "price": 29.99,
      "quota": 100000,
      "duration_days": 30,
      "features": [
        "100,000 API calls",
        "Unlimited channels",
        "Priority support",
        "Advanced analytics"
      ]
    }
  ]
}
```

**Error Response**

| Code | Status                | Description  |     |
| ---- | --------------------- | ------------ | --- |
| 500  | Internal Server Error | Server error |     |

---

### POST - `/api/subscription/subscribe`

Subscribe to a plan. Creates a payment order and returns a payment URL.

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token |       |

**Body**

| name           | Type   | Required | Description                                | Field |
| -------------- | ------ | -------- | ------------------------------------------ | ----- |
| plan_id        | integer | true    | ID of the plan to subscribe to             |       |
| payment_method | string | false    | Payment method (e.g., `stripe`, `paypal`)  |       |

**Body Example**

```json
{
  "plan_id": 2,
  "payment_method": "stripe"
}
```

**Success Response**

| name            | Type    | Required | Description                            | Field |
| --------------- | ------- | -------- | -------------------------------------- | ----- |
| success         | boolean | true     | `true`                                 |       |
| data            | Object  | true     |                                        |       |
|     order_id    | string  | true     | Unique order identifier                | data  |
|     payment_url | string  | true     | URL to redirect user for payment       | data  |
|     status      | string  | true     | Order status: `pending`, `completed`   | data  |

**Success Example**

```json
{
  "success": true,
  "data": {
    "order_id": "ord_a1b2c3d4e5f6",
    "payment_url": "https://checkout.stripe.com/pay/cs_live_xxx",
    "status": "pending"
  }
}
```

**Error Response**

| Code | Status       | Description              |     |
| ---- | ------------ | ------------------------ | --- |
| 400  | Bad Request  | Invalid plan ID          |     |
| 401  | Unauthorized | Not authenticated        |     |
| 409  | Conflict     | Already has active subscription |     |
| 500  | Internal Server Error | Server error      |     |

**Error 400 Example**

```json
{
  "success": false,
  "message": "invalid plan"
}
```

---

### GET - `/api/subscription/status`

Get the current user's subscription status.

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token |       |

**Success Response**

| name                | Type    | Required | Description                          | Field     |
| ------------------- | ------- | -------- | ------------------------------------ | --------- |
| success             | boolean | true     | `true`                               |           |
| data                | Object  | true     |                                      |           |
|     plan            | Object  | true     | Current plan details                 | data      |
|         id          | integer | true     | Plan ID                              | data.plan |
|         name        | string  | true     | Plan name                            | data.plan |
|     expires_at      | string  | true     | ISO 8601 expiration timestamp        | data      |
|     auto_renew      | boolean | true     | Whether auto-renewal is enabled      | data      |
|     quota_remaining | integer | true     | Remaining quota in current period    | data      |

**Success Example**

```json
{
  "success": true,
  "data": {
    "plan": {
      "id": 2,
      "name": "Pro"
    },
    "expires_at": "2026-04-25T00:00:00Z",
    "auto_renew": true,
    "quota_remaining": 87500
  }
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 404  | Not Found    | No active subscription |     |
| 500  | Internal Server Error | Server error    |     |

**Error 404 Example**

```json
{
  "success": false,
  "message": "no active subscription"
}
```

---

### POST - `/api/subscription/cancel`

Cancel the current subscription. Remains active until the expiry date.

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token |       |

**Success Response**

| name    | Type    | Required | Description    | Field |
| ------- | ------- | -------- | -------------- | ----- |
| success | boolean | true     | `true`         |       |
| message | string  | true     | Status message |       |

**Success Example**

```json
{
  "success": true,
  "message": "subscription cancelled, active until expiry"
}
```

**Error Response**

| Code | Status       | Description            |     |
| ---- | ------------ | ---------------------- | --- |
| 401  | Unauthorized | Not authenticated      |     |
| 404  | Not Found    | No active subscription |     |
| 500  | Internal Server Error | Server error    |     |

**Error 404 Example**

```json
{
  "success": false,
  "message": "no active subscription"
}
```

---

## Multi-Provider AI Proxy Extensions

### POST - `/v1/chat/completions` (Claude format)

When the channel type is set to Anthropic, the proxy automatically converts between OpenAI and Anthropic formats.

**Head**

| name          | Type   | Required | Description                      | Field |
| ------------- | ------ | -------- | -------------------------------- | ----- |
| Authorization | string | true     | Bearer `sk-xxx` (channel token)  |       |
| Content-Type  | string | true     | `application/json`               |       |

**Body**

| name             | Type     | Required | Description                                     | Field          |
| ---------------- | -------- | -------- | ----------------------------------------------- | -------------- |
| model            | string   | true     | Model name (mapped automatically, e.g., `gpt-4` -> `claude-sonnet-4-20250514`) |                |
| messages         | Object[] | true     | Conversation messages array                     |                |
|     role         | string   | true     | `system`, `user`, or `assistant`                | messages[]     |
|     content      | string   | true     | Message content                                 | messages[]     |
| stream           | boolean  | false    | Enable SSE streaming                            |                |
| max_tokens       | integer  | false    | Maximum tokens in response                      |                |
| temperature      | number   | false    | Sampling temperature 0-2                        |                |

**Body Example**

```json
{
  "model": "gpt-4",
  "messages": [
    { "role": "system", "content": "You are a helpful assistant." },
    { "role": "user", "content": "Hello" }
  ],
  "stream": false,
  "max_tokens": 1024
}
```

**Format Conversion Notes**

| OpenAI Format (Input)                  | Anthropic Format (Internal)                         |
| -------------------------------------- | --------------------------------------------------- |
| `messages[].role = "system"`           | Extracted as top-level `system` parameter            |
| `model = "gpt-4"`                      | Mapped to `claude-sonnet-4-20250514` (configurable)  |
| Streaming: OpenAI SSE chunk format     | Converted from Anthropic SSE events                  |
| Response: OpenAI `choices[]` format    | Converted from Anthropic `content[]` response        |

**Success Response**

| name                          | Type     | Required | Description                       | Field                   |
| ----------------------------- | -------- | -------- | --------------------------------- | ----------------------- |
| id                            | string   | true     | Completion ID                     |                         |
| object                        | string   | true     | `chat.completion`                 |                         |
| created                       | integer  | true     | Unix timestamp                    |                         |
| model                         | string   | true     | Model used                        |                         |
| choices                       | Object[] | true     | Response choices                  |                         |
|     index                     | integer  | true     | Choice index                      | choices[]               |
|     message                   | Object   | true     | Response message                  | choices[]               |
|         role                  | string   | true     | `assistant`                       | choices[].message       |
|         content               | string   | true     | Response text                     | choices[].message       |
|     finish_reason             | string   | true     | `stop`, `length`                  | choices[]               |
| usage                         | Object   | true     | Token usage                       |                         |
|     prompt_tokens             | integer  | true     | Input tokens                      | usage                   |
|     completion_tokens         | integer  | true     | Output tokens                     | usage                   |
|     total_tokens              | integer  | true     | Total tokens                      | usage                   |

**Success Example**

```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1711680000,
  "model": "claude-sonnet-4-20250514",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Hello! How can I assist you today?"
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

**Error Response**

| Code | Status       | Description                  |     |
| ---- | ------------ | ---------------------------- | --- |
| 400  | Bad Request  | Invalid request body         |     |
| 401  | Unauthorized | Invalid API key              |     |
| 429  | Too Many Requests | Rate limit exceeded     |     |
| 502  | Bad Gateway  | Upstream provider error      |     |
| 500  | Internal Server Error | Server error        |     |

**Error 401 Example**

```json
{
  "error": {
    "message": "invalid API key",
    "type": "authentication_error",
    "code": "invalid_api_key"
  }
}
```

---

### POST - `/v1/chat/completions` (Gemini format)

When the channel type is set to Google Gemini, the proxy automatically converts between OpenAI and Gemini formats.

**Head**

| name          | Type   | Required | Description                      | Field |
| ------------- | ------ | -------- | -------------------------------- | ----- |
| Authorization | string | true     | Bearer `sk-xxx` (channel token)  |       |
| Content-Type  | string | true     | `application/json`               |       |

**Body**

| name             | Type     | Required | Description                                     | Field          |
| ---------------- | -------- | -------- | ----------------------------------------------- | -------------- |
| model            | string   | true     | Model name (e.g., `gemini-pro`)                 |                |
| messages         | Object[] | true     | Conversation messages array                     |                |
|     role         | string   | true     | `system`, `user`, or `assistant`                | messages[]     |
|     content      | string   | true     | Message content                                 | messages[]     |
| tools            | Object[] | false    | Function calling tools                          |                |
| stream           | boolean  | false    | Enable SSE streaming                            |                |
| max_tokens       | integer  | false    | Maximum tokens in response                      |                |

**Body Example**

```json
{
  "model": "gemini-pro",
  "messages": [
    { "role": "user", "content": "Explain quantum computing" }
  ],
  "stream": false,
  "max_tokens": 2048
}
```

**Format Conversion Notes**

| OpenAI Format (Input)                  | Gemini Format (Internal)                            |
| -------------------------------------- | --------------------------------------------------- |
| `messages[]`                           | Converted to `contents[]`                            |
| `role = "assistant"`                   | Mapped to `role = "model"`                           |
| `tools[]`                              | Converted to `function_declarations[]`               |
| Response: OpenAI `choices[]` format    | Converted from Gemini `candidates[]` response        |

**Success Response**

| name                          | Type     | Required | Description                       | Field                   |
| ----------------------------- | -------- | -------- | --------------------------------- | ----------------------- |
| id                            | string   | true     | Completion ID                     |                         |
| object                        | string   | true     | `chat.completion`                 |                         |
| created                       | integer  | true     | Unix timestamp                    |                         |
| model                         | string   | true     | Model used                        |                         |
| choices                       | Object[] | true     | Response choices                  |                         |
|     index                     | integer  | true     | Choice index                      | choices[]               |
|     message                   | Object   | true     | Response message                  | choices[]               |
|         role                  | string   | true     | `assistant`                       | choices[].message       |
|         content               | string   | true     | Response text                     | choices[].message       |
|     finish_reason             | string   | true     | `stop`, `length`                  | choices[]               |
| usage                         | Object   | true     | Token usage                       |                         |
|     prompt_tokens             | integer  | true     | Input tokens                      | usage                   |
|     completion_tokens         | integer  | true     | Output tokens                     | usage                   |
|     total_tokens              | integer  | true     | Total tokens                      | usage                   |

**Success Example**

```json
{
  "id": "chatcmpl-gemini-456",
  "object": "chat.completion",
  "created": 1711680000,
  "model": "gemini-pro",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Quantum computing uses quantum mechanical phenomena..."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 8,
    "completion_tokens": 150,
    "total_tokens": 158
  }
}
```

**Error Response**

| Code | Status       | Description                  |     |
| ---- | ------------ | ---------------------------- | --- |
| 400  | Bad Request  | Invalid request body         |     |
| 401  | Unauthorized | Invalid API key              |     |
| 429  | Too Many Requests | Rate limit exceeded     |     |
| 502  | Bad Gateway  | Upstream provider error      |     |
| 500  | Internal Server Error | Server error        |     |

**Error 502 Example**

```json
{
  "error": {
    "message": "upstream provider returned an error",
    "type": "upstream_error",
    "code": "bad_gateway"
  }
}
```

---

### POST - `/v1/embeddings`

Generate vector embeddings for text input.

**Head**

| name          | Type   | Required | Description                      | Field |
| ------------- | ------ | -------- | -------------------------------- | ----- |
| Authorization | string | true     | Bearer `sk-xxx` (channel token)  |       |
| Content-Type  | string | true     | `application/json`               |       |

**Body**

| name            | Type           | Required | Description                                | Field |
| --------------- | -------------- | -------- | ------------------------------------------ | ----- |
| input           | string\|string[] | true   | Text to embed (single string or array)     |       |
| model           | string         | true     | Embedding model name                       |       |
| encoding_format | string         | false    | Output format: `float` (default) or `base64` |       |

**Body Example**

```json
{
  "input": "The quick brown fox jumps over the lazy dog",
  "model": "text-embedding-ada-002",
  "encoding_format": "float"
}
```

**Success Response**

| name                    | Type     | Required | Description                    | Field    |
| ----------------------- | -------- | -------- | ------------------------------ | -------- |
| object                  | string   | true     | `list`                         |          |
| data                    | Object[] | true     | Array of embedding objects     |          |
|     object              | string   | true     | `embedding`                    | data[]   |
|     embedding           | number[] | true     | Vector embedding array         | data[]   |
|     index               | integer  | true     | Index of the input             | data[]   |
| model                   | string   | true     | Model used                     |          |
| usage                   | Object   | true     | Token usage                    |          |
|     prompt_tokens       | integer  | true     | Input tokens                   | usage    |
|     total_tokens        | integer  | true     | Total tokens                   | usage    |

**Success Example**

```json
{
  "object": "list",
  "data": [
    {
      "object": "embedding",
      "embedding": [0.0023, -0.0091, 0.0152, -0.0038, 0.0074],
      "index": 0
    }
  ],
  "model": "text-embedding-ada-002",
  "usage": {
    "prompt_tokens": 9,
    "total_tokens": 9
  }
}
```

**Error Response**

| Code | Status       | Description              |     |
| ---- | ------------ | ------------------------ | --- |
| 400  | Bad Request  | Invalid input or model   |     |
| 401  | Unauthorized | Invalid API key          |     |
| 429  | Too Many Requests | Rate limit exceeded |     |
| 500  | Internal Server Error | Server error    |     |

**Error 400 Example**

```json
{
  "error": {
    "message": "invalid model for embeddings",
    "type": "invalid_request_error",
    "code": "model_not_found"
  }
}
```

---

### POST - `/v1/images/generations`

Generate images from text prompts.

**Head**

| name          | Type   | Required | Description                      | Field |
| ------------- | ------ | -------- | -------------------------------- | ----- |
| Authorization | string | true     | Bearer `sk-xxx` (channel token)  |       |
| Content-Type  | string | true     | `application/json`               |       |

**Body**

| name            | Type    | Required | Description                                  | Field |
| --------------- | ------- | -------- | -------------------------------------------- | ----- |
| prompt          | string  | true     | Text description of the image to generate    |       |
| model           | string  | false    | Model name, default: `dall-e-3`              |       |
| n               | integer | false    | Number of images, default: 1                 |       |
| size            | string  | false    | Image size: `1024x1024`, `1024x1792`, `1792x1024` |       |
| quality         | string  | false    | `standard` or `hd`                           |       |
| response_format | string  | false    | `url` (default) or `b64_json`                |       |

**Body Example**

```json
{
  "prompt": "A futuristic city skyline at sunset, digital art",
  "model": "dall-e-3",
  "n": 1,
  "size": "1024x1024",
  "quality": "hd",
  "response_format": "url"
}
```

**Success Response**

| name                | Type     | Required | Description                       | Field    |
| ------------------- | -------- | -------- | --------------------------------- | -------- |
| created             | integer  | true     | Unix timestamp                    |          |
| data                | Object[] | true     | Array of image objects            |          |
|     url             | string   | false    | Image URL (when format=`url`)     | data[]   |
|     b64_json        | string   | false    | Base64 data (when format=`b64_json`) | data[] |
|     revised_prompt  | string   | true     | Model's revised prompt            | data[]   |

**Success Example**

```json
{
  "created": 1711680000,
  "data": [
    {
      "url": "https://oaidalleapiprodscus.blob.core.windows.net/private/image.png?...",
      "revised_prompt": "A futuristic city skyline at sunset with neon lights, rendered in digital art style..."
    }
  ]
}
```

**Error Response**

| Code | Status       | Description                        |     |
| ---- | ------------ | ---------------------------------- | --- |
| 400  | Bad Request  | Invalid prompt or parameters       |     |
| 401  | Unauthorized | Invalid API key                    |     |
| 429  | Too Many Requests | Rate limit exceeded           |     |
| 500  | Internal Server Error | Server error              |     |

**Error 400 Example**

```json
{
  "error": {
    "message": "prompt cannot be empty",
    "type": "invalid_request_error",
    "code": "invalid_prompt"
  }
}
```

---

### POST - `/v1/audio/speech`

Generate speech audio from text input. Returns an audio binary stream.

**Head**

| name          | Type   | Required | Description                      | Field |
| ------------- | ------ | -------- | -------------------------------- | ----- |
| Authorization | string | true     | Bearer `sk-xxx` (channel token)  |       |
| Content-Type  | string | true     | `application/json`               |       |

**Body**

| name            | Type   | Required | Description                                           | Field |
| --------------- | ------ | -------- | ----------------------------------------------------- | ----- |
| model           | string | true     | `tts-1` or `tts-1-hd`                                |       |
| input           | string | true     | Text to synthesize (max 4096 characters)              |       |
| voice           | string | true     | `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer`  |       |
| response_format | string | false    | `mp3` (default), `opus`, `aac`, `flac`               |       |
| speed           | number | false    | Playback speed 0.25 - 4.0, default: 1.0              |       |

**Body Example**

```json
{
  "model": "tts-1-hd",
  "input": "Hello, welcome to AnyRunner!",
  "voice": "nova",
  "response_format": "mp3",
  "speed": 1.0
}
```

**Success Response**

| name         | Type   | Required | Description                                            | Field  |
| ------------ | ------ | -------- | ------------------------------------------------------ | ------ |
| Content-Type | string | true     | Audio MIME type (e.g., `audio/mpeg`, `audio/opus`)     | header |
| body         | binary | true     | Raw audio binary stream                                |        |

**Success Example**

```
HTTP/1.1 200 OK
Content-Type: audio/mpeg
Transfer-Encoding: chunked

<binary audio data>
```

**Error Response**

| Code | Status       | Description                  |     |
| ---- | ------------ | ---------------------------- | --- |
| 400  | Bad Request  | Invalid voice or parameters  |     |
| 401  | Unauthorized | Invalid API key              |     |
| 429  | Too Many Requests | Rate limit exceeded     |     |
| 500  | Internal Server Error | Server error        |     |

**Error 400 Example**

```json
{
  "error": {
    "message": "invalid voice parameter",
    "type": "invalid_request_error",
    "code": "invalid_voice"
  }
}
```

---

### POST - `/v1/audio/transcriptions`

Transcribe audio to text. Accepts multipart/form-data.

**Head**

| name          | Type   | Required | Description                      | Field |
| ------------- | ------ | -------- | -------------------------------- | ----- |
| Authorization | string | true     | Bearer `sk-xxx` (channel token)  |       |
| Content-Type  | string | true     | `multipart/form-data`            |       |

**Body** (multipart/form-data)

| name            | Type   | Required | Description                                         | Field |
| --------------- | ------ | -------- | --------------------------------------------------- | ----- |
| file            | binary | true     | Audio file (mp3, mp4, mpeg, mpga, m4a, wav, webm)   |       |
| model           | string | true     | `whisper-1`                                         |       |
| language        | string | false    | ISO 639-1 language code (e.g., `en`, `zh`)          |       |
| response_format | string | false    | `json` (default), `text`, `srt`, `vtt`              |       |

**Body Example**

```
POST /v1/audio/transcriptions HTTP/1.1
Content-Type: multipart/form-data; boundary=---boundary

-----boundary
Content-Disposition: form-data; name="file"; filename="recording.mp3"
Content-Type: audio/mpeg

<binary audio data>
-----boundary
Content-Disposition: form-data; name="model"

whisper-1
-----boundary
Content-Disposition: form-data; name="language"

en
-----boundary
Content-Disposition: form-data; name="response_format"

json
-----boundary--
```

**Success Response**

| name | Type   | Required | Description      | Field |
| ---- | ------ | -------- | ---------------- | ----- |
| text | string | true     | Transcribed text |       |

**Success Example**

```json
{
  "text": "Hello, welcome to AnyRunner. This is a demo of the audio transcription API."
}
```

**Error Response**

| Code | Status       | Description                        |     |
| ---- | ------------ | ---------------------------------- | --- |
| 400  | Bad Request  | Invalid file format or parameters  |     |
| 401  | Unauthorized | Invalid API key                    |     |
| 413  | Payload Too Large | File exceeds size limit       |     |
| 429  | Too Many Requests | Rate limit exceeded           |     |
| 500  | Internal Server Error | Server error              |     |

**Error 400 Example**

```json
{
  "error": {
    "message": "unsupported audio format",
    "type": "invalid_request_error",
    "code": "invalid_file_format"
  }
}
```

---

## Security Verification

### GET - `/api/verify/turnstile`

Verify a Cloudflare Turnstile challenge token.

**Head**

| name          | Type   | Required | Description  | Field |
| ------------- | ------ | -------- | ------------ | ----- |
| Authorization | string | true     | Bearer token |       |

**Param**

| name  | Type   | Required | Description                    | Field |
| ----- | ------ | -------- | ------------------------------ | ----- |
| token | string | true     | Cloudflare Turnstile token     | query |

**Param Example**

```
/api/verify/turnstile?token=0.xxxxxxxxxxxxxxxxxxxxx
```

**Success Response**

| name    | Type    | Required | Description | Field |
| ------- | ------- | -------- | ----------- | ----- |
| success | boolean | true     | `true`      |       |

**Success Example**

```json
{
  "success": true
}
```

**Error Response**

| Code | Status       | Description                 |     |
| ---- | ------------ | --------------------------- | --- |
| 400  | Bad Request  | Verification failed         |     |
| 401  | Unauthorized | Not authenticated           |     |
| 500  | Internal Server Error | Server error         |     |

**Error 400 Example**

```json
{
  "success": false,
  "message": "turnstile verification failed"
}
```

---

## Common Error Responses

All endpoints share the following standard error format.

| Code | Status                | Response Body                                                              |
| ---- | --------------------- | -------------------------------------------------------------------------- |
| 401  | Unauthorized          | `{ "success": false, "message": "unauthorized" }`                         |
| 403  | Forbidden             | `{ "success": false, "message": "insufficient permissions" }`             |
| 404  | Not Found             | `{ "success": false, "message": "resource not found" }`                   |
| 422  | Validation Error      | `{ "success": false, "message": "validation error", "errors": [...] }`    |
| 500  | Internal Server Error | `{ "success": false, "message": "internal server error" }`               |

**Error 401 Example**

```json
{
  "success": false,
  "message": "unauthorized"
}
```

**Error 403 Example**

```json
{
  "success": false,
  "message": "insufficient permissions"
}
```

**Error 404 Example**

```json
{
  "success": false,
  "message": "resource not found"
}
```

**Error 422 Example**

```json
{
  "success": false,
  "message": "validation error",
  "errors": [
    "field 'name' is required",
    "field 'quota' must be a positive integer"
  ]
}
```

**Error 500 Example**

```json
{
  "success": false,
  "message": "internal server error"
}
```

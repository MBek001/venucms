# VENU CIMS API Documentation for Frontend Developers

## Table of Contents
1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Authentication Endpoints](#authentication-endpoints)
4. [Superuser/User Management Endpoints](#superuser-endpoints)
5. [CRM Customer Management Endpoints](#crm-endpoints)
6. [Error Handling](#error-handling)
7. [Common Response Models](#common-response-models)

---

## Overview

**Base URL:** Your API base URL (default: `http://127.0.0.1:8000`)

**API Title:** Venu CIMS Table-Based Auth API
**Version:** 1.0.0

**CORS:** The API allows all origins (`*`) with credentials support.

**Interactive Documentation:** Available at `/docs` (Swagger UI)

---

## Authentication

### Authentication Method
The API uses **JWT Bearer Token** authentication with two types of tokens:
- **Access Token**: Short-lived token (default: 30 minutes) for API access
- **Refresh Token**: Long-lived token (default: 30 days) for getting new access tokens

### How to Authenticate

1. **Register** → Get email verification code → **Verify email** → Receive tokens
2. **Login** → Receive tokens
3. Use **access token** in `Authorization` header for all protected endpoints
4. When access token expires, use **refresh token** to get new token pair

### Token Usage
Include the access token in the `Authorization` header:
```
Authorization: Bearer <your_access_token>
```

### Token Response Format
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJ...",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJ...",
  "token_type": "bearer",
  "expires_in": 1800,
  "refresh_expires_in": 2592000
}
```

---

## Authentication Endpoints

### 1. Register New User
**POST** `/auth/register`

Register a new user account. An email verification code will be sent.

**Request Body:**
```json
{
  "email": "user@example.com",
  "name": "John",
  "surname": "Doe",
  "password": "your_password"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Ro'yxatdan o'tish muvaffaqiyatli! user@example.com ga tasdiqlash kodi yuborildi."
}
```

**Notes:**
- First user becomes superuser automatically
- Email must be unique
- User is inactive until email is verified

---

### 2. Verify Email
**POST** `/auth/verify-email`

Verify email with the code sent during registration.

**Request Body:**
```json
{
  "email": "user@example.com",
  "code": "123456"
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJ...",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJ...",
  "token_type": "bearer",
  "expires_in": 1800,
  "refresh_expires_in": 2592000
}
```

**Notes:**
- Activates the user account
- Returns token pair for immediate login
- Code expires after 30 minutes

---

### 3. Resend Verification Code
**POST** `/auth/resend-verification`

Resend email verification code if it expired or was lost.

**Request Body:**
```json
{
  "email": "user@example.com"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Yangi tasdiqlash kodi yuborildi"
}
```

---

### 4. Login
**POST** `/auth/login`

Login with email and password.

**Request Body (Form Data):**
```
username: user@example.com  (note: this is email, not username)
password: your_password
```

**Response (200 OK):**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJ...",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJ...",
  "token_type": "bearer",
  "expires_in": 1800,
  "refresh_expires_in": 2592000
}
```

**Error Responses:**
- `401`: Email or password incorrect
- `400`: Account is not active (email not verified)

---

### 5. Refresh Tokens
**POST** `/auth/refresh`

Get new token pair using refresh token.

**Request Body:**
```json
{
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJ..."
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJ...",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJ...",
  "token_type": "bearer",
  "expires_in": 1800,
  "refresh_expires_in": 2592000
}
```

**Notes:**
- Both access and refresh tokens are rotated (new pair returned)
- Old refresh token becomes invalid

---

### 6. Forgot Password
**POST** `/auth/forgot-password`

Request password reset code via email.

**Request Body:**
```json
{
  "email": "user@example.com"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Agar email mavjud bo'lsa, parol tiklash kodi yuborildi"
}
```

**Notes:**
- Always returns success even if email doesn't exist (security)
- Code expires after 30 minutes

---

### 7. Reset Password
**POST** `/auth/reset-password`

Reset password using the code sent via email.

**Request Body:**
```json
{
  "email": "user@example.com",
  "code": "123456",
  "new_password": "new_secure_password"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "Parol muvaffaqiyatli yangilandi"
}
```

---

### 8. Get Current User Info
**GET** `/auth/me`

Get information about the currently authenticated user.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "id": 1,
  "email": "user@example.com",
  "name": "John",
  "surname": "Doe",
  "is_active": true
}
```

---

## Superuser Endpoints

**Base Path:** `/superuser`

**Required Permission:** All endpoints require `is_superuser = true`

### 1. Get Superuser Dashboard
**GET** `/superuser/dashboard`

Get list of all users and statistics.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "users": [
    {
      "id": 1,
      "email": "user@example.com",
      "name": "John",
      "surname": "Doe",
      "is_active": true
    }
  ],
  "statistics": {
    "user_count": 10,
    "active_user_count": 8,
    "inactive_user_count": 2
  }
}
```

---

### 2. Get Today's Metrics
**GET** `/superuser/metrics/today`

Get today's customer metrics and statistics.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "today_customers": [
    {
      "id": 1,
      "full_name": "Customer Name",
      "platform": "Telegram",
      "username": "@username",
      "phone_number": "+998901234567",
      "status": "need_to_call",
      "assistant_name": "Assistant Name",
      "created_at": "2025-11-17T10:30:00"
    }
  ],
  "need_to_call_count": 5
}
```

---

### 3. Create User
**POST** `/superuser/users`

Create a new user (superuser only).

**Headers:**
```
Authorization: Bearer <access_token>
```

**Request Body:**
```json
{
  "email": "newuser@example.com",
  "name": "Jane",
  "surname": "Smith",
  "password": "secure_password",
  "is_active": true
}
```

**Response (200 OK):**
```json
{
  "message": "Foydalanuvchi muvaffaqiyatli yaratildi",
  "id": 5
}
```

---

### 4. Update User (Full Update)
**PUT** `/superuser/users/{user_id}`

Update user information (all fields).

**Headers:**
```
Authorization: Bearer <access_token>
```

**Request Body:**
```json
{
  "email": "updated@example.com",
  "name": "Jane",
  "surname": "Smith",
  "password": "new_password",
  "is_active": true
}
```

**Response (200 OK):**
```json
{
  "message": "Foydalanuvchi muvaffaqiyatli yangilandi"
}
```

**Notes:**
- All fields are optional
- Only provided fields will be updated

---

### 5. Update User (Partial Update)
**PATCH** `/superuser/users/{user_id}`

Partially update user information.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Request Body (only fields you want to update):**
```json
{
  "is_active": false
}
```

**Response (200 OK):**
```json
{
  "message": "Foydalanuvchi qisman yangilandi"
}
```

---

### 6. Delete User
**DELETE** `/superuser/users/{user_id}`

Delete a user.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "message": "Foydalanuvchi user@example.com muvaffaqiyatli o'chirildi"
}
```

---

### 7. Toggle User Active Status
**PATCH** `/superuser/users/{user_id}/toggle-active`

Toggle user's active/inactive status.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "is_active": false,
  "active_user_count": 7,
  "inactive_user_count": 3
}
```

---

## CRM Endpoints

**Base Path:** `/crm`

**Required Permission:** Active user authentication required

### Customer Status Values
```
- need_to_call
- contacted
- project_started
- continuing
- finished
- rejected
```

### Conversation Languages
```
- uz (Uzbek)
- ru (Russian)
- en (English)
```

---

### 1. Get Latest Customers
**GET** `/crm/customers/latest`

Get the most recent customers (default: 50).

**Headers:**
```
Authorization: Bearer <access_token>
```

**Query Parameters:**
- `limit` (optional, default: 50, max: 500): Number of customers to return

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "full_name": "Customer Name",
    "platform": "Telegram",
    "username": "@username",
    "phone_number": "+998901234567",
    "status": "need_to_call",
    "assistant_name": "Assistant Name",
    "notes": "Some notes",
    "audio_file_id": "telegram_file_id",
    "audio_url": "http://api.example.com/crm/customers/audio/file_id",
    "conversation_language": "uz",
    "created_at": "2025-11-17T10:30:00"
  }
]
```

**Notes:**
- Sensitive data (full_name, phone_number) is automatically decrypted
- Audio URL is generated if audio_file_id exists

---

### 2. Get Customer Detail
**GET** `/crm/detail/{customer_id}`

Get detailed information about a specific customer.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "id": 1,
  "full_name": "Customer Name",
  "platform": "Telegram",
  "username": "@username",
  "phone_number": "+998901234567",
  "status": "need_to_call",
  "assistant_name": "Assistant Name",
  "notes": "Some notes",
  "audio_file_id": "telegram_file_id",
  "audio_url": "http://api.example.com/crm/customers/audio/file_id",
  "conversation_language": "uz",
  "created_at": "2025-11-17T10:30:00"
}
```

**Error Responses:**
- `404`: Customer not found

---

### 3. Get CRM Dashboard
**GET** `/crm/dashboard`

Get customers list with filters and statistics.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Query Parameters:**
- `search` (optional): Search term (searches in name, phone, platform, username, assistant, status)
- `status_filter` (optional): Filter by customer status
- `show_all` (optional, default: false): Show all customers ignoring status filter

**Response (200 OK):**
```json
{
  "customers": [
    {
      "id": 1,
      "full_name": "Customer Name",
      "platform": "Telegram",
      "username": "@username",
      "phone_number": "+998901234567",
      "status": "need_to_call",
      "assistant_name": "Assistant Name",
      "notes": "Some notes",
      "audio_file_id": "telegram_file_id",
      "audio_url": "http://api.example.com/crm/customers/audio/file_id",
      "conversation_language": "uz",
      "created_at": "2025-11-17T10:30:00"
    }
  ],
  "status_stats": {
    "total_customers": 100,
    "need_to_call": 20,
    "contacted": 30,
    "project_started": 15,
    "continuing": 20,
    "finished": 10,
    "rejected": 5
  },
  "status_dict": {
    "need_to_call": 20,
    "contacted": 30
  },
  "status_percentages": {
    "need_to_call": 20.0,
    "contacted": 30.0
  },
  "status_choices": [
    {
      "value": "need_to_call",
      "label": "Need To Call"
    }
  ],
  "selected_status": null,
  "period_stats": {
    "today": 5,
    "this_week": 15,
    "this_month": 40,
    "last_3_months": 80,
    "last_6_months": 95,
    "last_year": 100
  }
}
```

**Notes:**
- Search is performed on decrypted data
- Data is decrypted before being returned

---

### 4. Get Period Statistics
**GET** `/crm/stats/period`

Get customer statistics by time periods.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "period_stats": {
    "today": 5,
    "this_week": 15,
    "this_month": 40,
    "last_3_months": 80,
    "last_6_months": 95,
    "last_year": 100
  },
  "generated_at": "2025-11-17T10:30:00"
}
```

---

### 5. Create Customer
**POST** `/crm/customers`

Create a new customer with optional audio file.

**Headers:**
```
Authorization: Bearer <access_token>
Content-Type: multipart/form-data
```

**Request Body (Form Data):**
```
full_name: Customer Name (required)
platform: Telegram (required)
phone_number: +998901234567 (required)
status: need_to_call (required, enum)
username: @username (optional)
assistant_name: Assistant Name (optional)
notes: Some notes (optional)
conversation_language: uz (optional, default: uz)
audio: <audio_file> (optional, supports MP3, OGG, WAV, M4A)
```

**Response (200 OK):**
```json
{
  "message": "Mijoz muvaffaqiyatli yaratildi",
  "id": 15
}
```

**Notes:**
- `full_name` and `phone_number` are automatically encrypted before storage
- Audio file is uploaded to Telegram and stored as `audio_file_id`
- Supported audio formats: MP3, OGG, WAV, M4A, etc.

**Error Responses:**
- `400`: Invalid audio file format or empty required fields

---

### 6. Update Customer (Full Update)
**PUT** `/crm/customers/{customer_id}`

Update customer information (all fields).

**Headers:**
```
Authorization: Bearer <access_token>
Content-Type: multipart/form-data
```

**Request Body (Form Data - all optional):**
```
full_name: Updated Name
platform: Instagram
phone_number: +998901234567
customer_status: contacted
username: @newusername
assistant_name: New Assistant
notes: Updated notes
conversation_language: ru
audio: <new_audio_file>
```

**Response (200 OK):**
```json
{
  "message": "Mijoz ma'lumotlari muvaffaqiyatli yangilandi"
}
```

**Notes:**
- Only provided fields will be updated
- Sensitive fields are re-encrypted
- If new audio is provided, old audio is replaced

**Error Responses:**
- `404`: Customer not found
- `400`: Invalid audio file or no data to update

---

### 7. Update Customer (Partial Update)
**PATCH** `/crm/customers/{customer_id}`

Partially update customer information.

**Headers:**
```
Authorization: Bearer <access_token>
Content-Type: multipart/form-data
```

**Request Body (Form Data - all optional):**
```
customer_status: contacted
notes: Additional notes
```

**Response (200 OK):**
```json
{
  "message": "Mijoz ma'lumotlari qisman yangilandi"
}
```

---

### 8. Delete Customer
**DELETE** `/crm/customers/{customer_id}`

Delete a customer.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "message": "Mijoz Customer Name muvaffaqiyatli o'chirildi"
}
```

**Error Responses:**
- `404`: Customer not found

---

### 9. Bulk Delete Customers
**DELETE** `/crm/customers/bulk-delete`

Delete multiple customers at once.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Request Body:**
```json
{
  "customer_ids": [1, 2, 3, 4, 5]
}
```

**Response (200 OK):**
```json
{
  "message": "5 ta mijoz muvaffaqiyatli o'chirildi"
}
```

**Error Responses:**
- `400`: Empty customer IDs list

---

### 10. Get Customer Audio
**GET** `/crm/customers/audio/{file_id}`

Download or stream customer audio file.

**Response:**
- Returns audio stream with `audio/mpeg` content type
- Can be played directly in browser or downloaded

**Error Responses:**
- `500`: Telegram error or audio not found

---

### 11. Get Customer Statistics
**GET** `/crm/stats`

Get overall customer statistics.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response (200 OK):**
```json
{
  "total_customers": 100,
  "need_to_call": 20,
  "contacted": 30,
  "project_started": 15,
  "continuing": 20,
  "finished": 10,
  "rejected": 5,
  "status_dict": {
    "need_to_call": 20,
    "contacted": 30
  },
  "status_percentages": {
    "need_to_call": 20.0,
    "contacted": 30.0
  }
}
```

---

### 12. Filter Customers by Status
**GET** `/crm/customers/filter/status`

Filter customers by specific status.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Query Parameters:**
- `status_filter` (required): Customer status (need_to_call, contacted, etc.)

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "full_name": "Customer Name",
    "platform": "Telegram",
    "username": "@username",
    "phone_number": "+998901234567",
    "status": "need_to_call",
    "assistant_name": "Assistant Name",
    "notes": "Some notes",
    "audio_file_id": "telegram_file_id",
    "conversation_language": "uz",
    "created_at": "2025-11-17T10:30:00"
  }
]
```

**Error Responses:**
- `404`: No customers found with given status

---

### 13. Filter Customers by Platform
**GET** `/crm/customers/filter/platform`

Filter customers by platform (case-insensitive).

**Headers:**
```
Authorization: Bearer <access_token>
```

**Query Parameters:**
- `platform` (required): Platform name (e.g., "Telegram", "Instagram")

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "full_name": "Customer Name",
    "platform": "Telegram",
    "username": "@username",
    "phone_number": "+998901234567",
    "status": "need_to_call",
    "assistant_name": "Assistant Name",
    "notes": "Some notes",
    "audio_file_id": "telegram_file_id",
    "conversation_language": "uz",
    "created_at": "2025-11-17T10:30:00"
  }
]
```

**Error Responses:**
- `404`: No customers found for given platform

---

### 14. Filter Customers by Date Range
**GET** `/crm/customers/filter/date`

Filter customers by date range.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Query Parameters:**
- `start_date` (required): Start date (YYYY-MM-DD)
- `end_date` (optional): End date (YYYY-MM-DD), defaults to start_date

**Example:**
```
GET /crm/customers/filter/date?start_date=2025-11-01&end_date=2025-11-17
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "full_name": "Customer Name",
    "platform": "Telegram",
    "username": "@username",
    "phone_number": "+998901234567",
    "status": "need_to_call",
    "assistant_name": "Assistant Name",
    "notes": "Some notes",
    "audio_file_id": "telegram_file_id",
    "conversation_language": "uz",
    "created_at": "2025-11-17T10:30:00"
  }
]
```

**Error Responses:**
- `404`: No customers found in date range

---

### 15. Export All Customers to Excel
**GET** `/crm/customers/export-all.xlsx`

Export all customers to Excel file.

**Headers:**
```
Authorization: Bearer <access_token>
```

**Response:**
- Downloads Excel file (`.xlsx`) with all customer data
- Filename format: `customers_YYYYMMDD_HHMMSS.xlsx`
- Contains decrypted customer data

**Excel Columns:**
1. ID
2. Full name
3. Platform
4. Username
5. Phone number
6. Status
7. Assistant
8. Notes
9. Audio URL
10. Conversation lang
11. Created at

---

### 16. Create Customer via Public API
**POST** `/crm/api/customers`

Create customer without authentication (public API endpoint).

**Request Body:**
```json
{
  "full_name": "Customer Name",
  "platform": "Telegram",
  "username": "@username",
  "phone_number": "+998901234567",
  "status": "need_to_call",
  "assistant_name": "Assistant Name",
  "notes": "Some notes"
}
```

**Response (200 OK):**
```json
{
  "message": "Mijoz muvaffaqiyatli yaratildi",
  "id": 25
}
```

**Notes:**
- No authentication required
- Data is automatically encrypted
- Default status: `need_to_call`

---

## Error Handling

### Common HTTP Status Codes

| Code | Meaning | Description |
|------|---------|-------------|
| 200 | OK | Request successful |
| 400 | Bad Request | Invalid request data or validation error |
| 401 | Unauthorized | Missing or invalid token |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource not found |
| 500 | Internal Server Error | Server error |

### Error Response Format

```json
{
  "detail": "Error message describing what went wrong"
}
```

### Common Errors

**401 Unauthorized:**
```json
{
  "detail": "Token noto'g'ri yoki mavjud emas"
}
```

**403 Forbidden:**
```json
{
  "detail": "Faqat Superuser ushbu amalni bajara oladi"
}
```

**400 Bad Request:**
```json
{
  "detail": "Email allaqachon mavjud"
}
```

**404 Not Found:**
```json
{
  "detail": "Mijoz topilmadi"
}
```

---

## Common Response Models

### SuccessResponse
```json
{
  "success": true,
  "message": "Operation successful message"
}
```

### CreateResponse
```json
{
  "message": "Resource created successfully",
  "id": 123
}
```

### TokenPair
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJ...",
  "refresh_token": "eyJ0eXAiOiJKV1QiLCJ...",
  "token_type": "bearer",
  "expires_in": 1800,
  "refresh_expires_in": 2592000
}
```

---

## Best Practices for Frontend Integration

### 1. Token Management
```javascript
// Store tokens securely
localStorage.setItem('access_token', response.access_token);
localStorage.setItem('refresh_token', response.refresh_token);

// Add token to requests
const headers = {
  'Authorization': `Bearer ${localStorage.getItem('access_token')}`
};
```

### 2. Automatic Token Refresh
```javascript
// When you get 401 error, refresh the token
if (error.status === 401) {
  const refreshToken = localStorage.getItem('refresh_token');
  const response = await fetch('/auth/refresh', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ refresh_token: refreshToken })
  });

  if (response.ok) {
    const data = await response.json();
    localStorage.setItem('access_token', data.access_token);
    localStorage.setItem('refresh_token', data.refresh_token);
    // Retry the original request
  }
}
```

### 3. Form Data for File Uploads
```javascript
// Creating customer with audio file
const formData = new FormData();
formData.append('full_name', 'Customer Name');
formData.append('platform', 'Telegram');
formData.append('phone_number', '+998901234567');
formData.append('status', 'need_to_call');
formData.append('audio', audioFile); // File object

const response = await fetch('/crm/customers', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${accessToken}`
    // Don't set Content-Type, browser will set it with boundary
  },
  body: formData
});
```

### 4. Handling Errors
```javascript
async function apiCall(url, options) {
  try {
    const response = await fetch(url, options);

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.detail || 'Something went wrong');
    }

    return await response.json();
  } catch (error) {
    console.error('API Error:', error.message);
    // Show error to user
    alert(error.message);
  }
}
```

### 5. Audio Playback
```javascript
// Playing customer audio
const audioUrl = customer.audio_url;
const audio = new Audio(audioUrl);
audio.play();

// Or use HTML5 audio element
<audio controls src={customer.audio_url} />
```

---

## Data Security Notes

1. **Encryption**: Customer `full_name` and `phone_number` are automatically encrypted in the database and decrypted when retrieved
2. **Audio Storage**: Audio files are stored in Telegram servers, only file IDs are saved in database
3. **Token Security**:
   - Access tokens expire after 30 minutes
   - Refresh tokens expire after 30 days
   - Tokens use HS256 JWT algorithm
4. **Password Security**: Passwords are hashed using bcrypt before storage

---

## Support

For API issues or questions:
- Interactive API Documentation: `/docs`
- Check error messages for specific guidance
- Ensure tokens are fresh and valid
- Verify required fields are provided

---

**Last Updated:** 2025-11-17
**API Version:** 1.0.0

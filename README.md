# 🔐 Broken Auth Assignment – Fixed

This project was an intentionally broken authentication backend built using Node.js and Express.

The goal was to debug and fix the complete authentication flow including:

- Login API
- OTP Verification
- JWT Token Generation
- Protected Route Access

---

## 🚀 Tech Stack

- Node.js
- Express.js
- JWT (jsonwebtoken)
- Cookie-based session handling

---

## 🛠 Issues Identified & Fixed

### 1️⃣ Login Route Issues
- Session was not properly stored.
- Ensured loginSessionId and OTP were correctly generated.
- Confirmed OTP logs correctly in console.

### 2️⃣ OTP Verification Issues
- Fixed data type mismatch between stored OTP and incoming OTP.
- Ensured session validation works correctly.
- Properly set session cookie after verification.

### 3️⃣ JWT Token Generation
- Fixed session retrieval from cookie.
- Ensured JWT secret consistency.
- Corrected token expiration handling.

### 4️⃣ Protected Route
- Fixed Authorization header parsing.
- Ensured proper Bearer token extraction.
- Verified token using correct secret.
- Confirmed middleware calls `next()` correctly.

---

## 🧪 How to Run Locally

```bash
git clone <your-repo-link>
cd Backend-Assignment-by-ConversAllabs
npm install
npm start
```

Server runs at:

```
http://localhost:3000
```

---

## 🔄 Authentication Flow

### 1️⃣ Login

```
POST /auth/login
```

Returns:

```json
{
  "loginSessionId": "xxxxx"
}
```

OTP is logged in console.

---

### 2️⃣ Verify OTP

```
POST /auth/verify-otp
```

Returns:

```json
{
  "message": "OTP verified"
}
```

---

### 3️⃣ Generate Token

```
POST /auth/token
```

Returns:

```json
{
  "access_token": "JWT_TOKEN",
  "expires_in": 900
}
```

---

### 4️⃣ Access Protected Route

```
GET /protected
```

Returns:

```json
{
  "message": "Access granted",
  "success_flag": "FLAG-YWJoaXNoZWtAZ21haWwuY29tX0NPTVBMRVRFRF9BU1NJR05NRU5U"
}
```

---

## ✅ Final Success Flag

```
FLAG-YWJoaXNoZWtAZ21haWwuY29tX0NPTVBMRVRFRF9BU1NJR05NRU5U
```

---

## 🎯 Conclusion

The complete authentication flow was successfully debugged and restored:

- Session handling works correctly
- OTP validation works correctly
- JWT signing and verification works
- Protected route secured properly

This assignment demonstrates backend debugging skills, authentication flow understanding, and JWT-based authorization handling.

## 👨‍💻 Candidate
Abhishek Kumar
Email: akabhi0736@gmail.com

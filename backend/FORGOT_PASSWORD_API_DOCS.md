# User Authentication: Forgot Password API Documentation

This document provides request and response structures for the "Forgot Password" flow in the `user-admin-service` (Port **8083**).

---

## 1. Request Password Reset OTP

Use this endpoint to trigger a password reset. The system will generate a 6-digit OTP and send it to the user's registered email address.

- **Endpoint**: `POST /user/forgot-password`
- **Request Body**: `ForgotPasswordRequest`

**Request JSON**:

```json
{
  "email": "user@example.com"
}
```

**Response JSON (Success)**:

```json
{
  "status": "success",
  "message": "Password reset OTP sent to your email.",
  "userId": 45,
  "email": "user@example.com"
}
```

**Response JSON (Error - User Not Found)**:

```json
{
  "status": "error",
  "message": "User not found with this email",
  "userId": null,
  "email": "invalid@example.com"
}
```

---

## 2. Reset Password

Use this endpoint after the user has received the OTP. It verifies the OTP and updates the user's password.

- **Endpoint**: `POST /user/reset-password`
- **Request Body**: `ResetPasswordRequest`

**Request JSON**:

```json
{
  "email": "user@example.com",
  "otp": "123456",
  "newPassword": "newSecurePassword123"
}
```

**Required Fields:**
- `email`: The user's registered email.
- `otp`: The 6-digit code received via email.
- `newPassword`: The new password (should be at least 8 characters).

**Response JSON (Success)**:

```json
{
  "status": "success",
  "message": "Password has been reset successfully.",
  "userId": 45,
  "email": "user@example.com"
}
```

**Response JSON (Error - Invalid/Expired OTP)**:

```json
{
  "status": "error",
  "message": "Invalid or expired OTP",
  "userId": 45,
  "email": "user@example.com"
}
```

---

## Key Integration Notes for Frontend:

1. **OTP Validity**: OTPs are valid for **5 minutes** from the time they are generated.
2. **Security**: Passwords are multi-step verified and stored using `BCrypt` hashing. 
3. **Flow**:
   - Step 1: User enters email → Call `/user/forgot-password`.
   - Step 2: User enters OTP and New Password → Call `/user/reset-password`.
   - Step 3: Success message displayed → Redirect to Login.

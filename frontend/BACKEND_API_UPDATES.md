# Backend API Updates - Version 2.0

This document covers all recent backend API changes for the mobile/native team integration.

---

## 1. Multi-Gym Support

Members and Trainers can now belong to multiple gyms. A single user email can:

- Be a **Member** in Gym A and a **Trainer** in Gym B ✅
- Be a **Member** in multiple gyms ✅
- Be a **Trainer** in multiple gyms ✅
- **NOT** be both a Member and Trainer in the same gym ❌

---

## 2. Member Registration APIs

### 2.1 Admin Adds Member

**Endpoint:** `POST /member/admin/add-multiple`

**Request:**

```json
[
  {
    "email": "john@example.com",
    "fullName": "John Doe",
    "phoneNo": "9876543210",
    "gymId": 1,
    "joiningDate": "2026-01-20",
    "monthsPaid": 3,
    "monthsFree": 1,
    "fromHour": 6,
    "fromMinute": 0,
    "fromPeriod": "AM",
    "toHour": 8,
    "toMinute": 0,
    "toPeriod": "AM",
    "registrationFee": 500.0,
    "planPrice": 3000.0,
    "discount": 200.0,
    "paymentMethod": "CASH"
  }
]
```

**Response:**

```json
{
  "success": true,
  "message": "1 members added successfully and registration links sent"
}
```

### 2.2 Member Completes Registration

**Endpoint:** `POST /member/complete-registration`

**Request:**

```json
{
  "token": "uuid-from-email-link",
  "username": "johndoe",
  "password": "securePassword123",
  "dateOfBirth": "1995-05-15",
  "gender": "Male",
  "fitnessGoal": "Weight Loss",
  "workoutTimeSlot": "06:00 AM to 08:00 AM",
  "age": 28
}
```

**Response:**

```json
{
  "success": true,
  "message": "Registration completed successfully"
}
```

### 2.3 Get All Members (Admin - All Gyms)

**Endpoint:** `GET /member/admin/all/my-members`

**Headers:** `Authorization: Bearer {jwt_token}`

**Response:**

```json
[
  {
    "memberId": 1,
    "userId": 10,
    "fullName": "John Doe",
    "email": "john@example.com",
    "phoneNo": "9876543210",
    "membershipPlan": "3 months + 1 free",
    "joiningDate": "2026-01-20",
    "gymName": "PowerFit Gym",
    "isActive": true
  }
]
```

### 2.4 Get Members by Gym

**Endpoint:** `GET /member/gym/{gymId}`

**Response:** Same as 2.3

### 2.5 Search Members (Admin)

**Endpoint:** `GET /member/search?keyword=john`

**Response:** Same as 2.3

---

## 3. Trainer Registration APIs

### 3.1 Admin Adds Trainers

**Endpoint:** `POST /trainer/admin/add-trainers`

**Request:**

```json
[
  {
    "email": "trainer@example.com",
    "fullName": "Mike Johnson",
    "phoneNo": "9123456789",
    "specialization": "STRENGTH & CONDITIONING",
    "experienceYears": 5,
    "gymId": 1
  }
]
```

**Response:**

```json
[
  {
    "trainer": {
      "trainerId": 12,
      "fullName": "Mike Johnson",
      "email": "trainer@example.com",
      "specialization": "STRENGTH & CONDITIONING",
      "experienceYears": 5
    },
    "message": "Trainer added successfully. Registration link sent."
  }
]
```

### 3.2 Trainer Completes Registration

**Endpoint:** `POST /trainer/complete-registration`

**Request:**

```json
{
  "token": "uuid-from-email-link",
  "username": "mikejohnson",
  "password": "trainerPass456",
  "dateOfBirth": "1988-10-20",
  "gender": "Male"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Trainer registration completed successfully! You can now log in."
}
```

### 3.3 Get All Trainers (Admin - All Gyms)

**Endpoint:** `GET /trainer/admin/all/my-trainers`

**Headers:** `Authorization: Bearer {jwt_token}`

**Response:**

```json
[
  {
    "trainerId": 12,
    "fullName": "Mike Johnson",
    "email": "trainer@example.com",
    "phoneNo": "9123456789",
    "specialization": "STRENGTH & CONDITIONING",
    "experienceYears": 5,
    "gymName": "PowerFit Gym"
  }
]
```

### 3.4 Get Trainers by Gym

**Endpoint:** `GET /trainer/gym/{gymId}`

**Response:** Same as 3.3

### 3.5 Search Trainers (Admin)

**Response:** Same as 3.3

### 3.6 Resend Trainer Invite (Admin)

**Endpoint:** `POST /trainer/admin/trainer/{userId}/resend`

**Headers:** `Authorization: Bearer {jwt_token}`

**Response:**

```json
{
  "success": true,
  "message": "Registration link resent successfully!"
}
```

### 3.7 Update Trainer Profile (Admin)

**Endpoint:** `PUT /trainer/{trainerId}`

**Headers:** `Authorization: Bearer {jwt_token}`

**Request:**

```json
{
  "specialization": "YOGA & FLEXIBILITY",
  "experienceYears": 8,
  "phoneNo": "9123456799",
  "salary": 45000.0,
  "status": "ACTIVE"
}
```

**Response:** Returns the updated Trainer object.

### 3.8 Delete Trainer (Admin)

**Endpoint:** `DELETE /trainer/{trainerId}`

**Headers:** `Authorization: Bearer {jwt_token}`

**Response:**

```json
{
  "success": true,
  "message": "Trainer deleted successfully (soft delete)"
}
```

---

## 4. Gym Management APIs

### 4.1 Soft Delete Gym

**Endpoint:** `DELETE /gym/{gymId}`

**Headers:** `Authorization: Bearer {jwt_token}`

**Response:**

```json
{
  "success": true,
  "message": "Gym deleted successfully (soft delete)"
}
```

### 4.2 Force Delete Gym

**Endpoint:** `DELETE /gym/{gymId}/force`

**Headers:** `Authorization: Bearer {jwt_token}`

**Response:**

```json
{
  "success": true,
  "message": "Gym and all associated data permanently deleted"
}
```

> **⚠️ WARNING:** Force delete removes:
>
> - All members in the gym
> - All trainers in the gym
> - All attendance records
> - The gym itself

### 4.3 Get All Active Gyms (Admin)

**Endpoint:** `GET /gym/admin/all`

**Headers:** `Authorization: Bearer {jwt_token}`

**Response:**

```json
[
  {
    "gymId": 1,
    "gymName": "PowerFit Gym",
    "address": "123 Main St",
    "city": "Mumbai",
    "state": "Maharashtra",
    "contactNumber": "9876543210",
    "isActive": true
  }
]
```

---

## 5. Important Filtering Updates

### 5.1 Inactive Gym Filtering

All member and trainer lists now **automatically exclude** entries from inactive gyms. If you deactivate a gym:

- Its members will NOT appear in the "All Gyms" view
- Its trainers will NOT appear in the "All Gyms" view
- Search results will exclude them

### 5.2 Email Uniqueness Rules

- ✅ Same email can be a Member in Gym A and Trainer in Gym B
- ✅ Same email can be a Member in Gym A and Gym C
- ❌ Same email **cannot** be both Member and Trainer in Gym A

**Error Response (if violated):**

```json
{
  "success": false,
  "message": "User is already registered as a trainer in this gym."
}
```

---

## 6. Frontend URL Configuration

All registration emails now point to: `http://localhost:5173`

Update your frontend routes:

- Member registration: `/member/register/complete?token={token}`
- Trainer registration: `/trainer/register/complete?token={token}`

---

## 7. Dropdown Implementation Guide

### For "All Gyms" Dropdown in Member Panel:

```javascript
// Fetch all gyms
const gyms = await fetch("/gym/admin/all", {
  headers: { Authorization: `Bearer ${token}` },
});

// Fetch members for selected gym
const members =
  gymId === "all"
    ? await fetch("/member/admin/all/my-members")
    : await fetch(`/member/gym/${gymId}`);
```

### For "All Gyms" Dropdown in Trainer Panel:

```javascript
// Fetch all gyms (same as above)
const gyms = await fetch("/gym/admin/all", {
  headers: { Authorization: `Bearer ${token}` },
});

// Fetch trainers for selected gym
const trainers =
  gymId === "all"
    ? await fetch("/trainer/admin/all/my-trainers")
    : await fetch(`/trainer/gym/${gymId}`);
```

---

## 8. Base URL

All endpoints use base URL: `http://localhost:8083`

Example: `http://localhost:8083/member/admin/all/my-members`

---

## 9. Common Error Responses

### 400 Bad Request

```json
{
  "success": false,
  "message": "Invalid or expired registration token"
}
```

### 401 Unauthorized

```json
{
  "success": false,
  "message": "Unauthorized"
}
```

### 404 Not Found

```json
{
  "success": false,
  "message": "Gym not found"
}
```

---

## 10. Breaking Changes

1. **Multi-Gym Support:** Users can now have multiple profiles across different gyms
2. **Inactive Gym Filtering:** Lists automatically exclude data from deactivated gyms
3. **Cross-Role Validation:** System prevents Member-Trainer duplication in the same gym
4. **Frontend URL:** Changed from `localhost:3000` to `localhost:5173`

---

## 11. Attendance Management APIs

### 11.1 Get Gym Attendance (Admin)

**Endpoint:** `GET /attendance/admin/gym/{gymId}`

**URL Parameters:**

- `gymId`: Specific ID or `0` for **All Gyms**
- `date`: (Optional) `YYYY-MM-DD`. If omitted (or checkbox "ALL" is checked), it shows a summary fallback or roster history.
- `sortBy`: `date` or `name`
- `direction`: `asc` or `desc`

**Headers:** `Authorization: Bearer {jwt_token}`

**Behavior Updates:**

- ✅ **All Gyms Support:** Send `gymId=0` to see attendance logs across all your facilities.
- ✅ **Inactive Gyms:** Data from deactivated gyms is automatically hidden.
- ✅ **All Dates (Null Date):** If no date is passed, the API now ensures the member/trainer roster is still visible even if no attendance has been marked yet.

### 11.2 Admin Profile API

**Endpoint:** `GET /admin/profile/me`

**Headers:** `Authorization: Bearer {jwt_token}`

**Response (Admin Profile):**

```json
{
  "userId": 1,
  "fullName": "Admin Name",
  "email": "admin@gym.com",
  "phoneNo": "1234567890",
  "role": "ADMIN",
  "address": "123 Gym Street",
  "gender": "Male",
  "dateOfBirth": "1990-01-01",
  "gyms": [
    {
      "gymId": 1,
      "gymName": "PowerFit Gym",
      "address": "123 Main St",
      "city": "Mumbai",
      "isActive": true
    }
  ]
}
```

---

## 12. Base URLs by Service

- **User/Member/Trainer/Gym:** `http://localhost:8083`
- **Attendance:** `http://localhost:8085` (Update your mobile app config if using different ports)

---

---

## 13. E2EE Troubleshooting (Chat)

If a user experiences "[Decryption Failed]" due to forgotten passwords or device changes, use this API to reset their key pair.

### 13.1 Reset Chat Keys

**Endpoint:** `DELETE /chat/sync-keys`

**Headers:** `Authorization: Bearer {jwt_token}`

**Response:**

```json
{
  "message": "Encryption keys reset successfully. Please generate new keys."
}
```

> **NOTE:** After calling this, the app should generate a fresh KeyPair and call `POST /chat/sync-keys`.

---

**Last Updated:** January 26, 2026  
**Backend Version:** 2.2  
**Contact:** Backend Team

# Admin Portal: Member & Trainer API Documentation

This document provides request and response structures for managing Members and Trainers via the `user-admin-service` (Port **8083**).

---

## 1. Member Management (Port 8083)

### **A. Add New Members (Bulk)**

Admin registers new members. Invite links are sent via email.

- **Endpoint**: `POST /member/admin/add-multiple`
- **Request Body**: `List<AddMemberRequest>`

**Request JSON**:

```json
[
  {
    "fullName": "Jane Doe",
    "email": "jane@example.com",
    "phoneNo": "9876543210",
    "joiningFee": 500.0,
    "discount": 100.0,
    "paymentMode": "CASH",
    "joiningDate": "2026-01-26",
    "gymId": 1,
    "planId": 3
  }
]
```

**Required Fields:** `fullName`, `email`, `phoneNo`, `joiningFee`, `paymentMode`, `joiningDate`, `gymId`, `planId`.
**Optional Fields:** `discount` (defaults to 0.0 if omitted).

**Note:** The system will generate a secure registration link and send it via email. The member clicks this link to complete their registration by setting a username and password.


**Response JSON**:

```json
{
  "success": true,
  "message": "1 members added successfully..."
}
```

---

### **B. Update/Renew Member (Admin)**

Updates member details or renews membership.

- **Endpoint**: `PUT /member/admin/{memberId}`
- **Auth**: Admin JWT required.
- **Request JSON**:

```json
{
  "fullName": "Jane Updated",
  "email": "jane.new@example.com",
  "phoneNo": "9876543210",
  "workoutTimeSlot": "05:00 PM - 07:00 PM",
  "monthsPaid": 6,
  "monthsFree": 0,
  "planPrice": 5000.0,
  "discount": 500.0,
  "paymentMethod": "UPI"
}
```

---

### **C. Delete Member (Soft Delete)**

Removes member from active list by marking them as deleted.

- **Endpoint**: `DELETE /member/admin/{memberId}`
- **Auth**: Admin JWT required.
- **Response JSON**:
```json
{
  "success": true,
  "message": "Member deleted successfully (soft delete)"
}
```

---

## 2. Trainer Management (Port 8083)

### **A. Add New Trainers (Bulk)**

Admin registers new trainers. Invite links are sent via email.

- **Endpoint**: `POST /trainer/admin/add-trainers`
- **Request Body**: `List<AddTrainerRequest>`

**Request JSON**:

```json
[
  {
    "fullName": "Mike Ross",
    "email": "mike@gym.com",
    "phoneNo": "9988776655",
    "specialization": "Yoga, Cardio",
    "experienceYears": 5,
    "gymId": 1
  }
]
```

**Response JSON**:

```json
[
  {
    "trainerId": 12,
    "userId": 45,
    "fullName": "Mike Ross",
    "email": "mike@gym.com",
    "specialization": "Yoga, Cardio",
    "message": "Trainer added successfully..."
  }
]
```

---

### **B. Update Trainer Details (Admin)**

Updates trainer information like experience, specialization, or status.

- **Endpoint**: `PUT /trainer/admin/{trainerId}`
- **Auth**: Admin JWT required.
- **Request JSON**:

```json
{
  "specialization": "Bodybuilding, Nutrition",
  "experienceYears": 7,
  "availability": "Available",
  "phoneNo": "9988776655",
  "salary": 35000.0,
  "status": "ACTIVE"
}
```

**Response JSON**:
Returns the updated `Trainer` object.

---

### **C. Delete Trainer (Soft Delete)**

Removes trainer from active list by marking them as deleted.

- **Endpoint**: `DELETE /trainer/admin/{trainerId}`
- **Auth**: Admin JWT required.
- **Response JSON**:
```json
{
  "success": true,
  "message": "Trainer deleted successfully (soft delete)"
}
```

---

## 3. Gym & Plan Management (Port 8083)

### **A. Get Minimal Gym List**

Retrieve a lightweight list of gyms (ID and Name) managed by the logged-in admin. Use this for dropdowns when adding members, trainers, or plans.

- **Endpoint**: `GET /gym/minimal-list`
- **Auth**: Admin JWT required.

**Response JSON**:

```json
[
  {
    "gymId": 1,
    "gymName": "Elite Fitness Center"
  },
  {
    "gymId": 5,
    "gymName": "Powerhouse Gym"
  }
]
```

---

### **B. Add New Plan**

Admin creates a new subscription plan for a specific gym.

- **Endpoint**: `POST /user/plans`
- **Auth**: Admin JWT required.

**Request JSON**:

```json
{
  "name": "Gold Membership",
  "durationMonths": 12,
  "price": 10000.0,
  "freeMonths": 2,
  "gym": {
    "gymId": 1
  }
}
```

**Response JSON**:
Returns the created `Plan` object including its new `id`.

---

### **C. Edit a Plan**

Admin updates an existing plan's details (name, price, duration, free months).

- **Endpoint**: `PUT /user/plans/{id}`
- **Auth**: Admin JWT required.
- **Path Variable**: `id` — the `id` of the plan to update.

**Request JSON**:

```json
{
  "name": "Platinum Membership",
  "durationMonths": 6,
  "price": 6000.0,
  "freeMonths": 1
}
```

> **Note**: You do **not** need to send the `gym` object in the update request.

**Response JSON**:
Returns the updated `Plan` object.

---

### **D. Delete (Deactivate) a Plan**

Soft-deletes a plan by marking it as inactive. The plan is not permanently removed from the database.

- **Endpoint**: `DELETE /user/plans/{id}`
- **Auth**: Admin JWT required.
- **Path Variable**: `id` — the `id` of the plan to deactivate.

**Request Body**: None required.

**Response**:
```
Plan deactivated successfully
```

> **Note**: After deactivation, the plan will no longer appear in the `GET /user/plans?gymId=...` list, which only returns active plans.

---

### **E. Get Plans by Gym**

Fetches all active plans for a specific gym. Use this to populate plan dropdowns in the Member Registration form.

- **Endpoint**: `GET /user/plans?gymId={gymId}`
- **Auth**: Admin JWT required.
- **Query Param**: `gymId` — the `gymId` of the gym.

**Response JSON**:

```json
[
  {
    "id": 3,
    "name": "Gold Membership",
    "durationMonths": 12,
    "price": 10000.0,
    "freeMonths": 2,
    "isActive": true,
    "createdAt": "2026-01-01T10:00:00"
  }
]
```

---

## Key Notes for Frontend:

1. **Time Slots**: Both Members and Trainers now use simple strings (e.g., `"06:00 AM - 08:00 AM"`) for timing fields.
2. **Bulk Operations**: "Add" APIs for both Member and Trainer accept an **Array** of objects.
3. **Calculations**: `totalAmount` for members is calculated on the server; no need to send it in the request.
4. **Plan Flow**: Use `GET /gym/minimal-list` → select a gym → call `GET /user/plans?gymId=X` to list existing plans or `POST /user/plans` to add a new one.
5. **Plan Delete**: `DELETE /user/plans/{id}` is a **soft delete**; the plan record stays in the DB but is hidden from active listings.

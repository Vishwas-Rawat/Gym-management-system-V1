# Get Members Assigned to Trainer API

**Endpoint:** `GET /member/gym/{gymId}/trainer/{trainerId}/members`

## Description

Retrieves a list of all **active members** currently assigned to a specific trainer within a specific gym location. Returns full profile details including membership status, expiration, and personal metrics.

## Request Details

| Method | URL                                             | Accessibility                     |
| :----- | :---------------------------------------------- | :-------------------------------- |
| `GET`  | `/member/gym/:gymId/trainer/:trainerId/members` | **Private** (Requires Auth Token) |

### Path Parameters

| Parameter   | Type     | Required | Description                            |
| :---------- | :------- | :------- | :------------------------------------- |
| `gymId`     | `number` | Yes      | The ID of the gym location (e.g., `1`) |
| `trainerId` | `number` | Yes      | The ID of the trainer (e.g., `13`)     |

---

## Response Structure

**Status Code:** `200 OK`

### JSON Response Example

```json
[
  {
    "memberId": 101,
    "userId": 55,
    "trainerUserId": 12,
    "fullName": "John Doe",
    "email": "john.doe@example.com",
    "phoneNo": "1234567890",
    "membershipPlan": "Gold Plan",
    "monthsPaid": 3,
    "monthsFree": 1,
    "gymId": 1,
    "timing": "6:30 AM to 8:00 AM",
    "registrationFee": 50.0,
    "planPrice": 150.0,
    "discount": 10.0,
    "totalPaid": 190.0,
    "paymentMethod": "Credit Card",
    "startDate": "2024-01-15",
    "createdAt": "2024-01-15T10:00:00",
    "updatedAt": "2024-01-20T14:30:00",
    "message": "Member retrieved successfully",
    "address": "123 Fitness St",
    "gender": "Male",
    "dateOfBirth": "1990-05-20",
    "fitnessGoal": "Muscle Gain",
    "daysRemaining": 45
  },
  {
    "memberId": 102,
    "userId": 56,
    "trainerUserId": 12,
    "fullName": "Jane Smith",
    "email": "jane.smith@example.com",
    "phoneNo": "9876543210",
    "membershipPlan": "Silver Plan",
    "monthsPaid": 1,
    "monthsFree": 0,
    "gymId": 1,
    "timing": "5:00 PM to 6:30 PM",
    "registrationFee": 30.0,
    "planPrice": 100.0,
    "discount": 0.0,
    "totalPaid": 130.0,
    "paymentMethod": "Cash",
    "startDate": "2024-02-01",
    "createdAt": "2024-02-01T09:00:00",
    "updatedAt": "2024-02-01T09:00:00",
    "message": "Member retrieved successfully",
    "address": "456 Wellness Ave",
    "gender": "Female",
    "dateOfBirth": "1995-08-15",
    "fitnessGoal": "Weight Loss",
    "daysRemaining": 28
  }
]
```

## Key Fields for Frontend

- **`gymId`**: Must match the current gym context.
- **`trainerUserId`**: Important for Chat features (this is the `userId` of the trainer).
- **`userId`**: This is the `userId` of the member (used for unique identification in chat/auth).
- **`daysRemaining`**: Calculated field showing days left in membership.
- **`timing`**: Workout time slot string.

## Common Errors

| Status Code | Error Message         | Solution                                             |
| :---------- | :-------------------- | :--------------------------------------------------- |
| `401`       | Unauthorized          | Bearer token missing or invalid.                     |
| `403`       | Forbidden             | User does not have permission to view these members. |
| `500`       | Internal Server Error | Server-side issue, check logs.                       |

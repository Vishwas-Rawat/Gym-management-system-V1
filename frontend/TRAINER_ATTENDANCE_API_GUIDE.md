# Trainer Attendance API & Integration Guide

This guide provides the technical details for integrating attendance-related features into the Trainer Panel.

## 1. Authentication
All requests must include the Trainer's JWT in the `Authorization` header:
`Authorization: Bearer <TRAINER_JWT>`

---

## 2. Personal Attendance (Trainer's Own)
These endpoints are for the trainer to mark their own presence at the gym.

### Mark Today's Attendance
- **Endpoint**: `POST /attendance/mark` (Port 8085)
- **Description**: Toggles the trainer's attendance for the current date.
- **Response**:
  ```json
  {
    "id": 123,
    "marked": true,
    "status": "PRESENT",
    "message": "Attendance marked as Present"
  }
  ```

### Check Today's Status
- **Endpoint**: `GET /attendance/today` (Port 8085)
- **Response**: `true` | `false`

### Personal History
- **Endpoint**: `GET /attendance/history` (Port 8085)
- **Response**: Returns a 30-day list of attendance records for the trainer.
  ```json
  [
    { "date": "2024-03-22", "status": "PRESENT" },
    { "date": "2024-03-21", "status": "ABSENT" }
  ]
  ```

---

## 3. Trainer Dashboard Analytics
Use these endpoints to populate the Trainer Dashboard visualizations.
**Base URL**: `http://localhost:8085/trainer/dashboard`

### Dashboard Summary
- **Endpoint**: `GET /trainer/dashboard`
- **Field**: `membersPresentToday` (Long)
- **Description**: Returns the count of members assigned to this trainer who have marked attendance today.

### Member Consistency Stats
- **Endpoint**: `GET /trainer/dashboard/consistency?consistent=true`
- **Description**: Returns the top 5 most consistent members (based on attendance over the last 30 days).
- **Endpoint**: `GET /trainer/dashboard/consistency?consistent=false`
- **Description**: Returns the top 5 least consistent members (absent frequently).
- **Response Item**:
  ```json
  {
    "memberId": 10,
    "fullName": "John Doe",
    "attendancePercentage": 95.5,
    "daysPresent": 28
  }
  ```

---

## 4. Gym-Wide Member Roster
Trainers can view a full roster of members in their gym for a specific date.
**Base URL**: `http://localhost:8085/attendance`

### Get Gym Attendance
- **Endpoint**: `GET /attendance/admin/gym/{gymId}`
- **Query Params**:
  - `date`: `YYYY-MM-DD` (Optional, defaults to history view)
  - `sortBy`: `name` | `date`
  - `direction`: `asc` | `desc`
- **Description**: Returns a roster of all users in the gym with their attendance status (PRESENT/ABSENT) for the selected date.

---

## 5. Security & Ports
- **Base URL**: `http://localhost:8085` (Trainer Panel & Attendance Service)
- **Service**: Update the `attendanceApi` instance in `src/services/api.js` if it's pointing to a different port.

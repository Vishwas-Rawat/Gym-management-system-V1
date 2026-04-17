# Assign Workout Plan API

**Endpoint:** `POST /api/workout/assign`  
**Service:** `exercise-management`

## Description

Allows a Trainer to assign a structured workout plan to a member. The plan includes a custom name and a list of exercises with specific sets, reps, rest intervals, and scheduled days.

---

## Request Details

| Method | URL                   | Auth Role |
| :----- | :-------------------- | :-------- |
| `POST` | `/api/workout/assign` | `TRAINER` |

### Request Body (JSON)

| Field       | Type     | Required | Description                                             |
| :---------- | :------- | :------- | :------------------------------------------------------ |
| `userId`    | `number` | Yes      | The **userId** of the member receiving the plan.        |
| `planName`  | `string` | Yes      | Custom name for the plan (e.g., "Mass Gainer Phase 1"). |
| `exercises` | `array`  | Yes      | List of exercise objects (see below).                   |

#### Exercise Object (`exercises[]`)

| Field          | Type            | Required | Description                                           |
| :------------- | :-------------- | :------- | :---------------------------------------------------- |
| `exerciseName` | `string`        | Yes      | Must match valid `ExerciseName` enum (e.g., `SQUAT`). |
| `sets`         | `number`        | Yes      | Number of sets.                                       |
| `reps`         | `number`        | Yes      | Number of repetitions per set.                        |
| `restSeconds`  | `number`        | No       | Rest time between sets in seconds.                    |
| `notes`        | `string`        | No       | Special instructions (e.g., "Slow eccentric").        |
| `days`         | `array[string]` | Yes      | Workout days (e.g., `["MONDAY", "WEDNESDAY"]`).       |

---

### Request Example

```json
{
  "userId": 43,
  "planName": "Push Day Routine",
  "exercises": [
    {
      "exerciseName": "BENCH_PRESS",
      "sets": 4,
      "reps": 10,
      "restSeconds": 90,
      "notes": "Keep shoulders retracted",
      "days": ["MONDAY", "THURSDAY"]
    },
    {
      "exerciseName": "SHOULDER_PRESS",
      "sets": 3,
      "reps": 12,
      "restSeconds": 60,
      "notes": "No arching back",
      "days": ["MONDAY", "THURSDAY"]
    }
  ]
}
```

---

## Response Structure

**Status Code:** `200 OK`

### Response Example

```json
{
  "planId": 501,
  "planName": "Push Day Routine",
  "trainerName": "Trainer Mike",
  "memberName": "Dhoni",
  "createdAt": "2024-01-31T00:15:00",
  "exercises": [
    {
      "itemId": 1001,
      "exerciseName": "BENCH_PRESS",
      "sets": 4,
      "reps": 10,
      "restSeconds": 90
    }
  ]
}
```

## Implementation Notes For Frontend

1. **Dynamic IDs**: Use the `userId` from the URL or state (in your screenshot it's `memberId=438`).
2. **Enum Mapping**: Ensure the `exerciseName` matches the backend enum values.
3. **Multi-Select**: The `days` field is an array of uppercase day names (`MONDAY`, `TUESDAY`, etc.).

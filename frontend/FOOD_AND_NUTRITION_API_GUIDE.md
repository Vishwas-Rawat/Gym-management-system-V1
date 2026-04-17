# Comprehensive Food & Nutrition API Guide

This guide covers all endpoints related to the food database, nutrition planning, and dietary logging.

## 1. Food Database (Search & Add)
**Base URL**: `http://localhost:8085/api/food`

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/search?query=...` | Search for food items in the master database. | YES |
| `POST` | `/` | Add a new custom food item to the database. | YES (Member/Trainer) |

---

## 2. Diet Planning (Assigning Plans)
**Base URL**: `http://localhost:8085/api/diet`

| Method | Endpoint | Description | Role Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/assign` | Assign a new diet plan to a member. | `TRAINER` |
| `GET` | `/member/{memberId}/plan` | View a specific member's latest plan. | `TRAINER` |
| `GET` | `/my-plan` | View the logged-in member's own plan. | `MEMBER` |

---

## 3. Dietary Logging (Daily Intake)
**Base URL**: `http://localhost:8085/api/diet/log`

| Method | Endpoint | Description | Role Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/` | Log a list of foods eaten for a specific date/meal. | `MEMBER` |
| `GET` | `?date=YYYY-MM-DD` | Get the full dietary log and macro totals for a day. | `MEMBER` |
| `PUT` | `/{logId}` | Update an existing log entry (e.g., quantity). | `MEMBER` |
| `DELETE` | `/{logId}` | Remove a food entry from the log. | `MEMBER` |

---

## 4. Key Data Structures (DTOs)

### Food Item (Master Database)
```json
{
  "foodName": "Chicken Breast",
  "caloriesPer100g": 165,
  "proteinPer100g": 31,
  "carbsPer100g": 0,
  "fatPer100g": 3.6,
  "servingUnit": "GRAMS"
}
```

### Log Entry (Daily Intake)
```json
{
  "foodItemId": 1,
  "date": "2024-03-22",
  "mealName": "LUNCH",
  "quantity": 150.0
}
```

### Diet Plan Assignment
```json
{
  "memberId": 123,
  "planName": "Muscle Gain",
  "dietType": "NON_VEG",
  "strategy": "REPLACE",
  "meals": [
    {
      "mealName": "BREAKFAST",
      "days": ["MONDAY", "WEDNESDAY"],
      "foods": [{ "foodName": "Oats", "quantity": "50g" }],
      "protein": { "proteinName": "Whey", "proteinQuantity": "1 scoop" }
    }
  ]
}
```

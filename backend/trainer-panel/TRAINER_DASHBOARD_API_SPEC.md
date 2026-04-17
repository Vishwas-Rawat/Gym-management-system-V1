# Trainer Dashboard: Analytical Charts API Specification

This document details the new analytical endpoints available in the Trainer Panel backend for building dashboard visualizations.

## Base URL

`GET /trainer/dashboard/charts`

## Common DTOs

### SimpleChartData

Used for Pie, Donut, and Bar charts.

```json
{
  "label": "string",
  "value": "number"
}
```

### TimeChartData

Used for Line, Area, and Time-series charts.

```json
{
  "date": "YYYY-MM-DD",
  "value": "number"
}
```

---

## Endpoints

### 1. Attendance Trends

- **Endpoint**: `/attendance`
- **Params**: `days` (default 14)
- **Response**: `List<TimeChartData>`
- **Use Case**: Line chart showing daily attendance of assigned members.

### 2. Fitness Goals Distribution

- **Endpoint**: `/goals`
- **Response**: `List<SimpleChartData>`
- **Use Case**: Pie chart showing specializations (Weight Loss, Muscle Gain, etc.)

### 3. Request Workload

- **Endpoint**: `/workload`
- **Response**: `List<SimpleChartData>`
- **Use Case**: Stacked bar chart of Pending vs Completed Workout/Diet requests.

### 4. Enrollment Trend

- **Endpoint**: `/enrollment`
- **Params**: `days` (default 30)
- **Response**: `List<TimeChartData>`
- **Use Case**: Growth chart of new member joins.

### 5. Workout Volume Trends

- **Endpoint**: `/workout-volume`
- **Params**: `days` (default 30)
- **Response**: `List<TimeChartData>`
- **Use Case**: Area chart of total "Volume" (Weight x Reps x Sets) logged by members.

### 6. Muscle Focus Distribution

- **Endpoint**: `/muscle-focus`
- **Response**: `List<SimpleChartData>`
- **Use Case**: Radar or Bar chart showing top trained muscle groups.

### 7. Peak Attendance Hours

- **Endpoint**: `/peak-hours`
- **Response**: `List<SimpleChartData>`
- **Use Case**: Bar chart showing most active time slots.

### 8. Membership Expiry Warnings

- **Endpoint**: `/expiring`
- **Response**: `List<SimpleChartData>`
- **Use Case**: Retention forecast (Next 7 days, Next 30 days).

### 9. Churn Risk Alerts

- **Endpoint**: `/churn-risk`
- **Response**: `List<SimpleChartData>`
- **Use Case**: Critical alerts for inactive members.

### 10. Activity Heatmap

- **Endpoint**: `/activity-heatmap`
- **Params**: `days` (default 365)
- **Response**: `List<TimeChartData>`
- **Use Case**: Heatmap (GitHub style) of overall group activity.

---

## Authentication

All endpoints require a valid JWT with the `TRAINER` role. The trainer ID is automatically resolved from the token.

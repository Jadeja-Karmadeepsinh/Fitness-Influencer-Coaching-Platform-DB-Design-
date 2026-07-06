# Online Fitness Coaching Platform - Database Design

## Overview

This contains the **Entity Relationship (ER) Diagram** and database design for an online coaching platform.

The design supports:

- Client onboarding
- Trainer management
- Coaching plans
- Plan subscriptions
- Workout & diet plans
- Weekly progress tracking
- Check-ins
- Trainer feedback
- Consultation scheduling
- Live coaching sessions
- Payment management

---

# ER Diagram

![ER Diagram](DB_Diagram.png)

---

# Entities

## 1. Users

Represents every user of the application.

A user can be:

- Trainer
- Client
- Admin

### Responsibilities

- Authentication
- Profile information
- Role management

### Important Fields

| Field    | Description              |
| -------- | ------------------------ |
| id       | Primary Key              |
| username | User name                |
| email    | Login email              |
| password | Encrypted password       |
| role     | trainer / client / admin |

---

## 2. Plans

A trainer creates coaching programs.

Examples:

- Fat Loss Program
- Muscle Gain Program
- Home Workout Program

A plan is reusable.

Multiple clients can purchase the same plan.

### Important Fields

- trainer_id
- title
- description
- duration_weeks
- difficulty
- goal
- price

---

## 3. Subscriptions

Represents the purchase of a coaching plan.

This table acts as the bridge between:

Client ↔ Plan

A client may purchase:

- Beginner Plan
- Premium Plan
- Consultation Package

over different periods.

### Stores

- Purchase date
- Start date
- End date
- Subscription status

---

## 4. Consultations

Represents one-to-one consultation meetings between trainer and client.

Examples:

- Initial assessment
- Nutrition discussion
- Progress review

Stores

- meeting link
- agenda
- scheduled time
- consultation status

---

## 5. Sessions

Represents scheduled coaching sessions.

Unlike consultations, sessions may include:

- Weekly follow-up
- Live workout
- Video coaching
- Group coaching

Stores

- session type
- duration
- scheduled time
- trainer
- client

---

## 6. Workout Plans

Stores workout routines attached to a coaching plan.

Example

Fat Loss Plan

↓

Week 1 Workout

↓

Week 2 Workout

↓

Week 3 Workout

This separation allows workouts to evolve without modifying the coaching plan itself.

---

## 7. Diet Plans

Stores nutrition guidance for a coaching plan.

Examples

- Vegetarian Diet
- Keto Diet
- High Protein Diet

Each coaching plan can contain multiple diet plans.

---

## 8. Check-ins

Clients submit weekly progress reports.

Typical submission includes:

- Progress photo
- Notes
- Week number

This table stores **submission metadata only**.

---

## 9. Progress Logs

Stores measurable body metrics submitted during each check-in.

Examples

- Weight
- Body Fat
- Chest
- Waist
- Arms
- Thighs
- Sleep Hours
- Energy Level

Separating progress metrics from check-ins keeps the schema clean and extensible.

---

## 10. Trainer Notes

After reviewing a client's check-in, trainers provide feedback.

Examples

- Increase protein intake
- Improve squat form
- Reduce cardio frequency

Each note belongs to one specific check-in.

---

## 11. Payments

Stores all financial transactions.

Tracks

- Amount
- Payment status
- Payment method
- Transaction ID

Payments belong to subscriptions rather than plans, allowing renewals and multiple transactions.

---

# Relationships

---

## User → Plans

```
One Trainer
      │
      │ creates
      ▼
Many Plans
```

A trainer can create multiple coaching programs.

---

## User → Subscription

```
One Client
      │
      ▼
Many Subscriptions
```

A client may purchase multiple plans over time.

---

## Plan → Subscription

```
One Plan
      │
      ▼
Many Subscriptions
```

Many clients can purchase the same coaching program.

This creates a Many-to-Many relationship between Users and Plans which is resolved using the Subscription table.

---

## Subscription → Sessions

```
Subscription

│

├── Session

├── Session

└── Session
```

Each purchased coaching plan may contain several sessions.

---

## Subscription → Consultations

```
Subscription

│

├── Consultation

└── Consultation
```

Allows scheduling consultation meetings for a purchased plan.

---

## Subscription → Check-ins

```
Subscription

│

├── Week 1

├── Week 2

├── Week 3

└── Week 4
```

Clients submit weekly check-ins throughout the coaching period.

---

## Check-in → Progress Log

```
Check-in

↓

Body Measurements
```

Each check-in contains one progress record.

---

## Check-in → Trainer Notes

```
Client submits Check-in

↓

Trainer reviews

↓

Trainer writes Notes
```

Feedback belongs to a specific check-in.

---

## Plan → Workout Plans

```
Plan

│

├── Workout A

├── Workout B

└── Workout C
```

One coaching plan can include multiple workout routines.

---

## Plan → Diet Plans

```
Plan

│

├── Diet A

├── Diet B

└── Diet C
```

One coaching plan can include multiple diet plans.

---

## Subscription → Payments

```
Subscription

│

├── Initial Payment

├── Renewal

└── Refund
```

Payments are linked to subscriptions instead of plans.

---

# Cardinality Summary

| Relationship                 | Cardinality |
| ---------------------------- | ----------- |
| User → Plans                 | One to Many |
| User → Subscriptions         | One to Many |
| Plan → Subscriptions         | One to Many |
| Subscription → Sessions      | One to Many |
| Subscription → Consultations | One to Many |
| Subscription → Check-ins     | One to Many |
| Check-in → Progress Log      | One to One  |
| Check-in → Trainer Notes     | One to Many |
| Plan → Workout Plans         | One to Many |
| Plan → Diet Plans            | One to Many |
| Subscription → Payments      | One to Many |

---

## Diagram Source

The original Eraser source file is available here:

- `db_diagram.eraser`

---

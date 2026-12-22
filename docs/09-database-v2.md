# Database Design (V2)

**Date:** 2026-12-22

Version 2 stores Lenadi's data in a PostgreSQL database, accessed through Prisma. The database has three tables: users, subjects and tasks. Each user only sees their own subjects and tasks.

---

## Entity-Relationship Diagram

```mermaid
erDiagram
  USER ||--o{ SUBJECT : has
  USER ||--o{ TASK : owns
  SUBJECT ||--o{ TASK : has

  USER {
    int id PK
    string name
    string email UK
    string password "hash, never plain text"
    datetime createdAt
  }

  SUBJECT {
    int id PK
    string name "unique per user (BR02)"
    string color "purple, blue, green, coral, amber, teal, stone"
    int userId FK
    datetime createdAt
  }

  TASK {
    int id PK
    string title "unique per subject (BR19)"
    string description "optional"
    date dueDate "optional, no time"
    boolean completed "default false"
    int subjectId FK "deleted with its subject (BR18)"
    int userId FK
    datetime createdAt
  }
```

**Relationships (1:N):**

- One user has many subjects. Each subject belongs to one user.
- One user has many tasks. Each task belongs to one user.
- One subject has many tasks. Each task belongs to one subject.

Tasks also store `userId`, so the API can list a user's tasks directly, without going through their subjects.

---

## Tables

### users

| Field | Type | Rule |
|---|---|---|
| id | Int | Primary key, auto increment |
| name | String | Required |
| email | String | Required and unique |
| password | String | Required. Stores the bcrypt hash, never the plain password |
| createdAt | DateTime | Filled automatically |

### subjects

| Field | Type | Rule |
|---|---|---|
| id | Int | Primary key, auto increment |
| name | String | Required and cannot be empty (BR01). Unique per user, ignoring upper and lower case (BR02) |
| color | String | Required. One of: purple, blue, green, coral, amber, teal, stone |
| userId | Int | Required. Foreign key to users.id |
| createdAt | DateTime | Filled automatically |

### tasks

| Field | Type | Rule |
|---|---|---|
| id | Int | Primary key, auto increment |
| title | String | Required and cannot be empty. Unique within the same subject, ignoring upper and lower case (BR19) |
| description | String | Optional |
| dueDate | Date | Optional. Date only, with no time (for example, 2026-12-22) |
| completed | Boolean | Defaults to false |
| subjectId | Int | Required (BR05). Foreign key to subjects.id. Deleted together with its subject (BR18) |
| userId | Int | Required. Foreign key to users.id |
| createdAt | DateTime | Filled automatically |

---

## Where Each Rule Is Enforced

Some rules are guaranteed by the database itself. Others are checked by the API before saving, because the database cannot express them (an empty string is not null, and a unique constraint is case-sensitive).

| Rule | Enforced by | How |
|---|---|---|
| BR01 – Subject name cannot be empty | API | Validation returns 400 |
| BR02 – Two subjects cannot have the same name | API | Case-insensitive check for the same user, returns 409 |
| BR03, BR04, BR06, BR07, BR08 – Only existing items can be edited, deleted or completed | API | Returns 404 when the id does not exist for that user |
| BR05 – Every task must be associated with a subject | Database and API | `subjectId` is NOT NULL with a foreign key; the API returns 400 when it is missing |
| BR18 – Deleting a subject deletes its tasks | Database | `onDelete: Cascade` on `tasks.subjectId`; the front-end still shows the warning |
| BR19 – Two tasks in the same subject cannot have the same title | API | Case-insensitive check within the subject, returns 409 |
| Email is unique | Database and API | Unique constraint; the API returns 409 |
| Each user only sees their own data | API | Every query filters by `userId` |

---

## From LocalStorage (V1) to the Database (V2)

| V1 (LocalStorage) | V2 (Database) |
|---|---|
| `subject.id` created with `Date.now()` | `subjects.id`, auto increment |
| `subject.name`, `subject.color` | Same fields |
| `task.title`, `task.description`, `task.dueDate`, `task.completed`, `task.subjectId` | Same fields |
| No user | `userId` on subjects and tasks |
| No creation date | `createdAt` on every table |

The storage rules BR15 to BR17 describe Version 1. In Version 2, data lives in the database, is separated by user, and is available on any device.

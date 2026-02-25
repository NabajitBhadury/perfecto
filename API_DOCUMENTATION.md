# EduSphere — API Reference Documentation

> **Base URL:** `http://localhost:8080/api/v1`
> **Auth:** JWT Bearer Token — include `Authorization: Bearer <token>` on all protected routes.
> **Content-Type:** `application/json`

---

## Table of Contents

1. [Authentication](#1-authentication)
2. [Users](#2-users)
3. [Students](#3-students)
4. [Faculty](#4-faculty)
5. [Departments](#5-departments)
6. [Courses](#6-courses)
7. [Curriculum](#7-curriculum)
8. [Exams](#8-exams)
9. [Grades](#9-grades)
10. [Workload](#10-workload)
11. [Thesis](#11-thesis)
12. [Student Documents](#12-student-documents)
13. [Research Projects](#13-research-projects)
14. [Notifications](#14-notifications)
15. [Audit Logs](#15-audit-logs)
16. [Audits](#16-audits)
17. [Compliance Records](#17-compliance-records)
18. [Reports](#18-reports)
19. [Error Responses](#19-error-responses)
20. [Enum Reference](#20-enum-reference)

---

## 1. Authentication

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/auth/register` | Register a new user | ❌ |
| `POST` | `/auth/login` | Login and receive JWT | ❌ |
| `POST` | `/auth/logout` | Invalidate current JWT | ✅ |
| `POST` | `/auth/refresh` | Refresh access token | ✅ |
| `POST` | `/auth/change-password` | Change own password | ✅ |

### `POST /auth/register`
```json
// Request Body
{
  "name": "John Doe",
  "email": "john.doe@edusphere.com",
  "phone": "+911234567890",
  "password": "StrongP@ss123",
  "role": "STUDENT"         // Role enum: STUDENT | FACULTY | ADMINISTRATOR | DEPARTMENT_HEAD | COMPLIANCE_OFFICER | REGULATOR
}

// 201 Created
{
  "id": "uuid",
  "name": "John Doe",
  "email": "john.doe@edusphere.com",
  "role": "STUDENT",
  "status": "ACTIVE"
}
```

### `POST /auth/login`
```json
// Request Body
{
  "email": "john.doe@edusphere.com",
  "password": "StrongP@ss123"
}

// 200 OK
{
  "accessToken": "eyJ...",
  "refreshToken": "eyJ...",
  "expiresIn": 3600
}
```

### `POST /auth/change-password`
```json
// Request Body
{
  "currentPassword": "OldP@ss123",
  "newPassword": "NewP@ss456"
}
// 204 No Content
```

---

## 2. Users

> **Roles:** `ADMINISTRATOR`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/users` | List all users (paginated) |
| `GET` | `/users/{id}` | Get user by ID |
| `PATCH` | `/users/{id}/status` | Activate / deactivate a user |
| `DELETE` | `/users/{id}` | Soft-delete a user |

### `GET /users`
```
Query Params:
  page   int     default: 0
  size   int     default: 20
  role   string  filter by Role enum
  status string  filter by Status enum
```
```json
// 200 OK
{
  "content": [
    {
      "id": "uuid",
      "name": "string",
      "email": "string",
      "phone": "string",
      "role": "STUDENT",
      "status": "ACTIVE",
      "createdAt": "2025-01-01T00:00:00Z"
    }
  ],
  "totalElements": 150,
  "totalPages": 8,
  "page": 0,
  "size": 20
}
```

### `PATCH /users/{id}/status`
```json
// Request Body
{ "status": "INACTIVE" }
// 200 OK — returns updated User
```

---

## 3. Students

> **Roles:** `STUDENT` (own data), `ADMINISTRATOR`, `DEPARTMENT_HEAD`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/students` | Register a new student |
| `GET` | `/students` | List all students (paginated) |
| `GET` | `/students/{id}` | Get student by ID |
| `PUT` | `/students/{id}` | Update student profile |
| `DELETE` | `/students/{id}` | Remove student |
| `GET` | `/students/{id}/grades` | Get all grades for student |
| `GET` | `/students/{id}/documents` | Get all documents for student |
| `GET` | `/students/{id}/thesis` | Get thesis for student |

### `POST /students`
```json
// Request Body
{
  "name": "Jane Smith",
  "email": "jane.smith@edusphere.com",
  "phone": "+919876543210",
  "password": "SecureP@ss1",
  "dob": "2002-05-15",
  "gender": "FEMALE",
  "address": "123 Main St, City"
  // enrollmentDate is auto-set by @PrePersist
}

// 201 Created
{
  "id": "uuid",
  "name": "Jane Smith",
  "email": "jane.smith@edusphere.com",
  "role": "STUDENT",
  "dob": "2002-05-15",
  "gender": "FEMALE",
  "address": "123 Main St, City",
  "enrollmentDate": "2025-02-26T00:00:00Z",
  "status": "ACTIVE"
}
```

---

## 4. Faculty

> **Roles:** `FACULTY` (own data), `ADMINISTRATOR`, `DEPARTMENT_HEAD`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/faculty` | Register a new faculty member |
| `GET` | `/faculty` | List all faculty (paginated) |
| `GET` | `/faculty/{id}` | Get faculty by ID |
| `PUT` | `/faculty/{id}` | Update faculty profile |
| `DELETE` | `/faculty/{id}` | Remove faculty |
| `GET` | `/faculty/{id}/workload` | Get workload entries for faculty |
| `GET` | `/faculty/{id}/research-projects` | Get research projects led by faculty |

### `POST /faculty`
```json
// Request Body
{
  "name": "Dr. Alan Turing",
  "email": "alan.turing@edusphere.com",
  "phone": "+441234567890",
  "password": "Fa9ulty@Pass",
  "departmentId": "uuid",
  "position": "Associate Professor"
  // joinDate auto-set by @PrePersist
}
// 201 Created — returns Faculty object
```

---

## 5. Departments

> **Roles:** `ADMINISTRATOR`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/departments` | Create a department |
| `GET` | `/departments` | List all departments |
| `GET` | `/departments/{id}` | Get department by ID |
| `PUT` | `/departments/{id}` | Update department details |
| `PATCH` | `/departments/{id}/head` | Assign / change department head |
| `DELETE` | `/departments/{id}` | Remove department |
| `GET` | `/departments/{id}/faculty` | List faculty in department |
| `GET` | `/departments/{id}/courses` | List courses in department |

### `POST /departments`
```json
// Request Body
{
  "departmentName": "Computer Science",
  "departmentCode": "CS101",
  "contactInfo": "cs@edusphere.com",
  "status": "ACTIVE",
  "headId": "uuid"   // optional — can be assigned later via PATCH /head
}
// 201 Created
```

### `PATCH /departments/{id}/head`
```json
// Request Body
{ "headId": "uuid" }
// 200 OK — returns updated Department
```

---

## 6. Courses

> **Roles:** `ADMINISTRATOR`, `DEPARTMENT_HEAD`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/courses` | Create a new course |
| `GET` | `/courses` | List all courses (paginated) |
| `GET` | `/courses/{id}` | Get course by ID |
| `PUT` | `/courses/{id}` | Update course details |
| `PATCH` | `/courses/{id}/status` | Activate / deactivate course |
| `DELETE` | `/courses/{id}` | Remove course |

### `POST /courses`
```json
// Request Body
{
  "title": "Data Structures & Algorithms",
  "departmentId": "uuid",
  "credits": 4,
  "duration": 16,     // weeks
  "status": "ACTIVE"
}
// 201 Created
```

---

## 7. Curriculum

> **Roles:** `ADMINISTRATOR`, `DEPARTMENT_HEAD`, `FACULTY`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/curriculum` | Create curriculum for a course |
| `GET` | `/curriculum/{id}` | Get curriculum by ID |
| `GET` | `/curriculum/course/{courseId}` | Get curriculum for a course |
| `PUT` | `/curriculum/{id}` | Update curriculum |
| `DELETE` | `/curriculum/{id}` | Remove curriculum |

### `POST /curriculum`
```json
// Request Body
{
  "courseId": "uuid",
  "description": "Core CS fundamentals curriculum",
  "modulesJSON": "{\"weeks\":[{\"week\":1,\"topic\":\"Arrays\"}]}",
  "status": "ACTIVE"
}
// 201 Created
```

---

## 8. Exams

> **Roles:** `ADMINISTRATOR`, `FACULTY`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/exams` | Schedule a new exam |
| `GET` | `/exams` | List all exams (paginated) |
| `GET` | `/exams/{id}` | Get exam by ID |
| `GET` | `/exams/course/{courseId}` | Get exams for a course |
| `PUT` | `/exams/{id}` | Update exam |
| `PATCH` | `/exams/{id}/status` | Change exam status |
| `DELETE` | `/exams/{id}` | Cancel/remove exam |

### `POST /exams`
```json
// Request Body
{
  "courseId": "uuid",
  "type": "MIDTERM",      // ExamType: MIDTERM | FINAL | QUIZ | ASSIGNMENT | PRACTICAL
  "date": "2025-06-15",
  "status": "SCHEDULED"
}
// 201 Created
```

---

## 9. Grades

> **Roles:** `FACULTY` (create/update), `STUDENT` (own), `ADMINISTRATOR`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/grades` | Submit a grade |
| `GET` | `/grades/{id}` | Get grade by ID |
| `GET` | `/grades/exam/{examId}` | Get all grades for an exam |
| `GET` | `/grades/student/{studentId}` | Get all grades for a student |
| `PUT` | `/grades/{id}` | Update a grade |
| `DELETE` | `/grades/{id}` | Remove a grade |

### `POST /grades`
```json
// Request Body
{
  "examId": "uuid",
  "studentId": "uuid",
  "score": 87.5,      // 0.0 – 100.0 (validated)
  "grade": "A",
  "status": "PUBLISHED"   // GradeStatus: DRAFT | PUBLISHED | DISPUTED | FINALIZED
}
// 201 Created
```

---

## 10. Workload

> **Roles:** `ADMINISTRATOR`, `DEPARTMENT_HEAD`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/workload` | Assign workload to faculty |
| `GET` | `/workload/{id}` | Get workload entry by ID |
| `GET` | `/workload/faculty/{facultyId}` | Get all workload for a faculty |
| `PUT` | `/workload/{id}` | Update workload entry |
| `DELETE` | `/workload/{id}` | Remove workload entry |

### `POST /workload`
```json
// Request Body
{
  "facultyId": "uuid",
  "courseId": "uuid",
  "hours": 40,
  "semester": "SPRING 2025",
  "status": "ACTIVE"
}
// 201 Created
```

---

## 11. Thesis

> **Roles:** `STUDENT` (own), `FACULTY` (supervisor), `ADMINISTRATOR`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/thesis` | Submit a thesis |
| `GET` | `/thesis/{id}` | Get thesis by ID |
| `GET` | `/thesis/student/{studentId}` | Get thesis for a student |
| `GET` | `/thesis/supervisor/{facultyId}` | Get all thesis supervised by faculty |
| `PUT` | `/thesis/{id}` | Update thesis |
| `PATCH` | `/thesis/{id}/status` | Update thesis status |

### `POST /thesis`
```json
// Request Body
{
  "studentId": "uuid",
  "title": "AI in Healthcare — A Study",
  "supervisorId": "uuid",
  "submissionDate": "2025-09-30",
  "status": "SUBMITTED"    // ThesisStatus: DRAFT | SUBMITTED | UNDER_REVIEW | APPROVED | REJECTED
}
// 201 Created
```

---

## 12. Student Documents

> **Roles:** `STUDENT` (own), `ADMINISTRATOR`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/student-documents` | Upload a document |
| `GET` | `/student-documents/{id}` | Get document by ID |
| `GET` | `/student-documents/student/{studentId}` | Get all documents for student |
| `PATCH` | `/student-documents/{id}/verify` | Mark document verified |
| `DELETE` | `/student-documents/{id}` | Remove document |

### `POST /student-documents`
```json
// Request Body (multipart/form-data or JSON with URI)
{
  "studentId": "uuid",
  "docType": "TRANSCRIPT",    // DocType enum
  "fileUri": "https://storage.edusphere.com/docs/uuid.pdf",
  "verificationStatus": false
  // uploadDate auto-set via BaseEntity.createdAt
}
// 201 Created
```

### `PATCH /student-documents/{id}/verify`
```json
// Request Body
{ "verificationStatus": true }
// 200 OK
```

---

## 13. Research Projects

> **Roles:** `FACULTY`, `ADMINISTRATOR`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/research-projects` | Create a research project |
| `GET` | `/research-projects` | List all projects (paginated) |
| `GET` | `/research-projects/{id}` | Get project by ID |
| `PUT` | `/research-projects/{id}` | Update project |
| `PATCH` | `/research-projects/{id}/status` | Update project status |
| `POST` | `/research-projects/{id}/faculty` | Add co-investigator faculty |
| `DELETE` | `/research-projects/{id}/faculty/{facultyId}` | Remove co-investigator |
| `POST` | `/research-projects/{id}/students` | Add student to project |
| `DELETE` | `/research-projects/{id}/students/{studentId}` | Remove student from project |

### `POST /research-projects`
```json
// Request Body
{
  "title": "Quantum Computing Applications",
  "facultyId": "uuid",         // Principal Investigator
  "startDate": "2025-03-01",
  "endDate": "2026-03-01",
  "status": "ONGOING",         // ProjectStatus enum
  "facultyMemberIds": ["uuid", "uuid"],   // co-investigators (optional)
  "studentIds": ["uuid"]                  // optional
}
// 201 Created
```

---

## 14. Notifications

> **Roles:** `ADMINISTRATOR` (create), any authenticated user (own)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/notifications` | Send a notification |
| `GET` | `/notifications/me` | Get all notifications for current user |
| `PATCH` | `/notifications/{id}/read` | Mark notification as read |
| `DELETE` | `/notifications/{id}` | Delete a notification |
| `PATCH` | `/notifications/me/read-all` | Mark all as read |

### `POST /notifications`
```json
// Request Body
{
  "userId": "uuid",
  "message": "Your thesis has been approved.",
  "category": "ACADEMIC",     // NotificationType enum
  "entityId": "uuid"          // optional — related record ID
}
// 201 Created
```

### `GET /notifications/me`
```
Query Params:
  read    boolean  filter by read status
  page    int
  size    int
```

---

## 15. Audit Logs

> **Roles:** `ADMINISTRATOR`, `COMPLIANCE_OFFICER`
> Audit logs are **system-generated** (on every create/update/delete). Only GET endpoints are exposed.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/audit-logs` | List all audit log entries (paginated) |
| `GET` | `/audit-logs/{id}` | Get audit log entry by ID |
| `GET` | `/audit-logs/user/{userId}` | Get all logs for a specific user |
| `GET` | `/audit-logs/resource/{resource}` | Get all logs for a resource type |

### `GET /audit-logs`
```
Query Params:
  userId    uuid    filter by user
  action    string  filter by action (CREATE, UPDATE, DELETE)
  resource  string  filter by resource
  from      date    ISO date
  to        date    ISO date
  page      int
  size      int
```
```json
// 200 OK
{
  "content": [
    {
      "id": "uuid",
      "userId": "uuid",
      "action": "UPDATE",
      "resource": "STUDENT",
      "createdAt": "2025-02-26T01:00:00Z"
    }
  ]
}
```

---

## 16. Audits

> **Roles:** `COMPLIANCE_OFFICER`, `ADMINISTRATOR`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/audits` | Create an audit |
| `GET` | `/audits` | List all audits (paginated) |
| `GET` | `/audits/{id}` | Get audit by ID |
| `PUT` | `/audits/{id}` | Update audit details |
| `PATCH` | `/audits/{id}/status` | Update audit status |
| `DELETE` | `/audits/{id}` | Remove audit |

### `POST /audits`
```json
// Request Body
{
  "officerId": "uuid",
  "scope": "Finance Department Q1 2025",
  "findings": "No critical violations found.",
  "auditDate": "2025-03-15",
  "status": "OPEN"    // AuditStatus enum: OPEN | IN_PROGRESS | COMPLETED | CLOSED
}
// 201 Created
```

---

## 17. Compliance Records

> **Roles:** `COMPLIANCE_OFFICER`, `ADMINISTRATOR`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/compliance-records` | Create a compliance record |
| `GET` | `/compliance-records` | List all records (paginated) |
| `GET` | `/compliance-records/{id}` | Get record by ID |
| `GET` | `/compliance-records/entity/{entityId}` | Get all records for an entity |
| `PUT` | `/compliance-records/{id}` | Update record |
| `DELETE` | `/compliance-records/{id}` | Remove record |

### `POST /compliance-records`
```json
// Request Body
{
  "recordedById": "uuid",          // ComplianceOfficer user ID
  "entityId": "uuid",              // ID of the entity being checked
  "entityType": "DEPARTMENT",      // e.g. DEPARTMENT | FACULTY | STUDENT | COURSE
  "complianceType": "ACADEMIC",    // ComplianceType enum
  "result": "PASS",                // ComplianceResult enum: PASS | FAIL | PENDING | DEFERRED | NOT_APPLICABLE
  "complianceDate": "2025-03-10",
  "notes": "All documentation in order."
}
// 201 Created
```

---

## 18. Reports

> **Roles:** `ADMINISTRATOR`, `COMPLIANCE_OFFICER`, `REGULATOR`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/reports` | Generate a report |
| `GET` | `/reports` | List all reports (paginated) |
| `GET` | `/reports/{id}` | Get report by ID |
| `GET` | `/reports/department/{departmentId}` | Get reports for a department |
| `PATCH` | `/reports/{id}/status` | Publish / archive a report |
| `DELETE` | `/reports/{id}` | Remove report |

### `POST /reports`
```json
// Request Body
{
  "generatedById": "uuid",        // User who is generating the report
  "departmentId": "uuid",         // optional — null for institution-wide reports
  "scope": "ACADEMIC",            // ReportScope enum: DEPARTMENT | INSTITUTION | FINANCIAL | COMPLIANCE | ACADEMIC | RESEARCH
  "metrics": "{\"passRate\":92.5,\"totalStudents\":340}",  // JSON string
  "status": "DRAFT"               // Status enum: ACTIVE (Published) | INACTIVE (Draft/Archived)
  // generatedDate auto-set via BaseEntity.createdAt
}
// 201 Created
```

### `GET /reports`
```
Query Params:
  scope         string  filter by ReportScope
  departmentId  uuid    filter by department
  generatedById uuid    filter by author
  status        string  filter by Status
  from          date    filter by date range
  to            date    filter by date range
  page          int
  size          int
```

---

## 19. Error Responses

All endpoints return a unified error envelope on failure:

```json
{
  "timeStamp": "2025-02-26T01:00:00Z",
  "status": 404,
  "error": "Not Found",
  "message": "Resource not found",
  "path": "/api/v1/students/uuid",
  "validationError": null
}
```

| HTTP Status | Trigger |
|---|---|
| `400 Bad Request` | Validation failure (`@Valid`) — `validationError` map is populated |
| `401 Unauthorized` | Missing or invalid JWT (`InvalidCredentialsException`) |
| `403 Forbidden` | Insufficient role/permission (`UnauthorizedAccessException`, `InsufficientPermissionException`) |
| `404 Not Found` | Entity not found (`ResourceNotFoundException`) |
| `409 Conflict` | Duplicate record / DB constraint violation (`ResourceAlreadyExistsException`, `DataIntegrityViolationException`) |
| `502 Bad Gateway` | External service failure (`ExternalServiceException`) |
| `500 Internal Server Error` | Unhandled exception |

### Validation Error Response Example
```json
{
  "timeStamp": "2025-02-26T01:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/v1/grades",
  "validationError": {
    "score": "Score cannot be greater than 100",
    "studentId": "must not be null"
  }
}
```

---

## 20. Enum Reference

### `Role`
| Value | Description |
|---|---|
| `STUDENT` | Enrolled student |
| `FACULTY` | Teaching/research faculty member |
| `ADMINISTRATOR` | System administrator |
| `DEPARTMENT_HEAD` | Head of a department |
| `COMPLIANCE_OFFICER` | Handles audits and compliance |
| `REGULATOR` | External regulator with read access |

### `Status`
| Value | Description |
|---|---|
| `ACTIVE` | Record is active / enabled |
| `INACTIVE` | Record is disabled / archived |

### `Gender`
`MALE` · `FEMALE` · `OTHER`

### `ExamType`
`MIDTERM` · `FINAL` · `QUIZ` · `ASSIGNMENT` · `PRACTICAL`

### `GradeStatus`
`DRAFT` · `PUBLISHED` · `DISPUTED` · `FINALIZED`

### `AuditStatus`
`OPEN` · `IN_PROGRESS` · `COMPLETED` · `CLOSED`

### `ThesisStatus`
`DRAFT` · `SUBMITTED` · `UNDER_REVIEW` · `APPROVED` · `REJECTED`

### `ProjectStatus`
`PROPOSED` · `ONGOING` · `COMPLETED` · `CANCELLED`

### `ComplianceType`
_(defined in your enum)_ — types of compliance checks (e.g. `ACADEMIC`, `FINANCIAL`, `OPERATIONAL`)

### `ComplianceResult`
`PASS` · `FAIL` · `PENDING` · `DEFERRED` · `NOT_APPLICABLE`

### `ReportScope`
`DEPARTMENT` · `INSTITUTION` · `FINANCIAL` · `COMPLIANCE` · `ACADEMIC` · `RESEARCH`

### `NotificationType`
_(defined in your enum)_ — types of system notifications

### `DocType`
_(defined in your enum)_ — student document types (e.g. `TRANSCRIPT`, `ID_PROOF`, `CERTIFICATE`)

---

*Generated for EduSphere v1 · Last updated: 2026-02-26*

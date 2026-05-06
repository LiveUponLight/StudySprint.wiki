# StudySprint Developer Documentation

Welcome to the StudySprint developer wiki. This page serves as the central hub for all technical documentation related to the StudySprint application.

---

## Table of Contents

- [A. Overview](#a-overview)
- [B. Architecture](#b-architecture)
- [C. UX Flow](#c-ux-flow)
- [D. Database Schema](#d-database-schema)
- [E. Metrics](#e-metrics)
- [F. API Documentation](#f-api-documentation)
- [G. Backend Services](#g-backend-services)

---

## A. Overview

**Project Name:** StudySprint

**Purpose:** StudySprint is a mobile study planning application that helps students organize their coursework into structured weekly study schedules. The app leverages AI to generate personalized study plans from a pasted course syllabus, tracks daily task completion, and motivates users through a streak system.

**Brief Description:** Students paste their course syllabus into the app, which sends it to an AI-powered cloud function that generates a structured weekly study plan. Users can review and confirm (or regenerate) the plan before it is saved. Once confirmed, they navigate their tasks day-by-day and week-by-week, checking off study tasks and building a streak.

**Main Features:**
- AI-generated study plan creation from a pasted course syllabus
- Week-by-week and day-by-day task navigation
- Task completion tracking with checkboxes
- Streak system to encourage daily study habits
- NPS (Net Promoter Score) feedback collection
- Email/Password and Google sign-in

**Technologies Used:**
- **Frontend:** Dart / Flutter via FlutterFlow (low-code platform)
- **Backend:** Firebase (Firestore, Authentication, Cloud Functions, Remote Config, Analytics)
- **AI / External API:** Google Cloud Functions (project: api-host-5fd93) hosting the generateStudyPlan endpoint

---

## B. Architecture

**Purpose:** Detail the structure and components of the app, both frontend and backend.

### Architecture Diagram

```

Flutter Mobile App (FlutterFlow / Dart)
    |
    ├── UI Pages & Components
    └── App State (local persisted state)
         |
         ▼
Firebase Services (project: study-sprint-4ld9hz)
    ├── Authentication (Email/Password, Google)
    ├── Cloud Firestore (user, studyPlan, nps_responses)
    ├── Cloud Functions (onUserDeleted)
    ├── Remote Config (show_streak_feature)
    └── Firebase Analytics
         |
         ▼
External Cloud Function API (api-host-5fd93)
    └── POST /generateStudyPlan (AI study plan generation)

```

### Frontend Architecture

The frontend is built with **FlutterFlow**, a low-code Flutter development platform. It compiles to native **Dart/Flutter** mobile apps targeting **Android** and **iOS** (5 app variants in Firebase).

**Pages:**
- **Login** – Authentication page with Sign-up and Login tabs. Supports email/password and Google sign-in. Route: `/login`
- **Upload_Schedule** – Syllabus input page. Users paste course syllabus text and tap Confirm. Route: `/taskView`
- **Task_View** – "Review AI Schedule" page. Displays the AI-generated schedule stored in TempWeeks app state for review. Users can Confirm Plan or Regenerate. Route: `/tasks`
- **Tasks** – Main task management dashboard. Shows tasks for the selected Week and Day with navigation arrows. Displays the user's current streak. Has a hamburger drawer for navigation.
- **studyPreview2** – Study plan preview page showing the confirmed plan in an expandable week-by-week list. Route: `/studyPreview2`

**Components (Reusable):**
- **Task** – A single task item with a checkbox and task label.
- **Schedule_Component** – Renders a schedule card entry.
- **studyPreview** – Preview card component displaying a weekly study plan summary.
- **NPSPopup** – Modal popup for collecting Net Promoter Score feedback.
- **deletePopup** – Confirmation modal for delete actions.

**App State Variables (persisted to local device):**

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| DayOfWeek | String | monday | Currently selected day |
| WhichWeek | Integer | 0 | Currently selected week index |
| TempWeeks | String | — | Temporarily holds AI-generated schedule JSON before confirmation |
| Prompt | String | — | Holds the user's pasted syllabus text |
| PreviewExpanded | Boolean | false | Expansion state of the study plan preview |

### Backend Architecture

The backend is powered by **Firebase** (project ID: `study-sprint-4ld9hz`, Blaze plan). It uses Firestore for data persistence, Firebase Authentication for user identity, Cloud Functions for event-driven logic, Remote Config for feature flags, and Firebase Analytics for metrics.

An external **Cloud Functions** project (`api-host-5fd93`) hosts the AI-powered `generateStudyPlan` HTTP endpoint, which processes the syllabus and returns a structured study plan. This is a separate Firebase project from the main app backend.

---

## C. UX Flow

**Purpose:** Describe the user experience flow, including navigation and interaction within the app.

### App Screen Flow

```
[App Launch]
     |
     ▼
[Login Page]
  ├── New User: Sign-up tab → email + password → [Upload_Schedule]
  └── Returning User: Login tab → email + password → [Tasks]

[Upload_Schedule]
  |  User pastes syllabus → taps Confirm
  |  → API call: POST /generateStudyPlan (with syllabus body)
  |  → Response stored in TempWeeks app state
  ▼
[Task_View] Review AI Schedule
  ├── Confirm Plan! → Saves studyPlan to Firestore → [Tasks]
  └── Regenerate → Re-calls API → stays on Task_View

[Tasks] Main Dashboard
  |  Displays task list for selected Week + Day
  |  User checks off tasks (marks completed)
  |  Streak counter displayed (if show_streak_feature = true)
  |  Navigation: < Week > and < Day >
  └── Drawer navigation available

[studyPreview2]
  |  Expandable list showing all weeks of the study plan

[NPSPopup] (shown conditionally based on engagement threshold)
  |  Collects score (0-10) + optional comment
  └── Submits to nps_responses Firestore collection
```

### Wireframes

*Wireframes and screen designs are maintained in the project design files. Key screens: Login/Sign-up, Upload Schedule, Task View (AI Review), Tasks (Main Dashboard), and Study Plan Preview.*

---

## D. Database Schema

**Purpose:** Detail the structure of the Cloud Firestore database.

**Firebase Project ID:** `study-sprint-4ld9hz`  
**Database:** Cloud Firestore (default)

### Collections and Documents

#### Collection: `user`

Stores one document per registered user. Document ID = Firebase Auth UID.

| Field | Data Type | Description |
|-------|-----------|-------------|
| `uid` | String | Firebase Authentication UID |
| `email` | String | User's email address |
| `display_name` | String | User's display name |
| `user_name` | String | Username |
| `photo_url` | String (Image Path) | URL to user's profile photo |
| `phone_number` | String | User's phone number (optional) |
| `created_time` | DateTime | Timestamp when the account was created |
| `streak` | Integer | Current study streak count (days) |
| `streakEligible` | Boolean | Whether the user is eligible to increment their streak today |
| `lastVisit` | DateTime | Timestamp of the user's most recent app visit |
| `daysSinceLastVisit` | Integer | Number of days elapsed since last visit |
| `lastStudy` | DateTime | Timestamp of the user's most recent completed study task |
| `hasCompletedNPS` | Boolean | Whether the user has submitted an NPS response |
| `scheduleUser` | List (Image Path) | List of schedule image references |

**Subcollection: `user/{userId}/events`**

Tracks individual study task events for each user.

| Field | Data Type | Description |
|-------|-----------|-------------|
| `title` | String | Title of the study task (e.g., "Study Calculus") |
| `course` | String | Course name (e.g., "MTH 142") |
| `date` | DateTime | Scheduled date/time for the event |
| `type` | String | Event type (e.g., "task") |
| `completed` | Boolean | Whether the task has been completed |

---

#### Collection: `studyPlan`

Stores one document per generated study plan. A user may have multiple plans.

| Field | Data Type | Description |
|-------|-----------|-------------|
| `title` | String | Study plan title (e.g., "Calculus Study Plan") |
| `totalWeeks` | Integer | Total number of weeks in the plan |
| `timeCreated` | DateTime | Timestamp when the plan was created |
| `userId` | String | Firebase Auth UID of the plan owner |
| `user` | Doc Reference (user) | Reference to the corresponding user document |
| `weeks` | String (JSON) | JSON-encoded array of weekly plan objects (see JSON Schema below) |
| `numOfStudyPlan` | Integer | Plan index number for this user |
| `isDeleted` | Boolean | Soft-delete flag |

---

#### Collection: `nps_responses`

Stores one document per NPS survey submission.

| Field | Data Type | Description |
|-------|-----------|-------------|
| `user_id` | String | Firebase Auth UID of the respondent |
| `user_type` | String | Type of user (e.g., "free", "premium") |
| `score` | Integer | NPS score from 0 to 10 |
| `comment` | String | Optional open-ended feedback |
| `submitted_at` | DateTime | Timestamp of submission |

---

### JSON Schema

#### `weeks` field in `studyPlan`

The `weeks` field is a JSON-serialized string representing an array of week objects. Each week contains a number, theme, and a `days` object mapping day names to arrays of task strings.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "array",
  "items": {
    "type": "object",
    "required": ["week", "theme", "days"],
    "properties": {
      "week": {
        "type": "integer",
        "description": "Week number (1-indexed)"
      },
      "theme": {
        "type": "string",
        "description": "Topic or theme for the week"
      },
      "days": {
        "type": "object",
        "description": "Map of day name to array of task strings",
        "properties": {
          "monday":    { "type": "array", "items": { "type": "string" } },
          "tuesday":   { "type": "array", "items": { "type": "string" } },
          "wednesday": { "type": "array", "items": { "type": "string" } },
          "thursday":  { "type": "array", "items": { "type": "string" } },
          "friday":    { "type": "array", "items": { "type": "string" } },
          "saturday":  { "type": "array", "items": { "type": "string" } },
          "sunday":    { "type": "array", "items": { "type": "string" } }
        }
      }
    }
  }
}
```

---

## E. Metrics

**Metrics Description – HEART Framework**

StudySprint measures user success using the HEART framework:

| Dimension | Description |
|-----------|-------------|
| **Happiness** | Net Promoter Score (NPS) collected via the NPSPopup component. Scores 0–10 with an optional comment. |
| **Engagement** | Daily task completions, streak count, and lastVisit / daysSinceLastVisit in the user collection. |
| **Adoption** | Number of study plans created (numOfStudyPlan), new user sign-ups (Firebase Auth created_time). |
| **Retention** | 2–3 day retention tracked via Firebase Analytics and Remote Config A/B Tests. lastVisit and daysSinceLastVisit support retention calculations. |
| **Task Success** | Task completion rate tracked via the `completed` field in user/{userId}/events documents. |

**Metrics Collection**

- **NPS responses** are stored in the Firestore `nps_responses` collection and submitted via the in-app NPSPopup component.
- **Firebase Analytics** is enabled and collects standard app events (session start, first open, etc.) automatically via FlutterFlow's Firebase integration.
- **Streak and visit data** are stored on the `user` Firestore document (`streak`, `lastVisit`, `daysSinceLastVisit`, `streakEligible`).
- **Task completion events** are stored as documents in the `user/{userId}/events` subcollection.

---

## F. API Documentation

**Purpose:** Document the Web APIs and cloud functions used by the app.

### API Endpoints

#### `generateStudyPlan`

| Property | Value |
|----------|-------|
| **URL** | `https://us-central1-api-host-5fd93.cloudfunctions.net/generateStudyPlan` |
| **Method** | `POST` |
| **Host Project** | `api-host-5fd93` (separate Firebase project) |
| **Region** | `us-central1` |

**Purpose:** Accepts a raw course syllabus string and uses AI to generate a structured multi-week study plan. Called from the Upload_Schedule page after the user pastes their syllabus and taps Confirm.

**Request Headers:**

```
Content-Type: application/json
```

**Request Body (JSON):**

```json
{
  "syllabus": "<full course syllabus text>"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `syllabus` | String | Yes | Raw text of the course syllabus pasted by the user |

**Response Body (JSON):**

| JSON Path | Field | Type | Description |
|-----------|-------|------|-------------|
| `$.title` | title | String | Generated study plan title (e.g., "Calculus Study Plan") |
| `$.weeks` | weeks | Array | Array of week objects following the weeks JSON schema (see Section D) |

**Authentication:** No authentication header is required. The endpoint is hosted on a separate Firebase project and is publicly callable via HTTP.

---

## G. Backend Services

**Purpose:** Detail the configuration and usage of Firebase services integrated into the app.

### Authentication

Firebase Authentication is used to manage user identity. Two sign-in providers are **enabled**:

- **Email/Password** – Users can register and log in with an email address and password. New accounts are created via the Sign-up tab on the Login page.
- **Google Sign-In** – Users can authenticate using their Google account via OAuth.

Upon successful sign-in or sign-up, a corresponding document is created (or updated) in the Firestore `user` collection using the Firebase Auth UID as the document ID.

### Cloud Functions

**Function: `onUserDeleted`**

| Property | Value |
|----------|-------|
| **Trigger** | Firebase Authentication `user.delete` event |
| **Runtime** | Node.js v1 |
| **Region** | `us-central1` |
| **Timeout** | 1 minute |
| **Max Instances** | 3000 |

**Purpose:** This function is triggered automatically whenever a Firebase Authentication user account is deleted. It handles cleanup tasks such as deleting the associated Firestore `user` document and related subcollection data (`events`) to prevent orphaned records in the database.

### Database Security

Firestore Security Rules are managed via the Firebase Console (Cloud Firestore → Rules tab). The current ruleset (published Mar 30, 2026) is:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /nps_responses/{document} {
      allow create: if true;
      allow read:   if true;
      allow write:  if false;
      allow delete: if false;
    }

    match /studyPlan/{document} {
      allow create: if true;
      allow read:   if true;
      allow write:  if false;
      allow delete: if false;
    }

    match /user/{document} {
      allow create: if true;
      allow read:   if true;
      allow write:  if request.auth != null;
      allow delete: if false;
    }

    match /tasks/{document} {
      allow create: if true;
      allow read:   if true;
      allow write:  if false;
      allow delete: if false;
    }

    match /users/{document} {
      allow create: if request.auth.uid == document;
      allow read:   if request.auth.uid == document;
      allow write:  if request.auth.uid == document;
      allow delete: if request.auth.uid == document;
    }

    match /studyplans/{document} {
      allow create: if request.auth != null;
      allow read:   if request.auth != null;
      allow write:  if request.auth != null;
      allow delete: if request.auth != null;
    }
  }
}
```

**Summary:**
- `nps_responses`, `studyPlan`, and `tasks`: Public create and read; write and delete are blocked.
- `user`: Public create and read; write requires authentication; delete is blocked.
- `users` (legacy path): Full CRUD restricted to the document owner (UID must match document ID).
- `studyplans` (legacy path): Full CRUD requires authenticated user.

### Metrics / Analytics

Firebase Analytics is enabled for both Android and iOS variants of the StudySprint app. It collects standard lifecycle events automatically via the FlutterFlow Firebase integration.

Custom HEART metrics are supplemented by Firestore data (streak, NPS responses, task completions) as described in [Section E](#e-metrics).

### A/B Testing

Two A/B tests are currently running via Firebase Remote Config (started April 6, 2026, 90-day duration):

**1. Streak Test**
- **What is being tested:** Whether displaying the streak feature increases user retention.
- **Controlled by:** Remote Config parameter `show_streak_feature`.
- **Variants:** Baseline (streak hidden or default behavior) vs. Variant A (streak visible).
- **Primary Metric:** Retention (2–3 days).
- **Current Users Enrolled:** 3

**2. Jide's Test**
- **What is being tested:** A feature variant targeting user retention, controlled via Remote Config.
- **Variants:** Baseline vs. Variant A.
- **Targeting:** 50% of users matching 1 targeting criterion.
- **Primary Metric:** Retention (2–3 days).
- **Current Users Enrolled:** 0 (targeting conditions require verification).

### Remote Configuration

Firebase Remote Config is used to dynamically control feature behavior without requiring a new app release.

**Parameter: `show_streak_feature`**

| Property | Value |
|----------|-------|
| **Description** | Controls whether the streak feature is visible to the user (used in A/B test) |
| **Conditions** | 3 conditions configured |
| **Values** | Multiple values (varies by A/B test variant assignment) |
| **Fetch %** | 100% |
| **Last Published** | April 2, 2026 |

This parameter gates the streak counter UI on the Tasks page. Depending on the user's A/B variant assignment, the streak feature will be shown or hidden, enabling the team to measure its impact on day 2–3 retention.
# Software Requirements Specification

## 1. Introduction

This document specifies the functional and non-functional
requirements, business rules, and constraints of the
personal organization system.

Requirements are organized by functional domain and
prioritized using the MoSCoW method.

For information about the product vision, objectives,
and scope, refer to the [Product Vision](vision.md).

## 2. Functional Requirements

### 2.1 Project Management

#### FR-PROJ-001 — Create Project

- **Description:** The system shall allow users to create
  projects with a name, description, objective, optional
  deadline, categories, priority, and status.
- **Priority:** Must Have

#### FR-PROJ-002 — View Projects

- **Description:** The system shall allow users to view
  their projects and access individual project details.
- **Priority:** Must Have

#### FR-PROJ-003 — Edit Project

- **Description:** The system shall allow users to modify
  project information.
- **Priority:** Must Have

#### FR-PROJ-004 — Delete Project

- **Description:** The system shall allow users to
  permanently delete projects after confirmation and
  choose whether to delete or unlink associated tasks.
- **Priority:** Must Have

#### FR-PROJ-005 — Archive Project

- **Description:** The system shall allow users to archive
  and restore projects without permanently deleting
  their information.
- **Priority:** Must Have

#### FR-PROJ-006 — Project Categorization

- **Description:** The system shall allow users to assign
  multiple categories to each project, using predefined
  or custom categories.
- **Priority:** Should Have

#### FR-PROJ-007 — Project Priority

- **Description:** The system shall allow users to assign
  a numerical priority from 1 to 10 to each project.
- **Priority:** Must Have

#### FR-PROJ-008 — Project Status

- **Description:** The system shall provide the following
  predefined project statuses:
  - Not started
  - In progress
  - On hold
  - Completed
  - Cancelled
- **Priority:** Must Have

#### FR-PROJ-009 — Custom Project Status

- **Description:** The system shall allow users to
  customize the available project statuses.
- **Priority:** Suggested: Should Have

#### FR-PROJ-010 — Project Stages and Milestones

- **Description:** The system shall allow users to define
  and track project stages and milestones.
- **Priority:** Should Have

#### FR-PROJ-011 — External Resources

- **Description:** The system shall allow users to add,
  view, edit, and remove external links associated
  with projects.
- **Priority:** Could Have

### 2.2 Task Management

#### FR-TASK-001 — Create Task

- **Description:** The system shall allow users to create
  tasks independently or associate them with a project.
- **Priority:** Must Have

#### FR-TASK-002 — View Tasks

- **Description:** The system shall allow users to view
  their tasks and access individual task details.
- **Priority:** Must Have

#### FR-TASK-003 — Edit Task

- **Description:** The system shall allow users to modify
  task information.
- **Priority:** Must Have

#### FR-TASK-004 — Delete Task

- **Description:** The system shall allow users to
  permanently delete tasks after confirmation.
- **Priority:** Must Have

#### FR-TASK-005 — Subtask Management

- **Description:** The system shall allow users to create,
  view, edit, complete, and delete subtasks within a task.
- **Priority:** Must Have

#### FR-TASK-006 — Task Scheduling

- **Description:** The system shall allow users to define
  an optional planned date and deadline for each task.
- **Priority:** Must Have

#### FR-TASK-007 — Task Priority

- **Description:** The system shall allow users to assign
  and modify task priorities on a scale from 1 to 10.
- **Priority:** Must Have

#### FR-TASK-008 — Task Status

- **Description:** The system shall allow users to manage
  task progress through the following statuses:
  - To do
  - In progress
  - Done
- **Priority:** Must Have

#### FR-TASK-009 — Estimated Duration

- **Description:** The system shall allow users to
  optionally define an estimated duration for each task.
- **Priority:** Should Have

#### FR-TASK-010 — Recurring Tasks

- **Description:** The system shall allow users to
  configure tasks that repeat periodically.
- **Priority:** Won't Have (MVP)

#### FR-TASK-011 — Task Dependencies

- **Description:** The system shall allow users to
  establish and manage dependencies between tasks.
- **Priority:** Won't Have (MVP)

### 2.3 Daily Planning

#### FR-DAY-001 — Daily Overview

- **Description:** The system shall provide a daily overview
  of planned tasks, overdue tasks, upcoming deadlines,
  and scheduled commitments.
- **Priority:** Should Have

#### FR-DAY-002 — Daily Task Planning

- **Description:** The system shall allow users to manually
  select, organize, and prioritize tasks for a specific day.
- **Priority:** Should Have

#### FR-DAY-003 — Automatic Task Selection

- **Description:** The system shall display relevant tasks
  based on planned dates, deadlines, and completion status.
- **Priority:** Should Have

#### FR-DAY-004 — Daily Availability

- **Description:** The system shall allow users to define
  their daily availability through total available time
  or specific time intervals.
- **Priority:** Should Have

#### FR-DAY-005 — Time Blocking

- **Description:** The system shall allow users to
  optionally assign specific time intervals to tasks.
- **Priority:** Could Have

#### FR-DAY-006 — Date Navigation

- **Description:** The system shall allow users to view
  past, current, and future daily plans.
- **Priority:** Should Have

#### FR-DAY-007 — Pending Task Rescheduling

- **Description:** The system shall identify unfinished
  tasks and suggest rescheduling options.
- **Priority:** Should Have

#### FR-DAY-008 — AI-Assisted Planning

- **Description:** The system shall provide AI-generated
  planning recommendations upon user request, considering
  priorities, deadlines, commitments, and availability.
- **Priority:** Should Have

#### FR-DAY-009 — Daily and Weekly Goals

- **Description:** The system shall allow users to define
  and track daily and weekly goals manually, with optional
  AI-assisted recommendations.
- **Priority:** Should Have

#### FR-DAY-010 — Daily Summary

- **Description:** The system shall provide a summary
  of completed and pending daily activities.
- **Priority:** Could Have

### 2.4 Calendar and Commitments

#### FR-CAL-001 — Create Event

- **Description:** The system shall allow users to create
  events with a title, scheduled date, start time,
  end time, and optional project association.
- **Priority:** Could Have

#### FR-CAL-002 — View Events

- **Description:** The system shall allow users to view
  scheduled events and their details.
- **Priority:** Could Have

#### FR-CAL-003 — Edit Event

- **Description:** The system shall allow users to modify
  event information.
- **Priority:** Could Have

#### FR-CAL-004 — Delete Event

- **Description:** The system shall allow users to
  permanently delete events after confirmation.
- **Priority:** Could Have

#### FR-CAL-005 — Integrated Calendar

- **Description:** The system shall provide an integrated
  calendar displaying scheduled events, deadlines,
  and planned tasks.
- **Priority:** Could Have

#### FR-CAL-006 — Calendar Views

- **Description:** The system shall provide weekly
  and monthly calendar views.
- **Priority:** Could Have

#### FR-CAL-007 — Event Reminders

- **Description:** The system shall allow users to
  configure event reminders and notifications.
- **Priority:** Won't Have (MVP)

#### FR-CAL-008 — External Calendar Integration

- **Description:** The system shall support integration
  with external calendar services.
- **Priority:** Won't Have (MVP)

#### FR-CAL-009 — Recurring Events

- **Description:** The system shall allow users to
  create periodically recurring events.
- **Priority:** Won't Have (MVP)

### 2.5 Time Management

#### FR-TIME-001 — Manual Time Registration

- **Description:** The system shall allow users to manually
  register the time dedicated to projects and tasks.
- **Priority:** Could Have

#### FR-TIME-002 — View Time Records

- **Description:** The system shall allow users to view
  time records associated with projects and tasks.
- **Priority:** Could Have

#### FR-TIME-003 — Edit Time Records

- **Description:** The system shall allow users to modify
  previously registered time records.
- **Priority:** Could Have

#### FR-TIME-004 — Delete Time Records

- **Description:** The system shall allow users to delete
  previously registered time records.
- **Priority:** Could Have

#### FR-TIME-005 — Duration Comparison

- **Description:** The system shall allow users to compare
  estimated task durations with actual recorded durations.
- **Priority:** Could Have

#### FR-TIME-006 — AI-Assisted Time Estimation

- **Description:** The system shall allow the AI assistant
  to use historical time records to improve duration
  estimates and planning recommendations.
- **Priority:** Could Have

### 2.6 AI Assistant

#### FR-AI-001 — Global AI Assistant

- **Description:** The system shall provide a global
  conversational AI assistant accessible from the
  application.
- **Priority:** Must Have

#### FR-AI-002 — Contextual AI Assistant

- **Description:** The system shall provide a contextual
  AI assistant within individual projects, using relevant
  project information during interactions.
- **Priority:** Must Have

#### FR-AI-003 — Conversation History

- **Description:** The system shall store and allow users
  to access previous conversations with the AI assistant.
- **Priority:** Should Have

#### FR-AI-004 — Natural Language Input

- **Description:** The system shall allow users to provide
  organizational information through natural language,
  identifying relevant projects, tasks, deadlines,
  and commitments.
- **Priority:** Must Have

#### FR-AI-005 — Action Proposals

- **Description:** The AI assistant shall propose creation,
  modification, deletion, and rescheduling operations
  based on user requests.
- **Priority:** Must Have

#### FR-AI-006 — Action Review and Approval

- **Description:** The system shall allow users to review,
  edit, approve, or reject AI-generated action proposals
  individually or collectively.
- **Priority:** Must Have

#### FR-AI-007 — Information Clarification

- **Description:** The AI assistant shall request
  clarification whenever the information provided by
  the user is ambiguous or insufficient to determine
  an appropriate action.
- **Priority:** Must Have

#### FR-AI-008 — Context Access Configuration

- **Description:** The system shall allow users to configure
  which project information the AI assistant is authorized
  to access.
- **Priority:** Must Have

#### FR-AI-009 — Personalized Recommendations

- **Description:** The AI assistant shall provide
  personalized recommendations based on authorized
  information about projects, tasks, priorities,
  deadlines, and availability.
- **Priority:** Should Have

#### FR-AI-010 — Task Decomposition

- **Description:** The AI assistant shall assist users
  in breaking down complex activities into tasks
  and subtasks.
- **Priority:** Should Have

#### FR-AI-011 — Duplicate Detection

- **Description:** The AI assistant shall assist users
  in identifying potentially duplicated information
  and tasks.
- **Priority:** Won't Have (MVP)

## 3. Non-Functional Requirements

### 3.1 Usability

#### NFR-USA-001 — Interface Language

- **Description:** The system shall provide its user
  interface in Brazilian Portuguese.
- **Priority:** Must Have

### 3.2 Performance

#### NFR-PERF-001 — Interface Responsiveness

- **Description:** AI requests and other long-running
  operations shall not block user interaction with
  the application.
- **Priority:** Must Have

#### NFR-PERF-002 — Operation Feedback

- **Description:** The system shall provide visible
  feedback during long-running operations.
- **Priority:** Should Have

### 3.3 Security and Privacy

#### NFR-SEC-001 — Credential Protection

- **Description:** API keys and other sensitive credentials
  shall not be exposed in the user interface, logs,
  or source code repository.
- **Priority:** Must Have

#### NFR-SEC-002 — Input Validation

- **Description:** The system shall validate user inputs
  and AI-generated operations before processing
  or persisting data.
- **Priority:** Must Have

#### NFR-PRIV-001 — AI Data Access Control

- **Description:** The system shall respect user-defined
  project access permissions when retrieving information
  for AI interactions.
- **Priority:** Must Have

#### NFR-PRIV-002 — Data Minimization

- **Description:** Only authorized information relevant
  to the current request shall be transmitted to
  external AI services.
- **Priority:** Must Have

### 3.4 Availability

#### NFR-AVL-001 — Offline Operation

- **Description:** All local functionalities shall remain
  available without an internet connection, except AI
  services and remote synchronization.
- **Priority:** Must Have

#### NFR-AVL-002 — AI Service Independence

- **Description:** Unavailability or failure of external
  AI services shall not prevent the execution of
  conventional system operations.
- **Priority:** Must Have

### 3.5 Reliability

#### NFR-REL-001 — Data Persistence

- **Description:** Successfully saved information shall
  remain available after application restart.
- **Priority:** Must Have

#### NFR-REL-002 — Data Integrity

- **Description:** Failed or interrupted operations shall
  not leave persistent data in an inconsistent state.
- **Priority:** Must Have

#### NFR-REL-003 — Automatic Local Backup

- **Description:** The system shall periodically create
  automatic backups of locally stored information.
- **Priority:** Should Have

#### NFR-REL-004 — Manual Data Export

- **Description:** The system shall allow users to
  manually export their stored information.
- **Priority:** Should Have

#### NFR-REL-005 — Data Restoration

- **Description:** The system shall allow users to
  restore information from valid backups.
- **Priority:** Should Have

### 3.6 Maintainability

#### NFR-MNT-001 — Separation of Concerns

- **Description:** The system shall separate presentation,
  business logic, data persistence, and external
  service integration responsibilities.
- **Priority:** Must Have

#### NFR-MNT-002 — Technical Documentation

- **Description:** Relevant requirements, architectural
  decisions, and development instructions shall be
  documented and maintained alongside the source code.
- **Priority:** Must Have

### 3.7 Portability

#### NFR-PORT-001 — Operating System Support

- **Description:** The initial version of the application
  shall support the Windows operating system.
- **Priority:** Must Have

### 3.8 Extensibility

#### NFR-EXT-001 — Modular Architecture

- **Description:** The system shall adopt a modular
  architecture to facilitate future functionality
  additions and integrations.
- **Priority:** Must Have

## 4. Business Rules

### 4.1 Project Management

- **BR-PROJ-001:** Project deadlines are optional.

- **BR-PROJ-002:** A project may have multiple categories.

- **BR-PROJ-003:** Project priorities must be integers
  between 1 and 10.

- **BR-PROJ-004:** Archiving a project must preserve
  its associated information.

- **BR-PROJ-005:** Permanent project deletion requires
  explicit user confirmation.

- **BR-PROJ-006:** When deleting a project, the user must
  choose whether to delete or unlink its associated tasks.

### 4.2 Task Management

- **BR-TASK-001:** A task may exist without being
  associated with a project.

- **BR-TASK-002:** A task may contain multiple subtasks,
  but subtasks cannot contain other subtasks.

- **BR-TASK-003:** Task priorities must be integers
  between 1 and 10.

- **BR-TASK-004:** Tasks associated with a project inherit
  its priority by default. Users may override this value.

- **BR-TASK-005:** Completing a task with unfinished
  subtasks requires explicit user confirmation.

- **BR-TASK-006:** Planned dates and deadlines are optional
  and represent distinct scheduling information.

- **BR-TASK-007:** Estimated task durations are optional.

### 4.3 Daily Planning

- **BR-DAY-001:** Assigning specific time intervals to
  tasks is optional.

- **BR-DAY-002:** Unfinished tasks must remain pending
  until completed or manually rescheduled.

- **BR-DAY-003:** Rescheduling a task must not modify
  its original deadline.

- **BR-DAY-004:** AI-generated recommendations must
  only be presented upon user request.

- **BR-DAY-005:** AI-generated changes to daily plans
  require explicit user approval.

- **BR-DAY-006:** Users must be able to create daily
  plans without using AI.

### 4.4 Calendar and Commitments

- **BR-CAL-001:** Every event must have a scheduled date,
  start time, and end time.

- **BR-CAL-002:** An event's end date and time must
  occur after its start date and time.

- **BR-CAL-003:** Association between an event and
  a project is optional.

- **BR-CAL-004:** Project deadlines and planned tasks
  must be displayed using their original records,
  without requiring duplicate event registration.

### 4.5 Time Management

- **BR-TIME-001:** Time registration is optional.

- **BR-TIME-002:** Each time record must be associated
  with a project or task.

- **BR-TIME-003:** Registered durations must be positive.

- **BR-TIME-004:** Multiple time records may be associated
  with the same project or task.

- **BR-TIME-005:** Time recorded for a task associated
  with a project must contribute to the project's total
  recorded time without duplication.

### 4.6 AI Assistant

- **BR-AI-001:** The AI assistant must not modify system
  records without explicit user approval.

- **BR-AI-002:** The AI assistant must only access
  information authorized by the user.

- **BR-AI-003:** AI-generated action proposals must
  comply with existing business rules.

- **BR-AI-004:** Rejected action proposals must not
  modify persistent data.

- **BR-AI-005:** The system must execute only the actions
  explicitly approved by the user.

- **BR-AI-006:** Destructive operations proposed by the
  AI assistant must follow the same confirmation rules
  as manual operations.

- **BR-AI-007:** The AI assistant must request clarification
  before proposing actions based on ambiguous information.

- **BR-AI-008:** Core system functionality must remain
  available independently of the AI assistant.

## 5. Constraints

- **CON-001 — Application Platform:** The initial product
  shall be developed as a desktop application.

- **CON-002 — Local Storage:** The initial version shall
  use local data storage.

- **CON-003 — AI Connectivity:** AI functionality requires
  an internet connection and access to an external
  AI service.

- **CON-004 — Initial User Scope:** The initial version
  shall support personal use without application-level
  user authentication.

- **CON-005 — Remote Infrastructure:** Remote
  synchronization, multi-user support, and authentication
  shall be implemented in future versions.

- **CON-006 — User Autonomy:** AI-assisted functionality
  shall operate under user supervision and approval.
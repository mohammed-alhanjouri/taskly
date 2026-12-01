# Shared Components

## Overview

This document lists the UI components that should be built once and reused across Taskly.

They were identified by reviewing every screen in the Taskly Figma design: authentication (login, sign up, forgot password, reset password, accept invitation), the app layout (desktop, collapsed and mobile), projects, members, epics, tasks (board, details, mobile), statistics, and each screen's loading, empty and error states.

A component is listed here only when it **does the same job and behaves the same way** on more than one screen. Elements that look similar but serve a different purpose are kept separate, and the reason is explained in [Considered but not shared](#considered-but-not-shared).

---

## Shared Components

| #   | Component             | Description                                                                 | Used In                                                                          | Screenshot                                                    |
| --- | --------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| 1   | Sidebar               | Main app navigation with an optional active-project sub-menu                | All authenticated pages                                                          | [Screenshot](docs/screenshots/Sidebar.png)                    |
| 2   | Header                | Top bar showing the current user's name, role and avatar                    | All authenticated pages                                                          | [Screenshot](docs/screenshots/Header.png)                     |
| 3   | Mobile Bottom Nav     | Bottom tab bar for project sections on mobile                               | Project Epics, Tasks, Members, Details (mobile)                                  | [Screenshot](docs/screenshots/MobileBottomNavBar.png)         |
| 4   | Auth Layout           | Logo + centered card wrapper for unauthenticated pages                      | Login, Sign Up, Forgot Password, Reset Password, Accept Invitation               | [Screenshot](docs/screenshots/AuthLayout.png)                 |
| 5   | Breadcrumb            | Shows the current location inside a project                                 | Tasks Board, Epics, Members, Add Project, Add Epic                               | [Screenshot](docs/screenshots/Breadcrumb.png)                 |
| 6   | Page Header           | Page title, optional subtitle and right-side actions                        | Projects, Tasks Board, Epics, Members, Add Project, Add Epic, Statistics         | [Screenshot](docs/screenshots/PageHeader.png)                 |
| 7   | Button                | Primary, dark, secondary and text actions                                   | Every screen with an action                                                      | [Screenshot](docs/screenshots/PrimaryButton.png)              |
| 8   | Input                 | Single-line text field (text, email, password, search)                      | Auth pages, Add Project, Add Epic, Invite Member, Task/Epic popups, Board, Epics | [Screenshot](docs/screenshots/FilledInput.png)                |
| 9   | Textarea              | Multi-line text field with optional character counter                       | Add Project, Edit Project, Add Epic, Add Task, Task Details, Epic Details        | [Screenshot](docs/screenshots/Textarea.png)                   |
| 10  | Form Field            | Wraps a control with label, required/optional marker, helper and error text | Every form                                                                       | [Screenshot](docs/screenshots/FormField.png)                  |
| 11  | Select                | Dropdown with optional avatar in options                                    | Add Task, Task Details, Epic Details, Add Epic, Statistics filters               | [Screenshot](docs/screenshots/FormSelect.png)                 |
| 12  | Date Field            | Date picker field with calendar icon                                        | Add Task, Task Details, Epic Details, Add Epic                                   | [Screenshot](docs/screenshots/DateField.png)                  |
| 13  | Password Requirements | Live checklist of password rules                                            | Sign Up, Reset Password                                                          | [Screenshot](docs/screenshots/SignupPasswordRequirements.png) |
| 14  | Avatar                | User initials in a colored shape                                            | Header, Task/Epic cards, Selects, Members table, Epic task rows                  | [Screenshot](docs/screenshots/Avatar.png)                     |
| 15  | Badge                 | Small label for statuses, roles and IDs                                     | Tasks (board + mobile), Members, Epics, Task/Epic popups, Accept Invitation      | [Screenshot](docs/screenshots/TaskStatusBadge.png)            |
| 16  | Card                  | Base surface (background, border, radius, shadow) for content blocks        | Projects, Epics, Tasks Board, Statistics                                         | [Screenshot](docs/screenshots/ProjectCard.png)                |
| 17  | Pagination            | Page navigation with previous/next and ellipsis                             | Projects, Epics                                                                  | [Screenshot](docs/screenshots/Pagination.png)                 |
| 18  | Modal                 | Overlay with blurred backdrop, panel and close action                       | Add Task, Task Details, Epic Details, Invite Member                              | [Screenshot](docs/screenshots/InviteMemberModal.png)          |
| 19  | Page Empty State      | Full-page illustration, title, description and call-to-action button        | Projects, Epics                                                                  | [Screenshot](docs/screenshots/ProjectEmptyState.png)          |
| 20  | Empty Placeholder     | Small icon with a short "No Tasks" label inside an empty container          | Tasks Board columns, Statistics week days                                        | [Screenshot](docs/screenshots/EmptyTasksBoard.png)            |
| 21  | Error State           | "Something went wrong" message with a retry button                          | Projects, Epics, Members                                                         | [Screenshot](docs/screenshots/ErrorState.png)                 |
| 22  | Loading State         | Placeholder shapes shown while data loads                                   | Projects, Epics, Members loading states                                          | [Screenshot](docs/screenshots/ProjectsLoading.png)            |

---

## Component Details

### 1. Sidebar

**Why shared:** every authenticated page uses the same navigation, so it lives in the app layout and is written once.

**Variants**

- Expanded (Projects, My Statistics, Collapse, Logout)
- Expanded with active project: adds a collapsible project section (Epics, Tasks, Members, Details)
- Collapsed: icons only, with a popup for the active project's links
- Mobile: opened from the hamburger menu, with a close button

**States:** nav item default and active, project section open and closed.

| Expanded                                          | Collapsed                                                    | Mobile                                                 |
| ------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------ |
| ![Sidebar expanded](docs/screenshots/Sidebar.png) | ![Sidebar collapsed](docs/screenshots/Sidebar-Collapsed.png) | ![Sidebar mobile](docs/screenshots/Sidebar-Mobile.png) |

### 2. Header

**Why shared:** the same user info block appears at the top of every authenticated page. On mobile it changes to a hamburger, the logo and the avatar.

![Header](docs/screenshots/Header.png)

### 3. Mobile Bottom Nav

**Why shared:** on mobile, the project sections (Epics, Tasks, Projects, Members, Details) are reached from the same bottom bar on every project screen.

**States:** tab default and active.

![Mobile bottom nav](docs/screenshots/MobileBottomNavBar.png)

### 4. Auth Layout

**Why shared:** all unauthenticated pages use the same structure: the logo at the top and the content in a centered card. Only the card content changes.

**Used in:** Login, Sign Up, Forgot Password, Reset Password, Accept Invitation.

![Auth layout](docs/screenshots/AuthLayout.png)

### 5. Breadcrumb

**Why shared:** shows the user's position inside a project in the same format everywhere (`Projects > Project name > Section`). The last item is the current page and is not a link.

![Breadcrumb](docs/screenshots/Breadcrumb.png)

### 6. Page Header

**Why shared:** every main page starts with a title, an optional subtitle, and optional actions on the right (search input, primary button).

**Props to consider:** `title`, `subtitle?`, `actions?`, `breadcrumb?`.

![Page header](docs/screenshots/PageHeader.png)

### 7. Button

**Why shared:** actions use a small, consistent set of styles across the app.

**Variants**

| Variant                | Examples                                          | Screenshot                                         |
| ---------------------- | ------------------------------------------------- | -------------------------------------------------- |
| Primary (blue)         | Log In, Create Project, New Epic, Send Invitation | ![Primary](docs/screenshots/PrimaryButton.png)     |
| Dark (navy)            | Retry Connection                                  | ![Dark](docs/screenshots/DarkButton.png)           |
| Secondary (light blue) | Close                                             | ![Secondary](docs/screenshots/SecondaryButton.png) |
| Ghost / text           | Cancel, Back, + Add Task                          | ![Ghost](docs/screenshots/Ghost:Text.png)          |
| Text with icon         | Copy link                                         | ![Text with icon](docs/screenshots/TextIcon.png)   |

**Options:** leading icon, full width (auth forms), size (auth buttons are taller than page buttons).
**States:** default, hover, disabled, loading (while a form submits).

### 8. Input

**Why shared:** every form uses the same text field. Only the type, placeholder and icons change.

**Variants**

| Variant                        | Used in                                          | Screenshot                                                    |
| ------------------------------ | ------------------------------------------------ | ------------------------------------------------------------- |
| Filled (light blue, no border) | Auth pages, Add Project, Add Epic, Invite Member | ![Filled](docs/screenshots/FilledInput.png)                   |
| Bordered (white with border)   | Add Task, Task Details, Epic Details             | ![Bordered](docs/screenshots/BorderedInput.png)               |
| Search (leading icon)          | Tasks Board, Epics                               | ![Search](docs/screenshots/SearchInput.png)                   |
| Trailing icon                  | Invite Member (mail icon)                        | ![Trailing icon](docs/screenshots/TrailingIcon.png)           |
| Password (show/hide toggle)    | Login, Sign Up, Reset Password                   | ![Password](<docs/screenshots/Password(Show:HideToggle).png>) |

**States:** default, focus, filled, error, disabled/read-only.

### 9. Textarea

**Why shared:** project, epic and task descriptions all use the same multi-line field.

**Options:** character counter (`0 / 500 characters`), "Optional" marker, filled and bordered variants (same as Input).

![Textarea](docs/screenshots/Textarea.png)

### 10. Form Field

**Why shared:** each form control is wrapped in the same structure: a label, then the control, then helper or error text. Building it once keeps spacing and error handling consistent.

**Parts:** label, required marker (`*`), "Optional" hint, helper text (e.g. "3-50 characters, letters only"), error message with icon.

![Form field with error](docs/screenshots/FormField.png)

### 11. Select

**Why shared:** status, assignee, epic and filter dropdowns all behave the same way: open a list, pick one value.

**Variants:** plain text options (Status, Epic); options with an avatar (Assignee); filter style (Statistics: All Projects / All Statuses).
**States:** placeholder ("Select a member…"), selected, open, disabled/read-only.

| Form select                                | Filter select                                 |
| ------------------------------------------ | --------------------------------------------- |
| ![Select](docs/screenshots/FormSelect.png) | ![Filters](docs/screenshots/FilterSelect.png) |

### 12. Date Field

**Why shared:** due dates, deadlines and created dates use the same calendar-icon field.

**States:** editable (Due Date, Deadline) and read-only (Created At).

![Read-only fields](docs/screenshots/DateField.png)

### 13. Password Requirements

**Why shared:** both Sign Up and Reset Password validate the new password against the same rules and show live feedback.

**Item states:** met (green check) and not met (grey circle).

| Sign Up                                                               | Reset Password                                                     |
| --------------------------------------------------------------------- | ------------------------------------------------------------------ |
| ![Sign up checklist](docs/screenshots/SignupPasswordRequirements.png) | ![Reset checklist](docs/screenshots/ResetPasswordRequirements.png) |

<!-- >  The two screens show this list in different styles and with slightly different rules. -->

### 14. Avatar

**Why shared:** users are represented by their initials everywhere a person appears.

**Variants**

- Size: small (task cards, selects, epic task rows), medium (epic cards, members table), large (header)
- Shape: rounded square (header, epic cards, members) and circle (task cards, selects)
- Color: background color varies per user

| Header                                              | Epic card                                   |
| --------------------------------------------------- | ------------------------------------------- |
| ![Avatar header](docs/screenshots/HeaderAvatar.png) | ![Avatar epic](docs/screenshots/Avatar.png) |

### 15. Badge

**Why shared:** short labels with a colored background appear across many screens. One component with color variants keeps them consistent.

**Variants**

| Type        | Values                                                                               | Screenshot                                      |
| ----------- | ------------------------------------------------------------------------------------ | ----------------------------------------------- |
| Task status | To Do, In Progress, Blocked, In Review, Ready for QA, Reopened, Ready for Prod, Done | ![Status](docs/screenshots/TaskStatusBadge.png) |
| Member role | Owner, Admin, Member, Viewer                                                         | ![Role](docs/screenshots/MemberRoleBadge.png)   |
| ID tag      | EPIC-102, TASK-125                                                                   | ![ID](docs/screenshots/IDTagBadge.png)          |

Related status displays such as the board column headers (dot, label, count) and the statistics day chips (label, count) reuse the same status colors:

![Column headers](docs/screenshots/StatusColumnHeader.png)
![Day chips](docs/screenshots/StatusDayChips.png)

### 16. Card

**Why shared:** project, epic, task and statistics blocks sit on the same surface (background, border, radius, shadow). The **card shell** is shared, and each feature builds its own content inside it (see [Considered but not shared](#considered-but-not-shared)).

| Project card                                 | Epic card                              | Task card                              |
| -------------------------------------------- | -------------------------------------- | -------------------------------------- |
| ![Project](docs/screenshots/ProjectCard.png) | ![Epic](docs/screenshots/EpicCard.png) | ![Task](docs/screenshots/TaskCard.png) |

### 17. Pagination

**Why shared:** long lists (projects, epics) are split into pages with the same control.

**Parts:** previous, page numbers, ellipsis, next. **States:** active page, disabled previous/next.

![Pagination](docs/screenshots/Pagination.png)

### 18. Modal

**Why shared:** all popups share the same overlay (dimmed and blurred background), panel, close behavior (close button, Escape, click outside) and focus handling. Only the body changes.

**Variants**

- Small dialog: Invite Member
- Large two-column form: Add Task and Task Details (the same layout, so this body is shared between the two)
- Details panel: Epic Details

| Invite Member                                     | Task Details                                   | Epic Details                                   |
| ------------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| ![Invite](docs/screenshots/InviteMemberModal.png) | ![Task](docs/screenshots/TaskDetailsModal.png) | ![Epic](docs/screenshots/EpicDetailsModal.png) |

### 19. Page Empty State

**Why shared:** when a main list has no items yet, Projects and Epics show the same centered layout: an illustration, a large title, a description and a primary button that starts the first item. Only the illustration and the text change, so the illustration is passed in as content and the layout and typography are written once.

**Props to consider:** `illustration`, `title`, `description`, `actionLabel`, `onAction`.

| Projects                                                  | Epics                                               |
| --------------------------------------------------------- | --------------------------------------------------- |
| ![Projects empty](docs/screenshots/ProjectEmptyState.png) | ![Epics empty](docs/screenshots/EpicEmptyState.png) |

### 20. Empty Placeholder

**Why shared:** a small placeholder (calendar-x icon + "No Tasks") fills an empty container in two different features: each Tasks Board column and each day of the Statistics week. It has no action and only needs the label.

It is kept separate from the Page Empty State because its purpose is different. It fills a small slot inside a page, rather than replacing the whole page content and guiding the user to a first action.

| Tasks Board column                                    | Statistics day                                         |
| ----------------------------------------------------- | ------------------------------------------------------ |
| ![Board column](docs/screenshots/EmptyTasksBoard.png) | ![Statistics day](docs/screenshots/EmptyTasksStat.png) |

### 21. Error State

**Why shared:** when a list fails to load, Projects, Epics and Members show the same icon, title, message and "Retry Connection" button. Only the message changes.

**Props to consider:** `message`, `onRetry`.

![Error state](docs/screenshots/ErrorState.png)

### 22. Loading State

**Why shared:** loading states use the same animated placeholder blocks. They are arranged as cards (Projects, Epics) or table rows (Members).

| Cards                                                     | Table                                                   |
| --------------------------------------------------------- | ------------------------------------------------------- |
| ![Projects Loading](docs/screenshots/ProjectsLoading.png) | ![Members Loading](docs/screenshots/MembersLoading.png) |

---

## Considered but not shared

| Element                                          | Why it is not a shared component                                                                                                                                      |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Project card, Epic card, Task card               | They share the Card shell, but each shows different data and has its own behavior (task cards are draggable and have a "Delayed" state). Each is a feature component. |
| Epic task row (Epic Details)                     | Shows a task, but with a different layout and purpose from the board task card.                                                                                       |
| Stat cards, donut chart, weekly calendar         | Appear only on the Statistics page.                                                                                                                                   |
| Form server error ("Failed To Add New Project…") | A text style inside the form, covered by Form Field error text.                                                                                                       |

![Form server error](docs/screenshots/FormServerError.png)

---

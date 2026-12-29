# Project: Modern Todo List & Task Management Application

## 1. Project Overview

Build a modern, professional, and responsive Todo List & Task Management web application.

The application should provide a clean and intuitive interface that allows users to manage their daily tasks efficiently.

The design should follow a modern SaaS dashboard aesthetic, combining a professional appearance with a simple and user-friendly experience.

**Important:** This application does not require authentication or login functionality. Users should be able to access the application directly.

## 2. Design & Visual Guidelines

Create a modern and professional UI with the following design direction:

### Color Palette

- Primary: Orange (#F97316)
- Primary Hover: Dark Orange (#EA580C)
- Background: Near Black (#111111)
- Surface: Dark Gray (#1C1C1C)
- Secondary Surface: (#262626)
- Primary Text: White (#FFFFFF)
- Secondary Text: Gray (#A3A3A3)
- Border: (#333333)
- Success: Green
- Warning: Yellow
- Danger: Red
- Info: Blue

### Design Principles

- Modern SaaS dashboard aesthetic.
- Minimalist, clean, and professional.
- Dark theme as the default theme.
- Orange as the primary accent color.
- Consistent spacing and typography.
- Subtle shadows, borders, and rounded corners.
- Smooth hover effects and micro-interactions.
- Clear visual hierarchy.
- Avoid excessive gradients and unnecessary decorations.
- Use Lucide icons where appropriate.

The interface should feel like a premium productivity application rather than a basic CRUD application.

## 3. Application Layout

Create a dashboard layout with:

### Sidebar Navigation

- Application logo and name: "TaskFlow".
- Dashboard.
- All Tasks.
- My Tasks.
- Settings (visual placeholder only; no actual settings functionality required).
- Sidebar should have a dark background.
- Highlight the active navigation item using the primary orange color.

### Main Content Area

The main dashboard should contain:

**Header**

- Page title: "Task Management".
- Short description: "Organize your work and stay productive."
- Search input.
- Add New Task button with primary orange styling.

**Task Overview Cards**

Display four summary cards:

1. Total Tasks
2. To Do
3. In Progress
4. Completed

Each card should display:

- Relevant icon.
- Status label.
- Total task count.
- Subtle visual distinction.

Also provide a separate visual indicator for blocked tasks where appropriate.

## 4. Task Management Features

Implement complete CRUD functionality.

Users must be able to:

- View all tasks.
- Create a new task.
- Edit an existing task.
- Delete a task.
- Change task status.
- Search tasks.
- Filter tasks.
- Sort tasks.

### Task Data Structure

Each task should have the following properties:

- id: Unique identifier.
- title: Task title (required).
- description: Task description (optional).
- status: Task status.
- priority: Low, Medium, High.
- dueDate: Task deadline (optional).
- createdAt: Creation timestamp.
- updatedAt: Last update timestamp.

### Task Status

The application must support four task statuses:

1. **Todo** — Tasks that have not been started.
2. **In Progress** — Tasks currently being worked on.
3. **Blocked** — Tasks that cannot proceed due to dependencies or other obstacles.
4. **Completed** — Tasks that have been successfully finished.

Use distinct colors and badges for each status.

## 5. Task Views

Provide two ways to visualize tasks:

### A. List View

Display tasks in a clean table or list with the following columns:

- Task Name
- Priority
- Status
- Due Date
- Created Date
- Actions

Actions should include:

- Edit.
- Delete.
- Change Status.

### B. Kanban Board

Display tasks in four columns:

- Todo
- In Progress
- Blocked
- Completed

Each column should display:

- Status title.
- Task count.
- Task cards.

Task cards should display:

- Task title.
- Short description.
- Priority badge.
- Due date.
- Action menu.

If possible, implement drag-and-drop functionality to move tasks between status columns. The task status must update automatically after moving a card.

Provide a toggle to switch between List View and Kanban View.

## 6. Create & Edit Task

Use a modal or slide-over panel for creating and editing tasks.

Form fields:

- Task Title (required).
- Description.
- Priority (Low, Medium, High).
- Status (Todo, In Progress, Blocked, Completed).
- Due Date.

Validation:

- Task title is required.
- Display clear validation messages.
- Prevent submission when required fields are invalid.

After successfully creating or updating a task, refresh the displayed data immediately.

## 7. Search, Filter & Sorting

Implement the following functionalities:

**Search**

- Search tasks by title or description.
- Search results should update dynamically.

**Filter**

- Filter by task status.
- Filter by priority.
- Filter by due date.

**Sorting**

- Newest first.
- Oldest first.
- Due date ascending.
- Due date descending.
- Priority.

Provide a clear/reset filter option.

## 8. User Experience

Ensure the following UX behaviors:

- Confirmation dialog before deleting a task.
- Toast notification after creating, updating, or deleting a task.
- Empty state when there are no tasks.
- Loading state when applicable.
- Responsive design for desktop, tablet, and mobile.
- Consistent button and input styles.
- Smooth transitions between views.
- Clear feedback when changing task status.

## 9. Data Persistence

Since authentication and backend functionality are not required for this initial version:

- Use browser localStorage to persist tasks.
- Tasks must remain available after refreshing the browser.
- Initialize the application with several realistic sample tasks on the first visit.
- Do not overwrite existing user data when the application reloads.
- Implement CRUD operations using a clean and reusable data management layer.

## 10. Technical Guidelines

- Use the existing project stack and conventions if a project already exists.
- Follow component-based architecture.
- Separate UI components, business logic, and data management.
- Create reusable components for buttons, badges, cards, modals, and form inputs.
- Use clean and maintainable code.
- Avoid unnecessary dependencies.
- Ensure there are no console errors.
- Implement proper empty and error states.

## 11. Expected Deliverables

Build a fully functional Todo List & Task Management application with:

- Modern dark-themed SaaS dashboard.
- Orange and black visual identity.
- Dashboard overview.
- List View.
- Kanban Board.
- Four task statuses.
- Complete CRUD functionality.
- Search, filter, and sorting.
- LocalStorage persistence.
- Responsive layout.

## Final Instruction

Prioritize both visual quality and functional completeness.

Do not create a generic or outdated Todo List interface.

The final result should look and feel like a polished productivity SaaS product that could realistically be used by a professional software development team.

Make all primary interactions functional. Do not leave buttons, menus, or forms as visual-only elements.

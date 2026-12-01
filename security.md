Software Security

1. User Roles and Access Control

The project has three user roles:

Admin

- Can manage all users.
- Can create, update, and delete tasks.
- Can view and manage all tasks.
- Can manage user roles and permissions.

Manager

- Can create tasks.
- Can view and update tasks.
- Can assign tasks to team members.
- Can view tasks belonging to their team.

Member

- Can view tasks assigned to them.
- Can update the status of their assigned tasks.
- Cannot manage users or change user roles.
- Cannot delete tasks or access administrative functions.

2. Sensitive Endpoints

The following endpoints require security checks:

POST "/api/tasks"

- Sensitive because it creates new tasks.
- Only Admin and Manager should be allowed to create tasks.
- The request body must be validated.

GET "/api/tasks"

- Sensitive because it may return private task information.
- Admin can view all tasks.
- Manager can view tasks belonging to their team.
- Member can view only their assigned tasks.

PUT "/api/tasks/:id"

- Sensitive because it updates task information.
- Only authorized users can update a task.
- Members can update the status of their assigned tasks only.

DELETE "/api/tasks/:id"

- Sensitive because it permanently removes a task.
- Only Admin should be allowed to delete tasks.

User Management Endpoints

- Sensitive because they manage user accounts and roles.
- Only Admin should be allowed to manage users and permissions.

3. Five Security Risks

Risk 1: Missing Authentication

If users can access the API without logging in, unauthorized people may access the system.

Mitigation: Require authentication for protected endpoints.

Risk 2: Broken Access Control

A user may access or modify tasks that belong to another user.

Mitigation: Check the user's role and task ownership before allowing access.

Risk 3: Invalid User Input

Invalid or malicious input may cause errors or unexpected behavior.

Mitigation: Validate and sanitize user input on the server.

Risk 4: SQL Injection

If user input is directly added to SQL queries, attackers may manipulate database queries.

Mitigation: Use parameterized queries and never build SQL queries by concatenating user input.

Risk 5: Weak Password and Secret Storage

Plain-text passwords or exposed API keys can compromise the system.

Mitigation: Store passwords using secure password hashing and keep secret keys in environment variables.

Conclusion

Security must be considered from the beginning of software development. Authentication, authorization, input validation, and secure data handling help protect the Smart Team Task Manager from common security risks.

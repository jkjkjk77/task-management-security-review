# Task Management API — Security Review

This repository contains the Chapter 6 security review deliverable for a Task Management API.

## Deliverables

- [`SECURITY_REVIEW.pdf`](./SECURITY_REVIEW.pdf) — formatted report for review/submission
- [`SECURITY_REVIEW.md`](./SECURITY_REVIEW.md) — editable Markdown version of the report

## Report contents

1. Role-based access matrix: Admin, Manager, Member
2. Sensitive API endpoint patterns and required controls
3. Five security risks with mitigations
4. Additional security recommendations
5. Conclusion and review limitations

## Important scope note

This is a **design-level review** based on a typical task-management API. The exact source code and route definitions of the class reference repository were not accessible for verification when this report was prepared. Endpoint paths are therefore representative patterns, not confirmed routes. Before presenting this as a code-specific audit, compare the paths and permissions with the actual project implementation.

## Suggested validation checklist

- Confirm the actual authentication and task/project routes.
- Confirm whether the application implements Admin, Manager, and Member roles.
- Test that users cannot access another user's tasks or projects.
- Test that ordinary users cannot change roles or ownership fields.
- Confirm secrets, passwords, and tokens are not exposed in API responses or logs.

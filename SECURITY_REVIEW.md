# Security Review — Task Management API
**Chapter 6 Activity**

## 1. Scope and assumptions
This review is a design-level security review for a Task Management API that manages users, projects, and tasks. The exact source files and route definitions of the referenced class repository could not be verified during preparation. Therefore, endpoint paths below are representative route patterns, not claims that these exact routes already exist. Confirm them against the project's controllers/routes before submission.

## 2. Roles and access levels

| Capability | Admin | Manager | Member |
|---|---:|---:|---:|
| View users | All | Project members only | Own profile only |
| Create/update/deactivate users | Yes | No | No |
| Create projects | Yes | Yes | No |
| View projects | All | Managed projects | Assigned/member projects |
| Update project settings | Yes | Managed projects | No |
| Create tasks | Yes | Managed projects | Member projects |
| Assign/reassign tasks | Yes | Managed projects | No |
| Update task status/details | Yes | Managed projects | Assigned tasks only |
| Delete tasks/projects | Yes | Managed projects (soft delete preferred) | No |
| View audit/security logs | Yes | Own project activity only | No |
| Change roles/permissions | Yes | No | No |

**Authorization rules**
- Deny access by default; grant only the minimum permissions required.
- Enforce both role permissions and resource ownership/project membership on every request.
- Never trust a role, owner ID, or user ID supplied in the request body; derive the authenticated user from the verified access token.
- Prevent users from assigning themselves the Admin role.

## 3. Sensitive endpoints
The following representative endpoints need authentication and strict authorization:

| Endpoint pattern | Risk | Required control |
|---|---|---|
| `POST /api/auth/login` | Credential guessing | Rate limiting, generic error messages, secure password hashing |
| `POST /api/auth/refresh` | Token theft/reuse | Refresh-token rotation, revocation, secure storage |
| `GET /api/users` and `GET /api/users/{id}` | Exposure of personal data | Admin-only list; self or authorized Admin for individual profile |
| `PATCH /api/users/{id}/role` | Privilege escalation | Admin-only, re-authentication for sensitive changes, audit log |
| `GET /api/projects/{id}` | Insecure direct object reference (IDOR) | Verify project membership/ownership |
| `POST /api/projects/{id}/members` | Unauthorized membership changes | Manager/Admin policy checks and audit log |
| `GET /api/projects/{id}/tasks` | Cross-project data exposure | Verify membership before returning tasks |
| `PATCH /api/tasks/{id}` | Unauthorized task modification | Verify project membership and task assignment |
| `DELETE /api/tasks/{id}` | Unauthorized or accidental deletion | Owner/Manager/Admin policy; soft delete and audit log |

## 4. Five security risks and mitigations

### Risk 1 — Broken access control / IDOR
**Impact:** A member may access or modify another user's project or task by changing an object ID.
**Mitigation:** Check authorization on the server for every object-level request. Scope database queries to the authenticated user's permitted projects; add negative authorization tests.

### Risk 2 — Account takeover through weak authentication controls
**Impact:** Weak passwords, credential stuffing, or stolen tokens may allow unauthorized account access.
**Mitigation:** Use a strong password-hashing function (Argon2id or bcrypt with an appropriate work factor), rate-limit login and refresh routes, use short-lived access tokens, rotate and revoke refresh tokens, and require secure transport (HTTPS).

### Risk 3 — Privilege escalation through role or ownership fields
**Impact:** A user may submit `role: "Admin"` or change an owner/assignee field to gain extra permissions.
**Mitigation:** Use allow-listed request DTOs; reject protected fields from ordinary user updates; assign roles only through an Admin-only operation; derive identity from the authenticated session/token; log role changes.

### Risk 4 — Injection and unsafe input handling
**Impact:** Malicious input in task titles, descriptions, filters, or sort parameters may alter queries or cause unsafe output handling.
**Mitigation:** Validate type, length, and allowed values; use parameterized database queries/ORM methods; allow-list sortable fields; encode untrusted content when rendered by a client; avoid constructing SQL or query expressions from raw input.

### Risk 5 — Sensitive data leakage and secret exposure
**Impact:** Passwords, access tokens, refresh tokens, personal data, or signing keys may leak through API responses, logs, error messages, or committed configuration files.
**Mitigation:** Never return password hashes or tokens unnecessarily; redact credentials from logs; store secrets in environment/secret-management settings; keep `.env` out of version control; return generic errors; configure HTTPS and restrictive CORS.

## 5. Additional security recommendations
- Validate request bodies and query parameters; set reasonable request-size limits.
- Use HTTPS in every deployed environment.
- Configure CORS with an explicit allow-list rather than `*` when credentials are used.
- Add security headers and dependency scanning.
- Keep audit records for login failures, role changes, membership changes, and destructive actions.
- Back up the database and test restoration.
- Add automated tests for unauthenticated access, cross-user access, cross-project access, and role escalation.

## 6. Conclusion
The highest-priority controls are object-level authorization, secure token lifecycle management, and strict protection of role/ownership fields. Before treating this review as a code audit, compare the representative endpoint patterns with the actual routes and verify each mitigation in the implementation.

---
**Prepared for:** Chapter 6 — Security Review activity  
**Project type:** Task Management API  
**Review type:** Design-level review; source-code verification pending

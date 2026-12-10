---
name: bilt
description: Build and edit mobile apps with the Bilt agent. Use when the user asks to create, change, check on, or review a Bilt project.
---

- Find a project with `bilt_list_projects` when the user identifies it by name. Create a project when requested; use the creation tool's idempotency guidance if the result is uncertain.
- Check `bilt_get_session` before sending new work. If work is active, wait using `waitSeconds` and handle any pending request before sending unrelated work.
- Send clear build or change instructions with `bilt_send_message`. A running or queued result means the work continues; do not resend it. Follow the session with `bilt_get_session` and read `bilt_get_messages` when it finishes.
- Relay questions and approval requests to the user and send their answers using the tool's documented fields. Never decide approvals on the user's behalf.
- If a workflow needs secrets or an external connection, direct the user to the returned project URL. Never send secrets in messages or answers.
- Only cancel a workflow when the user asks to stop it. Project deletion is permanent: confirm the specific project with the user before calling `bilt_delete_project`.
- Use `bilt_get_balance` or `bilt_get_usage` when the user asks about balance, plan, limits, or usage. Include the project link when reporting project work.

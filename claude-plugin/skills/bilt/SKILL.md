---
name: bilt
description: Build and edit mobile apps with the Bilt agent. Use when the user asks to create, change, check on, or review a Bilt project.
---

- Find a project with `bilt_list_projects` when the user identifies it by name. Create a project only when asked. If `bilt_create_project` reports that creation is unconfirmed, retry with the key from the error and the exact same name and description rather than creating a second project.
- Check `bilt_get_session` before sending new work. If work is active, wait using `waitSeconds` and handle any pending request before sending unrelated work.
- Send build or change requests with `bilt_send_message`. A running or queued result means the work continues in the background: do not resend it. Follow it with `bilt_get_session` and `waitSeconds`, repeating while `hasActiveWorkflows` is true (builds usually take a few minutes), and read `bilt_get_messages` once there is no active work or pending request.
- Handle `pendingRequest` whenever it appears, even while other work is active. Relay questions and approval requests to the user and send their answers with `answers` or `approved` and the request's `workflowId`. Never decide approvals on the user's behalf.
- Never pass API keys or other secrets through `bilt_send_message`. If a workflow needs secrets or an external connection, direct the user to the project link to enter them in Bilt.
- Use `bilt_update_project` only when the user asks to rename a project or change its description or guidelines. Each field replaces its previous value, so read the project with `bilt_get_project` first when the user wants to extend existing guidelines rather than overwrite them.
- Only call `bilt_cancel_workflow` when the user explicitly asks to stop a build.
- Project deletion is permanent. Confirm the specific project with the user before calling `bilt_delete_project`. If it reports that a Bilt Cloud backend holds end-user data, tell the user to handle that in the Bilt app first.
- Before a large build, or when the user asks about balance, plan, limits or usage, use `bilt_get_balance` or `bilt_get_usage`. Top-ups and plan changes are made in the Bilt app, not through these tools.
- Always include the project link from the tool result.

---
name: arbitralis-notificacoes
description: Use when the user wants to look up, draft or send extrajudicial notifications (notificação extrajudicial), notification templates or batches, or check delivery tracking per channel, in their Arbitralis office.
---

# Extrajudicial notifications

Answer in the user's language. Follow the rules in `arbitralis-getting-started`.

## Read

- `list_notification_templates`: published templates the office can use.
- `list_notification_batches`: batches already confirmed for sending. Drafts do not appear here; open a draft with `get_notification_batch` and its id.
- `get_notification_batch`, `list_notifications` (the notifications of one batch) and `get_notification` (delivery per channel, tracking, whether the notified person replied). A reply's text is never available, only whether and when it happened.

Queries start from a batch. The connector cannot search by name, CPF or free text across batches.

## Draft (nothing is sent)

1. Ask which template to use, list the templates and use the id of the chosen one.
2. Collect the required fields from the user. Do not guess missing data; ask.
3. Create the draft with `create_notification_draft` (one notification) or `create_notification_batch_draft` (up to 50 rows). Rows with problems come back with the reason without blocking the others: report them.
4. Show the draft and give the review link returned in the result so the user can review it on the Arbitralis platform.

## Send (reaches other people)

1. Confirm the user really wants to send, and whether now or scheduled.
2. Call `preview_send_notification_batch` and show the user the summary: how many notifications, by which channel, and when they leave.
3. Ask for an explicit "yes". Only then call `send_notification_batch` with the same data, using the confirmation token or form that the server asks for. Do not produce or reuse tokens yourself.
4. After sending, tell the user the platform holds the send for a short window during which it can be cancelled on the platform. The connector cannot cancel, resend, edit or delete.
5. Follow delivery with the read tools.

If the server answers that a confirmation is required, invalid, declined or stale, start again from the preview; do not retry the action blindly. Sending by physical letter is not available through the connector: only e-mail and WhatsApp.

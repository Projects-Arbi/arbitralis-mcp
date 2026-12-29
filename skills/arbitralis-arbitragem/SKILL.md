---
name: arbitralis-arbitragem
description: Use when the user wants to look up arbitral cases (processo arbitral, arbitragem digital), their events, documents or pending tasks, upload files, prepare an arbitral draft, or file a case in their Arbitralis office.
---

# Digital Arbitration

Answer in the user's language. Follow the rules in `arbitralis-getting-started`.

## Read

- `list_arbitral_processes`, `get_arbitral_process`, `list_arbitral_process_events`, `list_arbitral_process_documents`, `list_arbitral_process_tasks`.
- Documents and tasks are metadata only. The connector cannot read or download the contents of arbitration documents: never claim to have read one.

## Prepare (nothing is filed)

1. Files: `create_arbitral_upload_link` gives a link for the user to upload documents; in the assistant, files attached to the conversation can be added with `attach_arbitral_files`. List what was uploaded with `list_arbitral_uploaded_files` and, if needed, adjust classification with `classify_arbitral_uploaded_files`.
2. Collect the parties and claim data from the user. Do not invent or infer them from documents you cannot read.
3. Create the draft with `prepare_arbitral_draft` and change it with `update_arbitral_draft`. Show the user what was recorded.

## File (reaches the other party)

1. Call `preview_file_arbitral_draft` and show the summary and any warnings, including mismatches in party names it reports.
2. Tell the user that filing distributes the case and that the connector cannot edit, cancel or delete a filed case.
3. Ask for an explicit "yes". Only then call `file_arbitral_draft`, following the confirmation flow the server asks for (it may show a form to the user instead of a token). Never create a token yourself.

Give no opinion on the merits or on the likely outcome of a case. Filing requires the arbitration send permission and an Editor role or higher; if the server refuses, report the error and the missing permission.

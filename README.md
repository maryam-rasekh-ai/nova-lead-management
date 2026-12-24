# Nova Lead Management

An n8n workflow for a service agency. A visitor can fix a mistyped phone number without re-entering their name or service. The team receives two separate queues in Google Sheets.

## Workflow Overview

![Nova Lead Management - n8n Workflow](./workflow.png)


| Input | Result |
| --- | --- |
| Invalid phone | Ask again. No write until the phone passes. |
| Valid phone and email matching the project pattern | New Leads |
| Valid phone and missing or nonmatching email reaching the IF node | Customers to Call |

## Run a private test

1. Import `nova-lead-management.json` into a **new** n8n workflow. Keep the original workflow separate. Leave the demo unpublished.
2. Create a blank test spreadsheet with tabs named **New Leads** and **Customers to Call**. Paste the following tab-separated header row into A1 of both tabs.

```text
name	phone	email	service	submittedAt	requestedID
```

3. Format the phone and requestedID columns as plain text. In **both** Google Sheets nodes select your own credential, replace the placeholder document URL with the test spreadsheet URL and confirm the correct tab. Verify **Append or Update Row** matches on `requestedID`. Check all six mappings if refreshing the schema.
4. Start a manual test using synthetic data only. Follow [the test checklist](TESTS.md). Do not commit a connected export, real leads, private sheet links or execution screenshots containing personal data.

## How the correction works

The trigger supplies one request per execution. The phone IF accepts an optional leading plus followed by 10–15 digits. A failed check opens the second form. Edit Fields restores the original trigger data, replaces only the phone and sends it back through the phone check. The email IF runs after the phone passes.

The original keys `name ` and `Phone Number ` end in a space. The correction form key `Phone Number` has no trailing space. Keep the expressions and field names in sync when renaming them.

## Public template changes and limits

- Removed account references, private spreadsheet URLs and instance metadata. Generated fresh node, condition and webhook IDs. Trimmed mapped text and fixed the Logo Design option.
- The demo uses `nova-` plus the original submission timestamp as its match key. The original workflow also included the phone number. Use a fresh test sheet because existing keys will not match. Replaying an identical item can target the same row in the same tab. A new form submission normally has a different time. This is not customer deduplication.
- A timestamp can collide. Before production, assign a unique opaque request ID once at intake and preserve it across retries. Test concurrent writes and cross-tab changes. The correction loop has no retry cap. Add a limit and recovery path before deployment.
- These checks validate formatting only. Email input can be rejected by the form before the email IF runs. The live spreadsheet still contains personal data. Restrict access and verify untrusted cell content is stored as literal text before accepting public submissions.

## Verification

The author imported this template into a separate n8n workflow and connected a test spreadsheet. Manual checks covered valid email routing, a missing email after one phone correction, and a valid email after two corrections. Replaying each Sheets node with its previous input left the row count unchanged in both tabs. These checks cover sequential replays only. See [TESTS.md](TESTS.md) for remaining checks.

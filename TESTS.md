# Acceptance tests

Use a new test sheet. All names, phone strings and emails below are examples. Do not call or message them.

| Test | Input or action | Expected result |
| --- | --- | --- |
| Valid email | Demo A, 00000000001, a@example.com | One New Leads row. Keep the initial zeros. |
| Empty email | Demo B, 00000000002, blank | One Customers to Call row. |
| One correction | Demo C, 123, blank, then 00000000003 | No early row. Keep the original service and time. |
| Two corrections | Demo D, 123, d@example.com, then 456, then 00000000004 | Show the correction form twice. Write once to New Leads. |
| Replay | Reuse the same incoming item in each Sheets node without resubmitting the form | Unchanged row count in each tab. Verify requestedID before and after. |
| Form validation | Try diana@ and diana@example | Record whether the form blocks submission. If blocked, the email IF was not exercised. |
| Direct IF check | In an isolated copy, give the email IF a synthetic item with email set to a single dot | False branch. Do not write to a live sheet. |
| Whitespace | Test an item with padded phone and email values | Stored values are trimmed. No phone in requestedID. |

## Manual results for the imported template

The author reported these results using a separate test spreadsheet. The cases above are reusable examples. Actual test inputs varied.

| Scenario | Result |
| --- | --- |
| Valid phone and email | Emma Test appeared in New Leads. |
| Blank email, one phone correction | Daniel Test appeared in Customers to Call with the corrected phone. |
| Valid email, two phone corrections | Alex Test appeared once in New Leads with the corrected phone and retained email. |
| Replay the lower Sheets node with Daniel’s input | No additional row. |
| Replay the upper Sheets node with Alex’s input | No additional row. |

## Remaining checks

The original form blocked both malformed email examples before routing. Repeat that check on the imported copy. Direct malformed-email IF testing, whitespace handling, leading-zero verification in both tabs and full mapping checks are still pending on the connected copy. Node replay does not test repeated submissions or simultaneous writes.

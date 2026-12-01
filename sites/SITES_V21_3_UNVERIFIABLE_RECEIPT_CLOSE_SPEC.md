# Takasan Stock Hunter Sites v1 — Version 21.3 Unverifiable Receipt Closeout

## Goal

Fix the remaining MORNING deadlock where an old pending receipt can no longer be verified because the Automations API only exposes the latest available task result.

Production facts on 2026-12-01:

- MORNING cloud_probe succeeds.
- PROMOTION cloud_probe succeeds.
- PROMOTION successfully reconciled its previous receipt and marked it DELIVERED.
- PROMOTION then completed normally with NO_UPDATE, so no external alert was expected.
- MORNING is blocked before morning_sweep because pending Site run_id 4 cannot be matched to a historical ChatGPT task result anymore.
- The user did receive that historical MORNING notification, but the current Automation history no longer exposes the old result safely enough for receipt ACK.
- Current behavior leaves MORNING permanently RECEIPT_PENDING and prevents all future morning summaries.

This is a historical-result-retention limitation. Do not weaken receipt matching and do not fabricate DELIVERED.

## 1. Add a terminal non-delivered closeout state

Add a safe terminal state for receipts that cannot ever be verified because the required historical task result is no longer available.

Preferred name:

`CLOSED_UNVERIFIABLE`

This means:

- delivery success is NOT asserted
- receipt cannot be verified from available task history
- no automatic retry/re-notification is allowed for that historical payload
- the old row no longer blocks future role sweeps
- audit evidence is retained

Do NOT map this to DELIVERED.

Do NOT map this to FAILED unless there is actual evidence of failure.

## 2. Eligibility for CLOSED_UNVERIFIABLE

Only a real registered same-role cloud task may close a pending receipt this way.

Require all:

1. role/automation_id passes Version 21.2 authorization
2. receipt is still CLAIMED / unresolved
3. claim lease expired
4. task has already attempted normal receipt reconciliation
5. Automations history available to the task does not contain a safely matchable completed result for that receipt
6. available history is not merely in-progress/truncated/transient
7. at least one legitimate later same-role scheduled run has occurred after receipt creation
8. no newer claim_token supersedes the receipt
9. no evidence exists of payload mismatch, explicit failure, or requires_user_action

If there is evidence of actual failure/mismatch, use existing failure/retry semantics instead.

## 3. Do not use absence on first opportunity

A single transient API/history lookup failure must not immediately close the receipt.

Use a small bounded confirmation rule.

Recommended:

- first real same-role run with unavailable historical result -> RECEIPT_PENDING / history_unavailable_count += 1
- second real same-role run with the same condition -> eligible for CLOSED_UNVERIFIABLE

Alternative:
- close on first later run only if the Automations API explicitly proves that only newer result history is retained and the required historical result cannot be fetched.

Prefer conservative behavior.

## 4. Production MORNING run 4

The current blocker:

- role: MORNING
- automation_id: 6b056526833881908d924c80ef961f54
- Site run_id: 4

must NOT be hardcoded as DELIVERED.

It may be transitioned to CLOSED_UNVERIFIABLE only through the production reconciliation rules above.

After closeout:
- preserve the row and audit log
- stop blocking new MORNING sweeps
- do not resend the old run 4 payload
- allow current morning summary generation to proceed

## 5. PROMOTION behavior

PROMOTION is already healthy.

Observed on 2026-12-01:
- previous PROMOTION receipt reconciled successfully
- old delivery became DELIVERED
- current sweep returned NO_UPDATE

Do not alter this flow.

PROMOTION NO_UPDATE remains healthy and silent.

## 6. Schema

If external_notification_deliveries.status is constrained, add:

`CLOSED_UNVERIFIABLE`

If no status constraint exists, still make the new status explicit in code.

Add audit metadata if needed:

- close_reason
- closed_at
- reconciliation_attempt_count

Prefer an idempotent migration.

Do not reset existing rows.

## 7. receipt_reconciliations audit

Record:

- automation_id
- role
- site run_id
- claim_token / attempt reference
- outcome = HISTORY_UNAVAILABLE / CLOSED_UNVERIFIABLE
- checked_at
- available latest task result reference when applicable
- reason text

Never store secrets.

## 8. Sweep blocking rule

Before a new sweep:

- DELIVERED -> non-blocking
- CLOSED_UNVERIFIABLE -> non-blocking
- active CLAIMED -> blocking
- RECEIPT_PENDING awaiting next legitimate check -> blocking
- FAILED/retryable -> follow existing retry rules

A closed historical receipt must never cause duplicate notification generation.

## 9. Health semantics

### CLOSED_UNVERIFIABLE

Show:

`⚠️ 過去結果を照合できずクローズ済み`

for the receipt detail/history.

But it must NOT keep the role in permanent error if:
- current automation is verified
- current/latest scheduled run succeeds
- no active unresolved receipt remains
- no actual failure exists

After a fresh successful MORNING run, role health may return to ✅正常 while retaining the archived warning in history.

## 10. Current MORNING run flow

On the next real MORNING cloud task:

1. cloud_probe
2. inspect run 4 pending receipt
3. apply bounded historical-unavailable rule
4. if eligible, close as CLOSED_UNVERIFIABLE
5. confirm no blocking receipt remains
6. run morning_sweep
7. if notify=true, output the new current morning payload normally

Do not require the historical run 4 result forever.

## 11. No user confirmation for routine closeout

This is system bookkeeping, not a destructive user action.

Do not pause the schedule and do not require a dialog once the strict closeout conditions are met.

The old payload must not be resent.

## 12. Interactive safety

Interactive sessions:
- may inspect status/health/preview
- must not close production receipts
- must not ACK
- must not claim/send

Only the real registered same-role cloud task may perform CLOSED_UNVERIFIABLE transition.

## 13. No auto-pause

Keep Version 21.2 rule:

- runtime errors do not pause MORNING or PROMOTION
- schedules remain owner-controlled

## 14. No Render

Render request count = 0.

## 15. Acceptance tests

1. PROMOTION existing DELIVERED remains unchanged
2. PROMOTION NO_UPDATE remains healthy/silent
3. old MORNING receipt with matchable result still ACKs as DELIVERED
4. old MORNING receipt with unavailable history does not become DELIVERED
5. first transient unavailable lookup remains pending
6. bounded repeated unavailable history can become CLOSED_UNVERIFIABLE
7. CLOSED_UNVERIFIABLE does not block new morning_sweep
8. old payload is not resent
9. new morning payload can be generated after closeout
10. closeout is same-role only
11. wrong automation_id rejected
12. stale/superseded claim cannot be closed by old token
13. interactive closeout rejected
14. no auto-pause
15. health can return to normal after fresh successful MORNING run
16. audit history retains the closeout reason
17. Render request count = 0
18. Site remains private / 本人限定

## 16. Save / deploy

Save as Version 21.3 or next available Site version.

Keep private / 本人限定.

Report:
- files changed
- migration
- new terminal state implementation
- bounded unavailable-history rule
- MORNING run 4 handling
- PROMOTION regression check
- health behavior
- no-auto-pause test
- Render request count
- saved/deployed version

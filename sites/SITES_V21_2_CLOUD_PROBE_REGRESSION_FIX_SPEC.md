# Takasan Stock Hunter Sites v1 — Version 21.2 Cloud Probe Regression Fix

## Goal

Fix the regression introduced after Version 21.1 where real scheduled MORNING and PROMOTION tasks are incorrectly rejected by `cloud_probe` with:

```
この操作にはリンク済みcloud taskが必要です
```

Production facts:

- The exact same Site-created Automation IDs successfully passed cloud_probe in Version 20.1.
- MORNING succeeded previously and delivered a real notification.
- PROMOTION succeeded previously and delivered a real notification.
- After Version 21.1, both scheduled tasks are rejected by the same "linked cloud task required" check before sweep/reconciliation.
- This is therefore a caller-classification regression, not a role/automation-id mismatch and not a notification-content failure.
- PROMOTION was additionally auto-paused after the failure, even though Version 20.1/21.1 requirements say runtime failures must not auto-pause schedules.

Version 21.2 must restore the proven Version 20.1 cloud authorization behavior while preserving all Version 21.1 receipt reconciliation improvements.

## 1. Restore the proven Version 20.1 authorization boundary

For these operations:

- cloud_probe
- morning_sweep
- promotion_sweep
- pending_receipts
- receipt reconciliation
- ack

restore the production authorization decision used by Version 20.1 for registered Site-created scheduled tasks.

The authoritative identity must remain:

1. role implied by the requested operation
2. explicit automation_id
3. exact lookup in external_automation_registry
4. enabled=true
5. revoked_at IS NULL
6. exact role/automation_id match
7. owner-private Site/MCP authorization context already provided by the connected Site

Do NOT require a new or stricter "linked cloud task" boolean/context signal that was added after Version 20.1 if that signal is not actually present on real scheduled task executions.

The two owner-approved production IDs are:

### MORNING
`6b056526833881908d924c80ef961f54`

### PROMOTION
`6b0565a645888190b66e0338e3b3efdf`

## 2. Diff against Version 20.1 implementation

Inspect the Version 20.1 saved implementation / prior source for:

- worker/external-mcp.js
- worker/external-notifications.js
- worker/external-state.js
- external registry authorization helpers
- any request-context / caller-type checks

Identify exactly which caller-classification checks changed in Version 21.1.

Revert only the regression in caller classification.

Do NOT roll back:

- receipt reconciliation table/migration
- late ACK
- claim-token fencing
- Version 21 health monitor
- Version 21.1 health semantics
- receipt-before-new-sweep ordering

## 3. cloud_probe semantics

cloud_probe must succeed for the registered production Automation when:

- automation_id matches its role registry row
- registry row is active
- request is authenticated through the owner-private connected Site path used successfully by Version 20.1

Do not require:
- exact task title
- browser state
- localStorage
- current-page state
- a new runtime flag that the scheduled task platform does not provide

A successful probe updates only that role's verified_at.

## 4. Preserve cross-role rejection

MORNING ID must still be rejected for PROMOTION operations.

PROMOTION ID must still be rejected for MORNING operations.

Old revoked IDs remain rejected.

The regression fix must not weaken role separation.

## 5. Preserve interactive safety without using a broken cloud-task flag

Interactive authoring sessions must still not be able to mutate production delivery state accidentally.

Use operation-level safety:

### Always safe interactively
- instructions
- status
- preview

### Mutating operations
- sweep
- pending receipt mutation
- ack
- receipt-reconcile

must still require:
- exact registered automation_id
- exact role
- owner-private authenticated Site path
- all existing claim/run/token/payload fencing

If a separate runtime signal is genuinely available and was already used successfully in Version 20.1, it may be used.

Do not require a signal that real scheduled tasks demonstrably do not receive.

Do not block legitimate scheduled tasks merely to distinguish them from authoring sessions.

## 6. Version 21.1 receipt flow remains intact

After authorization succeeds, the real scheduled task must execute:

1. cloud_probe
2. fetch its own pending receipts
3. inspect prior completed task results
4. safely ACK matching receipt(s), including late ACK after lease expiry
5. only then run normal role sweep

Preserve:
- exact payload matching
- CRLF normalization/trim
- result completed requirement
- is_failure_message=false
- requires_user_action=false
- completed_at >= receipt started_at
- stale token fencing
- no duplicate notification_event
- no retry based only on lease expiry

## 7. Production pending receipts

Do not hardcode them as DELIVERED.

They must reconcile through the normal cloud run after the regression is fixed.

Known pending targets:

### MORNING
- role: MORNING
- Site run_id: 4
- automation_id: 6b056526833881908d924c80ef961f54

### PROMOTION
- role: PROMOTION
- Site run_id: 5
- automation_id: 6b0565a645888190b66e0338e3b3efdf

## 8. Remove automatic pause behavior

Runtime failure must NEVER automatically disable/pause either schedule.

This was explicitly required in Version 20.1 and 21.1.

On any runtime failure:
- leave schedule lifecycle untouched
- return a clear error result
- do not call Automation update/pause
- do not set enabled=false

The owner controls task lifecycle.

## 9. Re-enable production PROMOTION task after deploy verification

Current state at Version 21.1 regression:
- MORNING task enabled
- PROMOTION task paused after failed cloud_probe

After Version 21.2 code is deployed and authorization tests pass:
- re-enable PROMOTION task
- keep schedule weekdays 19:00 JST
- do not create a replacement task
- keep the same automation_id

PROMOTION ID remains:
`6b0565a645888190b66e0338e3b3efdf`

## 10. Task prompts

Do not create new schedules.

Keep existing task prompts, but update version wording to Version 21.2 if desired.

Prompts must continue to provide explicit role + automation_id.

MORNING:
```
role=MORNING
automation_id=6b056526833881908d924c80ef961f54
```

PROMOTION:
```
role=PROMOTION
automation_id=6b0565a645888190b66e0338e3b3efdf
```

They must not search by title.

## 11. Health semantics

Preserve Version 21.1:

- waiting receipt before next legitimate reconciliation -> ⚠️ 結果照合待ち
- lease expiry alone -> not failure
- actual authorization failure -> ❌ error
- NO_UPDATE -> healthy
- completed matching receipt ACK -> DELIVERED

Once both old receipts reconcile and no other failure exists, overall health should return to healthy.

## 12. No migration unless truly necessary

Prefer no DB migration for Version 21.2.

The bug is expected in runtime caller classification, not schema.

Do not modify or reset:
- external_notification_deliveries
- receipt_reconciliations
- external_automation_registry
- automation_run_log
- notification_events
- promotion history
- review state

## 13. Regression tests

Add tests that reproduce the real failure.

### Real scheduled MORNING
Input:
- role MORNING
- registered MORNING automation_id
- owner-private authenticated Site request context matching the actual scheduled task environment

Expected:
- cloud_probe accepted
- pending receipt access accepted
- reconciliation allowed
- morning_sweep allowed

### Real scheduled PROMOTION
Same for PROMOTION.

### Cross-role
- MORNING ID calling promotion -> rejected
- PROMOTION ID calling morning -> rejected

### Old IDs
- old revoked IDs -> rejected

### Interactive mutation
- unauthenticated/public/non-owner mutation -> rejected
- preview/status/instructions remain safe

### Auto-pause
- runtime failure does not change task enabled state

## 14. Production acceptance

After deploy:

1. MORNING registry active
2. PROMOTION registry active
3. MORNING cloud_probe succeeds using existing task ID
4. PROMOTION cloud_probe succeeds using existing task ID
5. no "リンク済みcloud taskが必要です" for legitimate scheduled tasks
6. pending receipt reconciliation occurs before new sweep
7. late ACK still works
8. stale token fencing still works
9. no duplicate delivery
10. PROMOTION schedule re-enabled
11. MORNING remains enabled
12. schedules remain 05:30 / 19:00 JST
13. Render request count = 0
14. Site remains private / 本人限定

## 15. Important rollback boundary

Do NOT roll back Version 21.1 wholesale.

Rollback only the caller-classification / linked-cloud-task gate that regressed scheduled execution.

Keep the receipt/health improvements.

## 16. Save / deploy

Save as Version 21.2 or next available saved Site version.

Keep private / 本人限定.

Report:
- exact files changed
- exact caller-classification regression found
- what was restored from Version 20.1
- role/ID authorization tests
- cross-role rejection tests
- receipt reconcile tests
- auto-pause removal test
- PROMOTION re-enable status
- MORNING/PROMOTION enabled state
- Render request count
- saved/deployed version

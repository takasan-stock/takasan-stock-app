# Takasan Stock Hunter Sites v1 — Version 21.1 Receipt Reconcile / Claim Health Fix

## Goal

Fix the remaining bookkeeping issue where real ChatGPT task notifications were successfully generated and received, but Site DB delivery rows remained CLAIMED because ACK did not occur before the 10-minute claim lease expired.

This is a receipt reconciliation issue, not a notification-generation failure.

## Production facts

- MORNING and PROMOTION are both verified.
- MORNING real notification was received by the user.
- PROMOTION real notification was received by the user.
- Site DB still has one pending MORNING receipt and one pending PROMOTION receipt.
- Both rows are still CLAIMED with expired claim_expires_at.
- Version 21 therefore shows false ❌ health errors.

## 1. Separate lease expiry from receipt success

claim_expires_at is only the exclusivity lease for claiming/sending an event.

It must NOT invalidate a legitimately completed ChatGPT task result.

A valid completed task result may be ACKed after claim_expires_at when the claim token/run/payload still match and no newer claim superseded it.

## 2. Reconcile old receipts before new sweep claims

For every real cloud Automation run:

1. identify role and explicit automation_id
2. cloud_probe / authorization
3. fetch pending receipts for this role + automation_id
4. inspect the previous completed ChatGPT Automation result
5. match the pending receipt using:
   - automation_id exact match
   - claim_token exact match
   - run_id exact match
   - payload_text exact match after CRLF normalization + trim
   - completed result only
   - is_failure_message=false
   - requires_user_action=false
   - result completed_at >= receipt started_at
6. ACK every safely matched prior receipt
7. only then run the normal MORNING or PROMOTION sweep

The new sweep must not create a fresh claim for the same event before previous receipt reconciliation is attempted.

## 3. Late ACK after claim expiry

Allow ACK of a CLAIMED row after claim_expires_at when:

- role and automation_id match registry
- claim_token matches the current delivery attempt
- run_id matches
- payload matches
- result is completed and non-failure
- result completed_at >= started_at
- delivery is still CLAIMED
- no later attempt has replaced the claim token

If a newer attempt exists, reject the stale old ACK.

## 4. Current production receipts

The implementation must recover these through the normal matching flow on the next real same-role cloud run. Do not hardcode them as delivered.

### MORNING
automation_id:
6b056526833881908d924c80ef961f54

pending Site run_id:
4

payload begins:
🔔 昨夜以降の昇格 1件

### PROMOTION
automation_id:
6b0565a645888190b66e0338e3b3efdf

pending Site run_id:
5

payload begins:
⭐ 理想本命へ昇格

## 5. Health semantics

Update Version 21 health rules.

### Active claim
CLAIMED + claim_expires_at > now:
- ⚠️ 要確認
- 配信処理中

### Lease expired but next legitimate same-role reconciliation has not happened yet
Example: Friday notification, next schedule is Monday.

Show:
- ⚠️ 要確認
- 結果照合待ち

Do NOT show ❌ just because the 10-minute lease expired.

### Error
Show ❌ only with evidence such as:
- later same-role cloud run attempted reconciliation and failed
- receipt mismatch/rejection
- failure task result
- requires_user_action=true
- role/authorization mismatch
- repeated reconciliation failure
- delivery status FAILED

## 6. Weekend behavior

A successful Friday notification awaiting Monday reconciliation must not become a false weekend error.

Weekend state:
⚠️ 結果照合待ち

not:
❌ 期限切れclaim

## 7. Retry rules

If a later same-role real cloud run cannot find any valid completed result for an expired receipt:

- mark it retryable according to existing lease logic
- do not create a duplicate notification_event
- increment attempt_count only for a real new delivery attempt
- create a new claim_token
- old claim_token must then be fenced out

Do not retry merely because the lease expired before the next reconciliation opportunity.

## 8. Runtime instructions

Update Version 20.1 runtime instructions to explicitly state:

Before starting a new sweep, reconcile pending receipts for your own role/automation_id from previous completed ChatGPT task runs.

A safely matched receipt may be ACKed after claim_expires_at.

Lease expiry alone is not delivery failure.

Interactive authoring sessions must still NOT ACK production receipts.

## 9. Run diagnostics

Where practical, expose reconciliation result:

- RECEIPT_ACKED
- RECEIPT_PENDING
- RECEIPT_MISMATCH
- RECEIPT_RETRYABLE

Do not break existing MORNING/PROMOTION automation_run_log semantics.

## 10. Notification health UI

Per role show:

- receipt state
- pending receipt count
- oldest pending since
- next reconciliation opportunity

Human labels:

- 通知済み
- 配信処理中
- 結果照合待ち
- 照合失敗

## 11. Overall health

✅ 正常:
- both roles verified
- no failed/mismatched receipts

⚠️ 要確認:
- at least one receipt is waiting for a legitimate next reconciliation opportunity
- no failure evidence

❌ エラー:
- actual mismatch/failure or repeated unresolved reconciliation after an eligible same-role run

## 12. Preserve existing behavior

Do not change:
- MORNING automation ID
- PROMOTION automation ID
- schedules (05:30 / 19:00 weekdays JST)
- notification thresholds
- Version 19 events
- Version 20.1 role auth
- Version 21 read-only health model
- Site private audience
- Render request count = 0

Do not reset:
- external_notification_deliveries
- automation_run_log
- notification_events
- promotion history
- morning review state

## 13. Acceptance tests

1. active claim -> warning
2. expired claim before next same-role run -> warning, not error
3. weekend gap -> warning, not error
4. valid completed result after lease expiry -> ACK succeeds
5. exact payload mismatch -> ACK rejected
6. wrong automation_id -> rejected
7. wrong role -> rejected
8. stale claim_token after newer attempt -> rejected
9. MORNING production pending receipt can reconcile on next MORNING cloud run
10. PROMOTION production pending receipt can reconcile on next PROMOTION cloud run
11. reconciliation occurs before new sweep claims
12. successful ACK -> DELIVERED + delivered_at
13. no duplicate notification_event
14. no duplicate notification caused only by lease expiry
15. interactive ACK remains rejected
16. Render request count = 0

## 14. Save / deploy

Save as Version 21.1 or next available saved Site version.

Keep private / 本人限定.

Report:
- files changed
- migration yes/no
- receipt reconciliation flow
- late ACK fencing
- health rule change
- current pending receipts
- interactive ACK rejection preserved
- Render request count
- save/deploy result

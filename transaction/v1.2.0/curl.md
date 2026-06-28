# Transaction Protocol (ATP) v1.2.0 — cURL Examples

## Create transaction
```bash
curl -X POST https://workswithagents.dev/v1/transaction/create-transaction \
  -H "Content-Type: application/json" \
  -d '{
    "atp_version": "1.2.0",
    "action_id": "act-20260505-001",
    "idempotency_key": "deploy-project-dashboard-v3",
    "guarantee_level": "atp-2",
    "agent_id": "hermes-spfx-builder",
    "action": {
      "verb": "deploy",
      "target": "sharepoint-app-catalog",
      "parameters": {
        "package_path": "/build/project-dashboard.sppkg",
        "tenant": "contoso.sharepoint.com"
      }
    },
    "side_effect_class": "write",
    "reversible": true,
    "rollback": {
      "verb": "remove",
      "parameters": { "package_id": "project-dashboard" }
    }
  }'
```

## Commit
```bash
curl -X POST https://workswithagents.dev/v1/transaction/commit \
  -H "Content-Type: application/json" \
  -d '{
    "action_id": "act-20260505-001",
    "result": {
      "state": "COMPLETED",
      "stop_reason": "success",
      "completed_at": "2026-05-05T21:01:15Z"
    }
  }'
```

## Compensate (append-only — creates new event, no mutation of original)
```bash
curl -X POST https://workswithagents.dev/v1/transaction/compensate \
  -H "Content-Type: application/json" \
  -d '{
    "action_id": "act-20260505-002",
    "compensates": "act-20260505-001",
    "verb": "remove",
    "parameters": { "package_id": "project-dashboard" }
  }'
```

## Verify trail
```bash
curl https://workswithagents.dev/v1/transaction/act-20260505-001/verify
```
Response: `{ "action_id": "act-20260505-001", "verdict": "MATCH", "compensated_by": null }`

## Get status
```bash
curl https://workswithagents.dev/v1/transaction/act-20260505-001/status
```

# OpsBoard Microservices Demo - API_CONTRACT

## 命名原則
- 全部 API 使用 JSON
- 欄位命名採 camelCase
- 命名必須在 frontend / gateway / backend 一致
- 不要隨意增減欄位
- 若要修改 contract，必須先提出原因與影響

## Gateway Routes
| Route | Method | Target Service | Purpose |
|---|---|---|---|
| /api/incidents | GET | incident-service | 取得 incident list |
| /api/incidents | POST | incident-service | 建立 incident |
| /api/incidents/{id} | GET | incident-service | 取得 incident detail |
| /api/incidents/{id}/status | PATCH | incident-service | 更新 incident status |
| /api/incidents/{id}/timeline | GET | incident-service | 取得 incident timeline |
| /api/incidents/runbooks/{type} | GET | incident-service | 取得 runbook |
| /api/ops/services/health | GET | ops-service | 取得服務健康狀態 |
| /api/ops/alerts/trigger | POST | ops-service | 觸發 alert |
| /api/ops/metrics/summary | GET | ops-service | 取得簡化 metrics summary |

## incident-service
### Incident
範例欄位：
- id
- incidentKey
- title
- description
- serviceName
- severity
- status
- runbookType
- createdAt
- updatedAt

### Endpoints
#### GET /incidents
回傳 incident list。

範例 response shape：
```json
[
  {
    "id": 1,
    "incidentKey": "INC-20260619-001",
    "title": "payment-api latency spike",
    "serviceName": "payment-api",
    "severity": "P2",
    "status": "OPEN",
    "runbookType": "api-latency-spike",
    "createdAt": "2026-06-19T22:00:00Z",
    "updatedAt": "2026-06-19T22:00:00Z"
  }
]
```

#### POST /incidents
建立 incident。

範例 request：
```json
{
  "title": "payment-api latency spike",
  "description": "Triggered from ops-service alert flow",
  "serviceName": "payment-api",
  "severity": "P2",
  "status": "OPEN",
  "runbookType": "api-latency-spike"
}
```

#### GET /incidents/{id}
取得 incident detail。

#### PATCH /incidents/{id}/status
更新狀態。

範例 request：
```json
{
  "status": "INVESTIGATING",
  "message": "Engineer started investigation"
}
```

#### GET /incidents/{id}/timeline
取得 timeline。

#### GET /runbooks/{type}
取得 runbook。

## ops-service
### ServiceHealth
範例欄位：
- serviceName
- currentStatus
- latencyMs
- errorRate
- lastCheckedAt

### Endpoints
#### GET /services/health
回傳 3 個 monitored services 的健康狀態。

範例 response shape：
```json
[
  {
    "serviceName": "payment-api",
    "currentStatus": "DEGRADED",
    "latencyMs": 820,
    "errorRate": 0.08,
    "lastCheckedAt": "2026-06-19T22:00:00Z"
  }
]
```

#### POST /alerts/trigger
手動觸發 alert，ops-service 需呼叫 incident-service 建立 incident。

範例 request：
```json
{
  "serviceName": "payment-api",
  "severity": "P2",
  "title": "payment-api latency spike",
  "description": "Manual trigger from dashboard",
  "runbookType": "api-latency-spike"
}
```

範例 response shape：
```json
{
  "success": true,
  "message": "Alert processed and incident created",
  "incidentId": 12,
  "incidentKey": "INC-20260619-012"
}
```

#### GET /metrics/summary
回傳簡化 metrics summary。

範例 response shape：
```json
{
  "openIncidentCount": 3,
  "degradedServiceCount": 1,
  "downServiceCount": 0
}
```

## 狀態值
### severity
- P1
- P2
- P3

### incident status
- OPEN
- INVESTIGATING
- MITIGATED
- RESOLVED

### service status
- UP
- DEGRADED
- DOWN

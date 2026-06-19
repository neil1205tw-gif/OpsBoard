# OpsBoard Microservices Demo - API_CONTRACT

## 命名原則
- 全部 API 使用 JSON
- 欄位命名採 camelCase
- 命名必須在 frontend / gateway / backend 一致
- 不要隨意增減欄位
- 若要修改 contract，必須先提出原因與影響

## Gateway Routes
gateway 對外路徑（public path）與 backend 內部實際路徑（internal path）不一定相同，下表為明確 mapping，避免 builder 各自解讀造成命名漂移。

| Gateway Path (Public) | Method | Target Service | Backend Internal Path | Purpose |
|---|---|---|---|---|
| /api/incidents | GET | incident-service | /incidents | 取得 incident list |
| /api/incidents | POST | incident-service | /incidents | 建立 incident |
| /api/incidents/{id} | GET | incident-service | /incidents/{id} | 取得 incident detail |
| /api/incidents/{id}/status | PATCH | incident-service | /incidents/{id}/status | 更新 incident status |
| /api/incidents/{id}/timeline | GET | incident-service | /incidents/{id}/timeline | 取得 incident timeline |
| /api/incidents/runbooks/{type} | GET | incident-service | /runbooks/{type} | 取得 runbook（注意：backend 路徑**不含** `/incidents` 前綴） |
| /api/ops/services/health | GET | ops-service | /services/health | 取得服務健康狀態 |
| /api/ops/alerts/trigger | POST | ops-service | /alerts/trigger | 觸發 alert |
| /api/ops/metrics/summary | GET | ops-service | /metrics/summary | 取得簡化 metrics summary |

gateway 不可新增、改名或改 method，只能依照上表做 path 轉換與轉送。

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

### Timeline 寫入規則
- `POST /incidents` 建立成功時，自動寫入一筆初始 timeline entry（`status` = 建立時帶入的 `status`，`message` = `"Incident created"`）。
- `PATCH /incidents/{id}/status` 每次成功更新時，寫入一筆新的 timeline entry（`status` = 新狀態，`message` = request 帶入的 `message`）。
- timeline 為 append-only，不可修改或刪除既有 entry。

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

### Alert Cooldown 規則
- Redis Key 格式：`alert-cooldown:{serviceName}:{severity}:{runbookType}`
- TTL：60 秒
- 未命中 cooldown：正常呼叫 incident-service 建立 incident，並設定 cooldown key（TTL 60 秒）。
- 命中 cooldown（key 仍存在）：**不**呼叫 incident-service，**不**建立新 incident，直接回傳：
```json
{
  "success": false,
  "message": "Alert already in cooldown for this service",
  "incidentId": null,
  "incidentKey": null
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

## Contract 變更說明（2026-06-20，依 Codex review 修正）
以下為 Round 1 規劃審查後新增的**澄清性**內容，皆為填補未定義行為，不更動既有 happy path 欄位、method 或路徑：
- 新增 Gateway Path 對 Backend Internal Path 的明確 mapping（原因：runbook 路徑前後端不同，容易被 builder 各自猜測）。
- 新增 Timeline 寫入規則（原因：spec 只說「寫入 audit timeline」，未定義何時寫入，可能導致 demo 流程最後缺資料）。
- 新增 Alert Cooldown 規則，並使 `POST /alerts/trigger` 在 cooldown 命中時，`incidentId` / `incidentKey` 可為 `null`（原因：原 contract 只示範成功案例，未定義 cooldown 命中時的回應；影響範圍僅限 cooldown 命中的失敗分支，不影響既有成功 response 範例）。

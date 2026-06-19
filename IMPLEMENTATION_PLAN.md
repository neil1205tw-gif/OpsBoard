# OpsBoard Microservices Demo - IMPLEMENTATION PLAN

> 本文件為 Round 1 規劃的正式存檔版本，已依 Codex review（2026-06-20）修正。
> 唯一真相來源仍是 `PROJECT_SPEC.md` / `API_CONTRACT.md` / `AGENT_RULES.md`，本文件不取代它們，只記錄 phase 順序與執行細節，供 builder/handoff 使用。

## Codex Review Verdict
可進入實作但需修正。已套用全部「建議修正清單」與「Blocker」要求，詳見下方 Changelog。

## 1. 最終架構摘要（不變）
```
[Browser]
   |
[frontend-dashboard]  (React + Vite + TS)
   |  (僅透過 gateway，僅用 VITE_API_BASE_URL)
[api-gateway]  (Spring Boot, 路由轉送 + CORS)
   |                       |
[incident-service]   [ops-service]
   |  MySQL                | Redis
   |<--------- HTTP -------|  (ops 內部直接呼叫 incident-service 建立事故)
```

## 2. Endpoint Table
完整路由與 backend 內部路徑 mapping 已寫入 `API_CONTRACT.md` 的 Gateway Routes 表，本文件不重複維護，避免兩份文件漂移。Builder 與 Reviewer 一律以 `API_CONTRACT.md` 為準。

## 3. Folder Structure（不變）
```
OpsBoard/
├── PROJECT_SPEC.md
├── API_CONTRACT.md
├── AGENT_RULES.md
├── IMPLEMENTATION_PLAN.md
├── README.md
├── docker-compose.yml
├── docs/
│   ├── architecture.md
│   ├── runbook.md
│   ├── deployment.md
│   ├── demo-script.md
│   └── api-overview.md
├── incident-service/
├── ops-service/
├── api-gateway/
└── frontend-dashboard/
```

## 4. Environment Variables（不變，新增前端限制已寫入 PROJECT_SPEC.md）
- incident-service：`SERVER_PORT=8081`、`DB_HOST`、`DB_PORT=3306`、`DB_NAME=opsboard_incidents`、`DB_USER`、`DB_PASSWORD`
- ops-service：`SERVER_PORT=8082`、`REDIS_HOST`、`REDIS_PORT=6379`、`INCIDENT_SERVICE_URL=http://incident-service:8081`
- api-gateway：`SERVER_PORT=8080`、`INCIDENT_SERVICE_URL=http://incident-service:8081`、`OPS_SERVICE_URL=http://ops-service:8082`、`ALLOWED_ORIGIN=http://localhost:5173`
- frontend-dashboard：`VITE_API_BASE_URL=http://localhost:8080/api`（**唯一**允許的後端位址來源，禁止額外寫死或新增其他服務網址）

## 5. Data Model Summary（不變，timeline 行為已寫入 API_CONTRACT.md）
- Incident / IncidentTimelineEntry / Runbook（incident-service, MySQL）
- ServiceHealth（ops-service, in-memory/fake）
- Redis 唯一用途：alert cooldown（key 格式與 TTL 已定義於 `API_CONTRACT.md`）

## 6. 分階段實作計畫（已依 review 調整順序）

原順序（incident → ops → frontend → gateway → docker）因「frontend 在 gateway 之前」與「docker-compose 太晚整合」被列為風險，調整為：

| Phase | 內容 | 驗收標準 |
|---|---|---|
| Phase 1 | **incident-service** 完整實作：create/list/detail/status update、timeline 自動寫入（建立 + 每次狀態更新）、runbook seed 資料 | curl 可完成全部 incident-service endpoint；timeline 在建立後立即有 1 筆 entry |
| Phase 2 | **api-gateway skeleton** + **docker-compose skeleton**：先轉送 incident-service 全部路由 + CORS；docker-compose 先掛 incident-service + MySQL + gateway 三個容器 | 透過 gateway 呼叫 incident-service 全部 endpoint 成功；`docker-compose up` 三容器可互通 |
| Phase 3 | **ops-service** 完整實作：health（fake）、metrics summary、alert trigger（含 Redis cooldown 規則）、呼叫 incident-service 建立 incident；gateway 補上 ops-service 路由；docker-compose 加入 ops-service + Redis | `POST /api/ops/alerts/trigger` 經 gateway 可成功建立 incident，回傳 incidentId/incidentKey；cooldown 內重複觸發回傳 success:false 且不建立新 incident |
| Phase 4 | **frontend-dashboard**：health cards、incident list/detail、trigger 按鈕、status 更新、runbook 顯示；全部呼叫只走 `VITE_API_BASE_URL`；docker-compose 加入 frontend 容器 | 主 demo flow 在瀏覽器上端到端跑通，且 network tab 確認所有請求只打 gateway port |
| Phase 5 | docker-compose 收尾（健康檢查、啟動順序）、docs（README / architecture / runbook / deployment / demo-script / api-overview） | `docker-compose up` 一鍵啟動四服務；文件可支撐面試 5 分鐘說明 |

調整理由：gateway 提早到 Phase 2 並只做路由骨架（不新增功能），讓 incident-service 一完成就能立刻被「只走 gateway」的方式驗證，降低 frontend 階段違反「只能透過 gateway」規則的風險；docker-compose 改為隨 Phase 逐步掛載服務，避免 Phase 5 才第一次整合失敗。

## 7. 風險與取捨（不變，cooldown/timeline 細節已落實為 contract）
- Redis 僅做 alert cooldown，不做快取分層。
- ops-service 的 health/metrics 為 fake 資料，不做真實監控整合。
- incident-service ↔ ops-service 為直接同步 HTTP 呼叫，無 retry/queue；失敗直接回傳錯誤。
- 無 auth，僅限本地/demo 用途。
- gateway 僅做最基本 path-based 轉送 + CORS。

## 8. Blockers（必須滿足，否則不算完成）
1. frontend 必須只透過 gateway（僅用 `VITE_API_BASE_URL`），不可直連 incident-service / ops-service。
2. 9 條 API route 必須完全遵守 `API_CONTRACT.md`（含本次新增的 backend internal path mapping），任何新增、改名、改 method 都是 blocker。
3. `POST /api/ops/alerts/trigger` 必須能 end-to-end 建立 incident 並回傳 `incidentId`、`incidentKey`。

## 9. 可延後（除非人類明確要求，否則不做）
incident filter、進階統計、correlation id、actuator health、seed demo incidents、frontend polling、charts、WebSocket、auth、tracing、CI/CD、Terraform、Kubernetes。

## Changelog
### 2026-06-20 — Codex Review 修正
- Phase 順序調整：api-gateway skeleton 與 docker-compose skeleton 提前至 Phase 2（原為 Phase 4 / 5）。
- `API_CONTRACT.md` 新增 Gateway Path ↔ Backend Internal Path 對照表（修正 runbook 路徑潛在誤解）。
- `API_CONTRACT.md` 新增 Timeline 寫入規則（建立時自動寫入初始 entry，狀態更新時寫入新 entry）。
- `API_CONTRACT.md` 新增 Alert Cooldown 規則（Redis key 格式、TTL、命中時的 response 行為）。
- `PROJECT_SPEC.md` 新增前端環境變數限制（僅可用 `VITE_API_BASE_URL`）。
- 以上皆為澄清性修正，不新增 scope、不引入禁止項目，不影響既有 happy path 範例。

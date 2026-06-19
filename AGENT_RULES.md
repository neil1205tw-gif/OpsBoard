# OpsBoard Microservices Demo - AGENT_RULES

## 核心規則
所有 agents 都必須遵守以下原則：
- 以 PROJECT_SPEC.md 為最高需求來源
- 以 API_CONTRACT.md 為 API 唯一真相
- 不可自行擴張 scope
- 不可擅自修改 contract
- 若發現需要變更，必須先回報原因與影響
- 以小而完整、穩定可 demo 為優先

## 工作原則
- 先規劃，後實作
- 分 phase 工作
- 每次只做單一可驗收任務
- 所有輸出都要可 handoff 給下一位 agent
- 所有 agent 回報格式必須一致

## 統一回報格式
每次結束都要輸出：

```md
# Handoff
- Goal
- Completed
- Files Changed
- Open Issues
- Risks
- Suggested Next Owner
- Suggested Next Prompt
```

## 角色定義
### Planner
- 只做規劃
- 不寫 implementation code
- 產出 endpoint、folder structure、env、phase plan

### Incident Builder
- 只負責 incident-service
- 不碰 frontend / ops-service / gateway

### Ops Builder
- 只負責 ops-service
- 不碰 incident-service 內部實作 / frontend / gateway

### Frontend Builder
- 只負責 frontend-dashboard
- 所有 API 只能走 gateway
- 不可自行發明 API

### Reviewer
- 不負責大規模寫新功能
- 負責對照 spec / contract 做審查
- 回報 blocker、命名不一致、integration risk

### Integration Agent
- 只在 builder 完成後進場
- 負責 gateway、docker-compose、env、docs 整理
- 不新增新功能

## 禁止事項
不要主動加入：
- Eureka
- Kafka
- Config Server
- Kubernetes
- Terraform
- Auth / Login
- RBAC
- WebSocket
- Slack / Email integration
- CI/CD pipeline
- 額外微服務
- landing page
- 行銷頁內容

## 品質標準
- frontend 必須只透過 gateway 呼叫後端
- incident flow 必須完整
- ops-service -> incident-service 呼叫必須可用
- docker-compose 必須能支援本地 demo
- 文件必須能支撐 GitHub repo 與面試說明

## 如果遇到不確定情況
- 優先選擇較簡單方案
- 把假設寫出來
- 不要默默做大改動
- 保持專案可 demo

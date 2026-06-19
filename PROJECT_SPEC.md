# OpsBoard Microservices Demo - PROJECT_SPEC

## 專案定位
這是一個為「Java / Spring Boot 後端工程師職缺」準備的微服務作品集專案。

此專案必須展示以下能力：
- Java 17
- Spring Boot 3
- 微服務架構
- API Gateway
- MySQL
- Redis
- Docker Compose
- AWS EC2 部署準備能力
- production issue / incident handling 流程
- 技術文件與 runbook 撰寫能力
- 簡單 React dashboard 前端

## 專案名稱
OpsBoard Microservices Demo

## 核心目標
建立一個小型但真實、可展示、可部署、可在面試中 3 到 5 分鐘內說清楚的微服務系統。

這不是完整企業平台。
這不是教學式大而全系統。
這不是消費型產品。
這不是行銷網站。

## 專案形態
這是一個「內部維運操作台」類型的系統，模擬 production incident 管理與 service health 監控。

## 固定系統組成
整個系統只能包含以下 4 個應用：
1. frontend-dashboard
2. api-gateway
3. incident-service
4. ops-service

除非人類明確批准，不可新增其他服務。

## 產品故事
主 demo 流程如下：
1. 使用者打開 dashboard
2. 看到 3 個 monitored services 的健康狀態
3. 對某個 degraded service 按下 Trigger Alert
4. ops-service 建立 alert 流程，並呼叫 incident-service 建立 incident
5. dashboard 顯示新的 incident
6. 使用者打開 incident detail
7. 使用者將 incident 狀態從 OPEN 更新到 INVESTIGATING / MITIGATED / RESOLVED
8. timeline 自動記錄每次狀態變更
9. 使用者可以查看對應 runbook

這條主流程必須 end-to-end 可穩定執行。

## 技術限制
### 後端
- Java 17
- Spring Boot 3
- 分層結構：controller / service / repository / dto
- 實用型 validation 與 exception handling
- JSON API contract 要穩定
- 使用環境變數配置
- 不要過度抽象化

### 前端
- React + Vite
- 優先 TypeScript
- 風格像內部 admin / ops tool
- 所有 API 都只能透過 gateway 呼叫
- 前端只能透過單一環境變數 `VITE_API_BASE_URL` 指向 gateway base URL，不可寫死或新增 incident-service / ops-service 的網址
- 不要做 landing page / 行銷頁 / 登入頁

### 基礎設施
- 每個 app 要有 Dockerfile
- root 要有 docker-compose.yml
- services 之間用 container service name 溝通
- incident-service 使用 MySQL
- ops-service 使用 Redis，至少要有一個實際用途，例如 cache 或 alert cooldown
- 要適合 AWS EC2 部署

## 明確禁止項目
不要主動加入以下內容：
- Eureka
- Kafka
- Config Server
- Kubernetes
- Terraform
- Authentication / Login
- RBAC
- WebSocket
- Slack / Email 整合
- 分散式 tracing 全套
- CI/CD pipeline
- 額外微服務
- 花俏動畫
- 作品集 landing page
- 行銷型首頁區塊

## P0 功能範圍
### frontend-dashboard
- dashboard 首頁
- service health cards
- incident list
- incident detail
- runbook 顯示區
- trigger alert 按鈕
- update incident status 操作

### api-gateway
- /api/incidents/** 轉送到 incident-service
- /api/ops/** 轉送到 ops-service
- CORS 設定

### incident-service
- create incident
- list incidents
- incident detail
- update incident status
- 寫入 audit timeline
- runbook 查詢
- seed runbook 資料

### ops-service
- services health API
- fake metrics summary API
- trigger alert API
- 呼叫 incident-service 建立 incident
- 使用 Redis 做一個實際用途

### infra
- 全部服務 Docker 化
- docker-compose 本地啟動
- env-based config

### 文件
- README.md
- docs/architecture.md
- docs/runbook.md
- docs/deployment.md
- docs/demo-script.md
- docs/api-overview.md

## P1 功能
只有在 P0 穩定完成後才可考慮：
- incident filter
- dashboard summary counters
- correlation id
- actuator health
- seed demo incidents
- frontend polling

## P2 功能
除非人類明確要求，否則不要做：
- auth
- charts
- websocket realtime
- service discovery
- distributed tracing stack
- CI/CD
- Terraform
- Kubernetes

## 成功標準
此專案只有在以下條件成立時才算成功：
1. docker-compose 可以在本地啟動
2. 核心 demo flow 可 end-to-end 跑通
3. repo 看起來專業
4. 架構可快速理解
5. 文件完整
6. 明確對應後端工程師職缺能力
7. 可在面試中 5 分鐘內說清楚

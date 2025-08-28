# 事件中心平台 系統規格書

---

## 目錄

- [1. 系統願景與目標](#1-系統願景與目標-vision--goals)
- [2. 核心領域模型](#2-核心領域模型-core-domain-model)
- [3. 總體架構圖](#3-總體架構圖-high-level-architecture-diagram)
- [4. 系統核心組件詳解](#4-系統核心組件詳解-core-components)
  - [4.1 表現層](#41-表現層-presentation-layer)
  - [4.2 應用層](#42-應用層-application-layer)
    - [4.2.1 降噪層](#421-降噪層-noise-reduction-layer)
    - [4.2.2 策略路由引擎](#422-策略路由引擎-policy-routing-engine)
    - [4.2.3 事件處理核心](#423-事件處理核心-core-processing-logic)
  - [4.3 領域層](#43-領域層-domain-layer)
    - [4.3.1 領域服務](#431-領域服務-domain-services)
    - [4.3.2 領域事件](#432-領域事件-domain-events)
  - [4.4 基礎設施層](#44-基礎設施層-infrastructure-layer)
    - [4.4.1 倉儲實現](#441-倉儲實現-repository-implementations)
    - [4.4.2 外部服務適配器](#442-外部服務適配器-external-service-adapters)
- [5. 非同步/週邊服務](#5-非同步週邊服務-asynchronous--peripheral-services)
  - [5.1 排程器](#51-排程器-scheduler)
  - [5.2 通知服務](#52-通知服務-notification-service)
  - [5.3 分析投影服務](#53-分析投影服務-analytics-projector)
  - [5.4 關聯引擎](#54-關聯引擎-correlation-engine)
- [6. 數據儲存](#6-數據儲存-data-stores)
- [7. 典型時序流程](#7-典型時序流程-typical-sequence-flows)
  - [7.1 入口、降噪與路由](#71-入口降噪與路由毫秒級)
  - [7.2 重複事件去重](#72-重複事件去重)
  - [7.3 關聯分析流程](#73-關聯分析流程)
  - [7.4 事件生命週期：確認與結案](#74-事件生命週期確認與結案)

---

## 1. 系統願景與目標 (Vision & Goals)

本事件中心旨在成為一個智慧化、自動化且具備高度擴展性的統一事件決策平台。它不僅僅是一個被動的告警接收與通知工具，更是一個能夠理解事件上下文、進行智慧降噪、動態決策並串連複雜回應流程的「系統大腦」。

核心目標 (Core Goals):

- 集中化 (Centralization)：為組織內所有異構的監控系統（IT & OT）提供一個單一的、權威的事件匯集與管理入口。
- 智慧化 (Intelligence)：透過策略路由、事件關聯、拓撲分析等機制，從海量的原始告警中提煉出真正需要關注的核心問題，大幅提升信噪比。
- 自動化 (Automation)：將手動的、重複性的事件回應流程（如通知、升級、觸發修復腳本）轉化為可配置的、自動執行的策略 (Policy)。
- 平台化 (Platformization)：提供一個穩固、可靠、與業務無關的核心引擎（「積木」），賦能其他團隊在此基礎上，注入其特定領域的知識（如拓撲），構建符合其業務需求的客製化事件管理應用。

---

## 2. 核心領域模型 (Core Domain Model)

為建立團隊間的通用語言 (Ubiquitous Language)，我們定義以下核心領域物件。這些物件的命名和定義將貫穿整個系統的程式碼、API 和文件。

- Incident (事件)
  - 定義：一個需要被追蹤、管理並最終解決的業務事件聚合根 (Aggregate Root)。它代表一個「待處理的問題」，而非一次性的告警。
  - 特性：
    - 有狀態 (Stateful)：擁有明確的生命週期（Open, Acknowledged, Closed 等）。
    - 可演進 (Evolvable)：其狀態和上下文會隨著新的 RawEvent 進入或人工操作而改變。
    - 上下文聚合：聚合了與該問題相關的所有資訊，包括完整的處理歷史 (history)、應用的處理策略快照 (appliedPolicy) 以及豐富的拓撲屬性 (topologyAttributes)。

- RawEvent (原始事件)
  - 定義：由外部服務傳送、不可變 (Immutable) 的原始事件記錄，是一個客觀的事實 (Fact)。
  - 特性：
    - 原子性：代表一次獨立的外部觸發。
    - 結構化：其數據體被明確劃分為：
      - metadata：描述事件上下文的結構化數據（是什麼、在哪裡、嚴重性如何）。所有用於查詢、路由、降噪的欄位都在此處。
      - payload：儲存完整、未經處理的原始數據，用於深度分析與審計。

- Policy (策略)
  - 定義：一套完整、版本化、可執行的處理流程藍圖。回答「一個 Incident 應該如何被處理？」
  - 特性：
    - 組合式 (Composable)：Policy 本身不包含具體規則，而是由一個或多個 PolicyFragment 引用組合而成。
    - 版本化與不可變：Policy 有版本，舊版本不可修改，確保流程穩定性。

- PolicyFragment (策略片段)
  - 定義：構成 Policy 的最小規則單元，可複用的「積木」。
  - 特性：
    - 意圖封裝：Fragment 定義與其他 Fragment 組合時的合併行為（append 或 replace），確保行為可預測。
    - 原子性：專注於一小塊相關規則（例如，一組通知渠道或一個升級步驟）。

- Topology (拓撲)
  - 定義：獨立、有邊界的拓撲圖譜實例，可選用於增強事件上下文的「知識庫」。
  - 特性：
    - 多實例：系統可同時管理多個拓撲實例（如 topo-it-infra、topo-ot-facility）。
    - 聯邦式：不同拓撲實例之間可透過「邊界鏈接」建立可選、鬆散的關聯。

---

## 3. 總體架構圖 (High-Level Architecture Diagram)

本圖展示系統的核心組件及其相互關係。

```mermaid
graph TD
    subgraph "外部世界 (Clients & Systems)"
        A[外部服務/設備] 
        U[使用者/二次開發UI] 
        TS[外部拓撲源]
    end
    
    subgraph "事件中心平台 (Event Center Platform)"
        B[表現層: NATS & API Gateway]
        
        subgraph "應用層 (Application Layer)"
            C1[降噪層<br/>靜默/去重檢查]
            C2[策略路由引擎]
            C3[事件處理核心<br/>狀態機/Policy執行]
        end
        
        T[拓撲服務 Topology Service]
        S[排程器 Scheduler]
        N[NATS JetStream]
        
        DB[(MongoDB - 主數據庫)]
        T_DB[(MongoDB - 拓撲庫)]
        
        subgraph "非同步/週邊服務"
            CE[關聯引擎 Correlation Engine]
            NF[通知服務 Notification Service]
            WF[工作流執行器 Workflow Executor]
            AP[分析投影服務 Analytics Projector]
        end
        
        AP_DB[(MongoDB - 分析數據庫)]
    end
    
    %% 外部連線
    A -->|"RawEvent (via NATS/API)"| B
    U -->|"操作 (via API)"| B
    TS -->|"推送拓撲數據"| T
    
    %% 核心服務流程
    B --> C1
    C1 --> C2
    C2 --> C3
    
    %% 數據庫連線
    C3 -->|"讀寫"| DB
    T -->|"讀寫"| T_DB
    
    %% 服務間連線
    T -->|"提供拓撲查詢"| C2
    C3 -->|"註冊/取消任務"| S
    C3 -->|"發佈領域事件"| N
    S -->|"到期觸發"| C3
    
    %% 非同步服務
    CE -->|"訂閱事件 & 呼叫API"| C3
    CE -->|"查詢"| T
    NF -->|"訂閱"| N
    WF -->|"訂閱"| N
    AP -->|"訂閱"| N
    AP -->|"寫入"| AP_DB
    
    %% 用戶查詢
    U -->|"報表查詢"| AP
    U -->|"詳情/操作"| C3
```

---

## 4. 系統核心組件詳解 (Core Components) (強化版)

本章節深入闡述構成核心服務 (Core Service) 的內部邏輯模組，並遵循領域驅動設計 (DDD) 的分層架構（表現層、應用層、領域層、基礎建設層）進行組織。

### 4.1 表現層 (Presentation Layer)

- **組件**: NATS & API Gateway
- **核心目標**: 提供一個統一、可靠、安全的事件接收入口，並將外部請求路由到核心服務的應用層。
- **架構定位**: 系統最前端，是所有外部流量（包括 RawEvent 和使用者操作）的第一個接觸點。
- **工作方式**:
  - **多協議支援**: 同時提供 NATS 主題（用於高效能、異步的服務間通訊）與 RESTful API（用於與 UI 或不支援 NATS 的外部系統進行同步通訊）。
  - **前置處理**: 負責處理 SSL/TLS 卸載、基礎的請求驗證、速率限制 (Rate Limiting) 與認證 (Authentication)。
  - **請求路由**: 將驗證通過的請求轉發給後端的應用層服務。
- **關鍵職責**:
  - **流量管控**: 保護後端服務免受流量衝擊與惡意請求。
  - **協議轉換**: 為後端服務提供一個統一的內部通訊協議，無論外部請求來自 NATS 或 HTTP。

### 4.2 應用層 (Application Layer)

應用層負責編排領域物件和基礎建設服務，以完成特定的業務使用案例 (Use Cases)。它是系統的「心臟」與「大腦」，負責所有即時、同步的事件處理邏輯。

#### 4.2.1 降噪層 (Noise Reduction Layer)
- **組件**: 靜默檢查 (Silence Check) 與 去重引擎 (Deduplication Engine)
- **核心目標**: 在事件進入核心處理流程之前，進行第一層過濾與降噪。
- **架構定位**: 應用層內部同步處理鏈的第一站。
- **工作方式**:
  - **靜默檢查**: 接收到 RawEvent 後，首先查詢 silence_rules，檢查是否匹配任何有效靜默規則（包含基於元數據與拓撲）。若匹配，事件將以 Silenced 狀態建立 Incident，並終止後續處理。
  - **去重引擎**: 若未靜默，根據去重規則生成去重指紋，查詢 NATS KV 高速快取。若命中，則將事件聚合到已存在的父 Incident，並終止後續處理。
- **關鍵職責**:
  - **源頭降噪**: 阻止已知、重複的噪音進入告警流程。
  - **效能保障**: 需在極低延遲（毫秒級）下完成檢查。
- **強化設計**:
  - **快取安全上限**: 去重引擎使用的 NATS KV bucket 應設置一個全局的 TTL (Max Age)，例如 24 小時。此 TTL 作為所有去重規則中 windowInSeconds 的安全上限，能有效防止因規則配置錯誤（例如設置了一個極長的時間視窗）而導致快取鍵 (key) 永不過期，從而避免了資源洩露和潛在的邏輯錯誤。

#### 4.2.2 策略路由引擎 (Policy Routing Engine)
- **核心目標**: 為每一個需要處理的 RawEvent 動態選擇最合適的處理流程 (Policy)。
- **架構定位**: 降噪層之後的同步決策模組。
- **工作方式**:
  - **情境增強**: 獲取當前時間、節假日等上下文資訊。
  - **規則匹配**: 根據 RawEvent 的 metadata 與情境資訊，依序匹配 policy_routing_rules 的規則。
  - **決策輸出**: 輸出確定的 policyId；若無規則匹配，則輸出預設 policyId。
- **關鍵職責**:
  - **集中化決策**: 將處理邏輯的選擇權從客戶端回收至平台。
  - **情境感知**: 實現基於時間、嚴重性、事件類型等多維度的智慧路由。

#### 4.2.3 事件處理核心 (Core Processing Logic)
- **組件**: 狀態機 (State Machine) 與 策略引擎 (Policy Engine)
- **核心目標**: 管理 Incident 生命週期，並根據 Policy 執行相應自動化動作。
- **架構定位**: 應用層的最終執行單元。
- **工作方式**:
  - **Incident 管理**: 根據傳入的 RawEvent 或 API 操作，建立或更新 Incident 聚合根。
  - **策略解析**: 接收路由引擎決定的 policyId，載入對應的 Policy 與 PolicyFragment，於記憶體中合併成一份完整的策略快照 (PolicySnapshot)。
  - **狀態機**: 依據操作（Acknowledge、Resolve 等）或系統事件（Reopen 等），按照預定義的狀態機轉換 Incident 狀態。
  - **動作觸發**: 依據 PolicySnapshot 中為當前狀態定義的規則，觸發相應動作。
- **關鍵職責**:
  - **狀態管理**: 保證 Incident 生命週期的完整性與邏輯一致性。
  - **流程執行**: 將策略定義轉化為具體系統行為。
- **強化設計**:
  - **保證處理流程的不可變性**: 策略解析並合併生成的 PolicySnapshot，會被**「烙印」並永久儲存在 Incident 文件中**。這樣做的核心目的是為了保證 Incident 處理流程的不可變性 (Immutability)。即使後續 Policy 或 Fragment 的定義發生了變更，歷史 Incident 的行為也絕不會受到影響，因為它只遵循其建立之初就被固化的 PolicySnapshot。這個「不可變性」是保證系統行為可預測性和審計準確性的核心價值。

### 4.3 領域層 (Domain Layer)

領域層包含核心業務邏輯和領域服務，獨立於技術實現細節。

#### 4.3.1 領域服務 (Domain Services)
- **事件關聯服務 (Event Correlation Service)**: 負責分析事件之間的業務關聯性
- **策略評估服務 (Policy Evaluation Service)**: 負責策略規則的業務邏輯評估
- **拓撲分析服務 (Topology Analysis Service)**: 負責拓撲關係的業務邏輯分析

#### 4.3.2 領域事件 (Domain Events)
- `IncidentCreated`: 事件創建時發佈
- `IncidentStateChanged`: 事件狀態變更時發佈
- `IncidentCorrelated`: 事件關聯時發佈
- `PolicyApplied`: 策略應用時發佈

### 4.4 基礎設施層 (Infrastructure Layer)

基礎設施層提供技術實現，支撐上層業務邏輯。

#### 4.4.1 倉儲實現 (Repository Implementations)
- **IncidentRepository**: 事件聚合根的持久化
- **PolicyRepository**: 策略的持久化和版本管理
- **TopologyRepository**: 拓撲數據的持久化

#### 4.4.2 外部服務適配器 (External Service Adapters)
- **NotificationAdapter**: 通知服務的技術實現
- **SchedulerAdapter**: 排程服務的技術實現
- **TopologyAdapter**: 拓撲服務的技術實現

---

## 5. 非同步/週邊服務 (Asynchronous / Peripheral Services)

這些服務與核心流程解耦，用於處理耗時、可延遲或需要與第三方深度整合的任務。

### 5.1 排程器 (Scheduler)
- 核心目標：為 Incident 提供可靠、持久化的計時與延時觸發能力。
- 架構定位：獨立、高可用後台服務。
- 工作方式：
  1. Core 服務透過 NATS KV 或 API 註冊計時任務（如「30 分鐘後若 INC-123 仍為 Open 則觸發升級」）。
  2. Scheduler 使用 NATS KV 的時間分桶 (Time-Bucketing) 機制管理大量計時任務。
  3. 任務到期時，Scheduler 發佈觸發事件或呼叫 Core API，通知其執行相應動作（如升級）。
- 關鍵職責：
  - 時間驅動流程：實現事件自動升級與自動關閉。
  - 可靠性：保障服務重啟或擴展時計時任務不遺失。

### 5.2 通知服務 (Notification Service)
- 核心目標：將抽象的通知請求轉化為具體渠道（Email、SMS、Slack、Webhook）的訊息傳送。
- 架構定位：專門處理所有對外通知的獨立微服務。
- 工作方式：
  1. 訂閱 NATS 上的 notification.requested 等領域事件。
  2. 事件內容包含目標渠道、接收人與訊息模板等資訊。
  3. 服務內部維護各第三方通知供應商連接與 API 金鑰。
  4. 負責模板渲染、訊息傳送、失敗重試與狀態回調。
- 關鍵職責：
  - 外部整合：將第三方通知系統的複雜性從 Core 中剝離。
  - 高吞吐與可靠傳送。

### 5.3 分析投影服務 (Analytics Projector)
- 核心目標：建立與維護為高效能分析查詢最佳化的讀模型 (Read Model)。
- 架構定位：CQRS 架構中的寫入端，負責數據非規範化與投影。
- 工作方式：
  1. 同時訂閱 incident.events 與 topology.events。
  2. 收到 Incident 建立或變更事件時，將其寫入 analytics_incidents collection。
  3. 收到拓撲變更事件時，僅更新 analytics_incidents 中相關 Incident 的拓撲屬性，確保讀模型拓撲資訊永遠最新。
- 關鍵職責：
  - CQRS 實現：負責寫模型到讀模型的同步。
  - 數據豐富化：確保讀模型數據預先關聯與聚合，便於查詢。

### 5.4 關聯引擎 (Correlation Engine)
- 核心目標：自動分析 Incident 之間的關係，進行智慧降噪與輔助根因分析。
- 架構定位：非同步 AIOps 分析服務。
- 工作方式：
  1. 訂閱 incident.events.created。
  2. 在時間視窗內，結合拓撲服務提供的依賴關係圖，分析 Incident 模式。
  3. 當發現關聯（如因果或時間聚合）時，透過 API 更新相關 Incident 的狀態與關聯字段。
- 關鍵職責：
  - 告警風暴處理。
  - 根因推斷。

---

## 6. 數據儲存 (Data Stores)

- 主數據庫 (MongoDB - Primary)：儲存 incidents、policies、silence_rules 等核心操作型數據，是系統的寫模型與審計級真實來源。
- 拓撲庫 (MongoDB - Topology)：儲存由外部源推送的、統一的、多域拓撲模型。
- 分析數據庫 (MongoDB - Analytics)：儲存由 Analytics Projector 維護的非規範化讀模型，專為高效能查詢設計。
- 快取/佇列 (NATS KV)：用於去重引擎滑動視窗、排程器任務管理等高效能場景。

---

## 7. 典型時序流程 (Typical Sequence Flows)

### 7.1 入口、降噪與路由（毫秒級）

```mermaid
sequenceDiagram
    actor Edge as iot-edge服務
    participant Core as 核心服務
    participant Cache as 去重快取(NATS KV)
    participant Router as 策略路由引擎
    participant Topo as 拓撲服務
    participant Policy as 策略引擎
    participant Sched as 排程器
    participant NATS as NATS JetStream
    participant Notify as 通知服務
    participant External as 外部閘道

    rect rgb(240, 248, 255)
        Note over Edge,Router: 階段一：入口、降噪與路由 (毫秒級)
        
        Edge->>+Core: 1. 發佈 RawEvent
        Note right of Edge: serviceId: "iot-edge"<br/>deduplicationKey: "temp-high:..."<br/>eventType: "facility.temperature.high"<br/>severity: "critical"
        
        Core->>+Cache: 2. 檢查去重鍵
        Cache-->>-Core: 3. 不存在 (新事件)
        
        Core->>+Router: 4. 請求策略路由
        Note right of Router: 情境增強:<br/>isOffHours: true
        Router-->>-Core: 5. 返回 policyId:<br/>"policy-off-hours-facility-critical"
    end

    rect rgb(248, 255, 240)
        Note over Core,Policy: 階段二：核心處理與任務分發 (毫秒級)
        
        Core->>+Topo: 6. 查詢拓撲屬性
        Topo-->>-Core: 7. 返回拓撲信息:<br/>owningTeam: "team-factory-ops"
        
        Core->>+Policy: 8. 請求解析 Policy
        Note right of Policy: 載入並合併 Fragments:<br/>- frag-notify-night-shift-oncall<br/>- frag-escalate-aggressively
        Policy-->>-Core: 9. 返回 PolicySnapshot
        
        Core->>Core: 10. 建立 Incident (狀態: Open)<br/>包含拓撲快照和策略快照
        
        par 並行任務分發
            Core->>Sched: 11. 註冊5分鐘升級任務
        and
            Core->>NATS: 12. 發佈領域事件
            Note right of NATS: - incident.created<br/>- notification.requested (SMS)<br/>- notification.requested (Phone)
        end
        Core-->>-Edge: 響應: Incident已創建
    end

    rect rgb(255, 240, 248)
        Note over NATS,External: 階段三：非同步通知 (秒級)
        
        NATS-->>+Notify: 13. 投遞通知請求 (SMS & Phone)
        Notify->>Notify: 14. 查詢 On-Call 排班表<br/>獲取夜班工程師聯絡方式
        Notify->>+External: 15. 發送 SMS/撥打電話
        External-->>-Notify: 通知發送確認
        Notify-->>-NATS: 處理完成
    end

    rect rgb(255, 248, 240)
        Note over Sched,External: 階段四：自動升級 (5分鐘後)
        
        Sched->>+Core: 16. 觸發升級任務
        Core->>Core: 17. 更新 Incident<br/>(escalationLevel++)
        Core->>NATS: 18. 發佈升級通知事件
        Core-->>-Sched: 升級完成
        
        NATS-->>+Notify: 19. 投遞升級通知請求
        Notify->>+External: 20. 撥打設施經理電話
        External-->>-Notify: 通知確認
        Notify-->>-NATS: 升級通知完成
    end
```

### 7.2 重複事件去重

```mermaid
sequenceDiagram
    actor Edge as iot-edge服務
    participant Core as 核心服務
    participant Cache as 去重快取(NATS KV)
    participant DB as 主數據庫

    Note over Edge,DB: 情境：INC-XYZ-01創建30秒後，網路重試導致重複事件

    Edge->>+Core: 1. 發佈重複的 RawEvent
    Note right of Edge: 包含相同的<br/>deduplicationKey:<br/>"temp-high:cnc-01:2024-08-28T22:30"

    Core->>+Cache: 2. 檢查去重鍵
    Cache-->>-Core: 3. 返回：存在！<br/>對應 Incident ID: "INC-XYZ-01"

    rect rgb(255, 245, 245)
        Note over Core,DB: 關鍵：流程在此分支，不再執行路由和策略
        
        Core->>+DB: 4. 更新父 Incident "INC-XYZ-01"
        Note right of DB: - aggregation.updateCount++<br/>- 新增 aggregated 歷史記錄<br/>- lastUpdatedAt = now()
        DB-->>-Core: 更新完成
    end

    Core-->>-Edge: 5. 返回成功 (HTTP 200)<br/>響應碼：AGGREGATED

    Note over Core,DB: 流程終止：無路由、無新Incident、無通知
```

### 7.3 關聯分析流程

```mermaid
sequenceDiagram
    participant Core as 核心服務
    participant NATS as NATS JetStream
    participant Corr as 關聯引擎
    participant Topo as 拓撲服務

    Note over Core,Topo: 前提：INC-CNC-01 (溫度告警) 已創建<br/>現在：同產線電源供應器 PSU-PL3-01 發生電壓異常

    Core->>NATS: 1. 發佈 incident.created
    Note right of NATS: eventId: "INC-PSU-02"<br/>sourceDevice: "psu-pl3-01"<br/>eventType: "power.voltage.abnormal"

    NATS-->>+Corr: 2. 接收新 Incident 事件

    Corr->>+Topo: 3. 查詢拓撲上下文
    Note right of Topo: 查詢: "psu-pl3-01" 的<br/>- 物理位置<br/>- 邏輯關係<br/>- 影響範圍

    Topo-->>-Corr: 4. 返回拓撲信息
    Note right of Topo: location: "Production Line 3"<br/>dependencies: ["cnc-01", "robot-arm-02"]<br/>powerZone: "zone-3a"

    rect rgb(255, 248, 220)
        Note over Corr: 關聯分析執行中...
        
        Corr->>Corr: 5. 執行關聯規則引擎
        Note right of Corr: 規則匹配：<br/>✓ 時間窗口：10秒內<br/>✓ 位置相關：同一產線<br/>✓ 嚴重程度：都是 Critical<br/>=> 判定為時間/位置關聯
    end

    par 並行更新父子事件
        Corr->>+Core: 6a. API: 更新子事件 INC-PSU-02
        Note right of Core: status: Silenced (Correlated)<br/>parentIncidentId: "INC-CNC-01"<br/>correlationReason: "時間位置關聯"
        Core-->>-Corr: 6a. 更新完成
    and
        Corr->>+Core: 6b. API: 更新父事件 INC-CNC-01  
        Note right of Core: correlatedEvents: ["INC-PSU-02"]<br/>aggregation.correlatedCount++<br/>影響範圍擴大
        Core-->>-Corr: 6b. 更新完成
    end

    Corr-->>-NATS: 7. 關聯分析完成

    Note over Corr,Topo: 結果：INC-PSU-02 被靜默，不會產生額外通知<br/>所有資訊都關聯到根事件 INC-CNC-01
```

### 7.4 事件生命週期：確認與結案

```mermaid
sequenceDiagram
    actor John as 夜班工程師 John
    participant Core as 核心服務
    participant Sched as 排程器
    participant NATS as NATS JetStream  
    participant Notify as 通知服務
    participant Email as 郵件系統

    Note over John,Email: 情境：John 收到告警後到現場檢查，發現是感測器誤報

    rect rgb(240, 255, 240)
        Note over John,Sched: 階段一：確認事件 (Acknowledge)
        
        John->>+Core: 1. PUT /incidents/INC-XYZ-01/state
        Note right of John: status: "Acknowledged"<br/>comment: "已到現場，正在檢查"<br/>operator: "john.doe"

        Core->>+Sched: 2. 取消升級計時器
        Note right of Sched: 移除 escalation 任務<br/>taskId: "escalate-INC-XYZ-01"
        Sched-->>-Core: 計時器已取消

        Core->>Core: 3. 更新 Incident 狀態
        Note right of Core: status: "Acknowledged"<br/>acknowledgedAt: now()<br/>acknowledgedBy: "john.doe"

        Core-->>-John: 4. 返回成功<br/>(HTTP 200: 事件已確認)
    end

    Note over John,Core: ⏰ 5分鐘後...John 完成現場檢查

    rect rgb(255, 240, 240)
        Note over John,Email: 階段二：關閉事件 (Close)
        
        John->>+Core: 5. PUT /incidents/INC-XYZ-01/state
        Note right of John: status: "Closed"<br/>resolution: "感測器誤報，已重置"<br/>rootCause: "硬體故障-感測器"

        Core->>Core: 6. 更新 Incident 狀態
        Note right of Core: status: "Closed"<br/>closedAt: now()<br/>closedBy: "john.doe"<br/>resolutionTime: 5min

        Core->>NATS: 7. 發佈領域事件
        Note right of NATS: incident.closed<br/>incident.resolved<br/>notification.requested (結案報告)

        Core-->>-John: 8. 返回成功<br/>事件已關閉
    end

    rect rgb(245, 245, 255)
        Note over NATS,Email: 階段三：非同步善後處理
        
        NATS-->>+Notify: 9. 投遞結案通知請求
        
        Notify->>Notify: 10. 生成結案報告
        Note right of Notify: - 事件摘要<br/>- 處理時間線<br/>- 解決方案<br/>- 根因分析

        Notify->>+Email: 11. 發送結案報告
        Note right of Email: To: 設施經理<br/>Subject: "INC-XYZ-01 已解決"<br/>附件: 詳細報告

        Email-->>-Notify: 發送確認
        Notify-->>-NATS: 處理完成
    end

    Note over John,Email: 完整生命週期結束：Open → Acknowledged → Closed
```


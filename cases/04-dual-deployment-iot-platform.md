# Case 4: Dual-Deployment IoT Platform (Microservices vs Standalone)

> **English summary:** Design an IoT platform that supports two deployment modes from a shared codebase: a Docker-based microservices deployment for clients who accept containerized infrastructure, and a standalone monolithic deployment for clients who require all data to stay on-premises in a single machine. Covers shared abstractions, divergent communication patterns, and a real-world security incident that validated the Docker isolation strategy. Described in Python.

---

# 設計雙模式部署的 IoT 平台（微服務 vs 單體）

## 兩種客戶，一套程式碼 -- 聽起來就是個壞主意的開始

公司的 IoT 平台要服務兩種客戶，而且這兩種客戶的需求簡直是平行宇宙：

**客戶 A（大型場域 -- 願意擁抱新技術的那種）：**
- 接受 Docker 部署
- 設備種類多（環境感測、影像辨識、門禁、煙霧偵測）
- 需要多個獨立服務各司其職
- 主機放在客戶現場

**客戶 B（傳統工廠 -- 信任是用年來計算的那種）：**
- 「我們的數據不能出廠，不接受外部託管」-- 說這句話的時候表情非常認真
- 要求一台機器跑所有東西
- 設備種類較少但穩定（Modbus 空調、照明控制、感測器）
- IT 人員有限，越簡單越好，最好是插電就能用

兩種客戶都要服務，但不能維護兩套完全不同的程式碼。如果你覺得「那就維護兩套嘛」，恭喜你，你剛剛發明了一個讓團隊在六個月內崩潰的方法。

## 需求分析

### 功能需求
- 同一套核心程式碼支援兩種部署模式
- 微服務模式：Docker containers + 訊息佇列
- 單體模式：單一 process + 內建所有功能
- 兩種模式的設備 Adapter 可以共用

### 非功能需求
- 新 Adapter 只寫一次，兩種部署都能用
- 單體模式：一鍵啟動，不依賴外部服務
- 微服務模式：服務可獨立重啟、擴展
- 安全隔離：一個服務出問題不影響其他

## 架構方案 -- 抽象層是你最好的朋友

### 共用核心 -- 兩種模式的基石

```mermaid
graph TB
    subgraph Shared["Shared Core (abstractions)"]
        IAdapter["DeviceAdapter ABC"]
        IService["ServicePlugin ABC"]
        INotify["NotifyChannel ABC"]
        IRule["RuleEvaluator ABC"]
        DM["Device / Channel dataclass"]
        EB_IF["EventDispatcher ABC"]
    end

    subgraph Mode1["微服務模式"]
        MQ["Message Broker"]
        Docker["Docker Containers"]
        TSDB["Time-series DB"]
        Redis1["Redis (multi-instance)"]
    end

    subgraph Mode2["單體模式"]
        AsyncIO["asyncio EventDispatcher"]
        Mono["Single Process"]
        SQLite["SQLite"]
        Local["Local Storage"]
    end

    Shared --> Mode1
    Shared --> Mode2
```

**Shared Core** 是兩種模式的基石 -- 所有抽象介面、資料模型、事件定義都在這裡。不管跑在哪種模式，Adapter 看到的介面是一樣的。Adapter 甚至不知道自己跑在 Docker 裡還是跑在工廠角落那台積了灰塵的小電腦裡。它不需要知道，這就是抽象的美。

### 微服務模式（Docker 部署）-- 給願意擁抱容器化的客戶

```mermaid
graph TB
    subgraph Gateways["Device Gateways (Docker)"]
        GW1["TCP Gateway<br/>(serial devices)"]
        GW2["HTTP Gateway<br/>(callback devices)"]
        GW3["MQTT Gateway<br/>(sensors / actuators)"]
    end

    GW1 --> MQ["Message Broker"]
    GW2 --> MQ
    GW3 --> MQ

    MQ --> Router["Event Router"]
    Router --> Q1["persistence_queue"]
    Router --> Q2["heartbeat_queue"]
    Router --> Q3["analytics_queue"]
    Router --> Q4["notification_queue"]

    Q1 --> S1["Data Archiver"]
    Q2 --> S2["Heartbeat Monitor<br/>(Redis TTL)"]
    Q3 --> S3["Rule Evaluator"]
    Q4 --> S4["Notification Dispatcher"]

    subgraph Infra["Infrastructure"]
        MQ2["Message Broker"]
        Redis["Redis (multi-instance)"]
        TSDB["Time-series DB"]
        Config["Config Service"]
    end
```

每個 Gateway 和 Service 都是獨立的 Docker container。溝通透過 message queue。一個 container 掛了？其他的繼續跑，彼此不認識，不關心，不八卦。

### 單體模式（Stand-alone 部署）-- 給說「Docker 是什麼」的客戶

```mermaid
graph TB
    subgraph SingleProcess["Single Python Process"]
        Core["Application (main.py)"]
        Core --> PR["AdapterRegistry<br/>(directory scan)"]
        Core --> TM["TransportManager"]
        Core --> DS["DeviceService"]
        Core --> ED["asyncio EventDispatcher"]
        Core --> API["FastAPI (embedded)"]
        Core --> Sched["asyncio Scheduler"]

        PR --> P1["ModbusAdapter"]
        PR --> P2["MqttAdapter"]
        PR --> P3["SimulatorAdapter"]

        ED --> Save["DataPersistence"]
        ED --> Rules["RuleEngine"]
        ED --> WS["WebSocket"]
        ED --> Notify["NotificationService"]

        Save --> SQLite["SQLite"]
    end
```

所有東西跑在一個 Python process 裡。Adapter 在啟動時被目錄掃描自動載入。EventDispatcher 是 in-process 的 asyncio 實作。客戶只需要 `python -m gateway`，不需要裝 Docker，不需要搞 compose file，不需要叫 IT 來幫忙。對某些客戶來說，這才是真正的「即插即用」。

### 兩種模式的對照 -- 同一份程式碼，兩種人生

| 面向 | 微服務模式 | 單體模式 |
|------|----------|---------|
| 部署 | Docker Compose | `python -m gateway` |
| 服務間通訊 | Message queue (跨 container) | asyncio EventDispatcher (in-process) |
| 設備接入 | 各 Gateway container | TransportManager (in-process) |
| 資料儲存 | Time-series DB + Redis | SQLite + local file |
| 設定管理 | Config Service (獨立 container) | 內建 YAML 設定 |
| 啟動方式 | `docker compose up` | `python -m gateway` |
| 擴展性 | 加 container | 加 adapter .py 檔 |
| 隔離性 | container 級別 | 無（同 process） |

### 為什麼能共用 Adapter -- 這個魔術的秘密

關鍵在於 **控制回調** 的抽象。Adapter 只管註冊 callback，至於這個 callback 背後是穿越了三個 container 的 message queue，還是同一個 process 裡的函數呼叫 -- Adapter 不知道，也不需要知道：

```python
class DeviceAdapter(ABC):
    """兩種模式共用的 Adapter 介面"""

    @abstractmethod
    async def setup(self, device: Device, config: dict) -> None:
        """初始化設備，註冊控制回調"""

    @abstractmethod
    async def teardown(self, device: Device) -> None:
        """斷開連線"""


# Adapter 註冊控制回調
async def setup(self, device: Device, config: dict):
    for channel in device.channels.values():
        if channel.access == "read_write":
            channel.on_control = self._handle_control

async def _handle_control(self, channel_id: str, value):
    # 微服務模式：publish 到 message queue (跨 container)
    # 單體模式：直接呼叫 TransportManager (in-process)
    # ↑ Adapter 不知道也不需要知道
    await self.transport.send(channel_id, value)
```

Adapter 不知道自己跑在哪種模式。它只註冊 `on_control` 回調，由框架決定底層怎麼傳遞指令。這就像你叫計程車，你不需要知道司機今天走哪條路，你只要說你要去哪裡就好。

### 啟動順序（單體模式）-- 順序搞錯就全部爆炸

```python
async def start():
    """嚴格的啟動順序 — 每一步都有依賴關係"""
    # 1. 設定載入
    config = load_yaml("config.yaml")

    # 2. 儲存層初始化
    await init_database()

    # 3. 註冊所有 Adapter（目錄掃描）
    adapters = discover_adapters("adapters/")

    # 4. 核心服務初始化
    device_service = DeviceService()
    rule_engine = RuleEngine()
    dispatcher = EventDispatcher()

    # 5. 載入設備（必須在 Adapter 之後）
    devices = await load_devices_from_db()
    for device in devices:
        adapter = adapters[device.adapter_name]
        await adapter.setup(device, device.metadata)

    # 6. 規則引擎載入（必須在設備之後）
    await rule_engine.load_rules("rules.yaml")

    # 7. 通知服務 + WebSocket
    await notification_service.start()
    await websocket_server.start()

    # 8. API 伺服器
    await start_api_server()
```

## 關鍵設計決策

| 決策 | 選擇 | 捨棄 | 理由 |
|------|------|------|------|
| 共用層 | ABC 抽象介面模組 | 各自定義介面 | 一份介面，兩種實作 |
| 微服務通訊 | Message queue | gRPC / REST | 非同步 + 持久化 + 解耦 |
| 單體通訊 | asyncio EventDispatcher | threading | Python asyncio 天然支援，無 GIL 問題（I/O bound） |
| 容器化 | Docker Compose | Kubernetes | 客戶現場不需要 K8s 複雜度 |
| 資料儲存分離 | 微服務用 TSDB + Redis、單體用 SQLite | 統一用一種 | 各取所需，不互相遷就 |

## 實戰經驗 -- 在酒吧會講的那種故事

### Message Broker CVE -- Docker 隔離救了一命（沒錯，這個故事值得講兩次）

曾遇過 message broker 爆出 CVSS 10.0 的遠端代碼執行漏洞。10.0，滿分，就是那種讓你早上看到通報會突然很清醒的等級。攻擊者可以透過特製訊息在 broker 上執行任意程式碼。

**因為用了 Docker：**
1. Broker 跑在獨立 container，被攻擊後影響範圍僅限該 container -- 它被關在籠子裡
2. Container 沒有掛載宿主機的敏感目錄 -- 它看不到外面的世界
3. 數小時內更新 container image，重啟後恢復
4. Queue 有持久化，重啟期間的訊息不丟失
5. 零資料損失

**如果是傳統部署（broker 跑在宿主機）：**
- 攻擊者拿到的是宿主機的 shell -- 遊戲結束
- 所有服務的資料都暴露
- 資料庫、設定檔、其他服務全部受影響
- 修復時間可能是數天而非數小時

這次事件成為團隊推動 Docker 化的最強論據。之前開會講半小時的技術優勢，比不上一次真實的資安事件。有些道理只有痛過才學得會。

### 單體模式的啟動順序 -- 你以為的小事，其實是大事

啟動有嚴格的依賴順序：儲存層 -> Adapter 載入 -> 設備載入 -> 規則引擎 -> 通知服務。

曾經有人（好吧，是我們團隊的人）把 Adapter 載入移到設備載入之後，覺得「這樣邏輯比較順」。結果設備載入時找不到對應的 Adapter，全部 fail。整個系統在啟動的第五秒就躺平了。

從那之後，啟動順序用編號標註每一步，註解裡寫明依賴關係。看起來很囉嗦，但囉嗦的程式碼比出事的程式碼好太多了。

### Redis 多實例的故事 -- 一個 FLUSHDB 引發的血案

微服務模式用了多個 Redis instance，各自存不同類型的資料：

| 實例 | 用途 |
|------|------|
| cache-general | 設備快取 |
| cache-async | 非同步指令回應 |
| cache-routing | 路由目標快取 |
| cache-heartbeat | 設備最後數據 + TTL 離線偵測 |

為什麼不用一個 Redis？我們一開始確實只用一個。開發環境一切正常，測試通過，信心滿滿地上線了。

然後某天有人清快取（`FLUSHDB`），所有設備瞬間顯示離線。客戶打電話來問是不是斷電了。不是斷電，是我們把 heartbeat 的 TTL key 跟一般快取混在一起，一個 `FLUSHDB` 就全部清光了。

原因很簡單：不同用途的資料有不同的生命週期。Heartbeat 的 key 有 TTL（離線偵測），general 的 key 是永久的。混在一起的時候，任何「清理」操作都有可能誤殺無辜。分開之後，各管各的，再也沒有人因為清快取而讓設備集體「離線」了。

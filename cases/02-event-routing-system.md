# Case 2: High-Throughput Event Routing System

> **English summary:** Design an event routing system that classifies, duplicates, and distributes IoT device events across multiple consumer services using message queues. Handles device data persistence, real-time monitoring, alert processing, and service-specific routing with configurable YAML rules. Implemented in Python with asyncio.

---

# 設計高併發事件路由系統

## 一條 Queue，六個嗷嗷待哺的 Consumer -- 一場預告好的悲劇

一個大型 IoT 專案，設備 gateway 來自四面八方（TCP Socket, HTTP callback, MQTT），各自接收不同設備的數據。一開始的架構很天真 -- 對，用「天真」來形容我們自己是客氣了 -- 所有數據丟進一條訊息佇列，下游六個以上的服務自己來拿。

然後我們就用真金白銀學到了 message queue 的基本常識：

- 一條 queue 對多個 consumer，資料會被搶走。Queue 的語義是一對一，不是你排排坐分果果。這個概念在文件裡寫得清清楚楚，但顯然我們沒讀。
- 不同服務只關心特定類型的事件 -- 但所有事件都混在一起，像火鍋一樣什麼都煮。
- 路由規則會變 -- 寫死在程式碼裡的話，每改一次就要重新部署，然後被 DevOps 的人白眼。他們的白眼很有殺傷力。

## 需求分析

### 功能需求
- 事件分類（依 header 分流到不同 queue）
- Fan-out（一個事件複製到多個 queue）
- 動態路由規則（不重啟就能更新）
- 支援 9+ 個 queue 和 10+ 個 consumer service

### 非功能需求
- 吞吐量：每秒數百筆設備事件
- 延遲：事件從產生到被消費 < 1 秒
- 可靠性：事件不能丟失（持久化）
- 可維護性：新增路由規則不需要改 code

## 架構方案 -- 吃過虧之後長出來的樣子

```mermaid
graph TB
    subgraph Gateways["Device Gateways"]
        GW1["TCP Gateway<br/>(serial devices)"]
        GW2["HTTP Gateway<br/>(callback devices)"]
        GW3["MQTT Gateway<br/>(sensors / actuators)"]
    end

    GW1 -->|publish| IQ["Ingestion Queue<br/>(Message Broker)"]
    GW2 -->|publish| IQ
    GW3 -->|publish| IQ

    IQ --> Router["Event Router<br/>(Python asyncio)"]

    Router -->|"type=telemetry"| TQ["Telemetry Queue"]
    Router -->|"type=command"| CQ["Command Queue"]

    TQ -->|"3 workers, fan-out"| PQ["Persistence Queue<br/>→ Time-series DB"]
    TQ --> HB["Heartbeat Queue<br/>→ Redis TTL"]
    TQ --> AQ["Analytics Queue<br/>→ Rule Processing"]

    CQ --> DR["Dynamic Route<br/>→ Target Services"]

    subgraph Services["Consumer Services"]
        S1["Heartbeat Monitor<br/>(Redis cache + TTL)"]
        S2["Data Archiver<br/>(Time-series storage)"]
        S3["Rule Evaluator<br/>(condition matching)"]
        S4["Notification Dispatcher<br/>(Telegram / Webhook)"]
        S5["Integration Bridge<br/>(3rd party)"]
        S6["Audit Logger<br/>(DB logging)"]
    end

    HB --> S1
    PQ --> S2
    AQ --> S3
```

### 路由鏈設計 -- 每層只做一件事就好，拜託

路由分三層，每層只做一件事。為什麼這麼堅持？因為我們很怕一個元件做太多事 -- 那通常是半夜被叫起來的前兆，而且每次都是：

**Route 1 -- 分類：你是遙測還是指令？（先搞清楚你是誰）**
```
Ingestion Queue → ClassifierProcessor
  → header.type == "telemetry"  → Telemetry Queue
  → header.type == "command"    → Command Queue
```

**Route 2 -- 動態路由：指令該去哪？（看心情... 不是，看規則）**
```
Command Queue → DynamicRouteProcessor → 各目標服務
```

**Route 3 -- Fan-out：遙測資料人人有份（3 workers 負責影分身）**
```
Telemetry Queue → FanoutProcessor
  → copy to Persistence Queue    (寫入時序資料庫)
  → copy to Heartbeat Queue      (Redis 快取 + 離線偵測)
  → copy to Analytics Queue      (規則比對)
```

### 路由規則設定（YAML）-- 不用改 code 的那種

```yaml
routes:
  - name: classify
    from: ingestion
    processor: classifier
    rules:
      - match:
          header: type
          value: telemetry
        to: telemetry_queue
      - match:
          header: type
          value: command
        to: command_queue

  - name: fanout_telemetry
    from: telemetry_queue
    workers: 3
    processor: fanout
    destinations:
      - persistence_queue
      - heartbeat_queue
      - analytics_queue

  - name: dynamic_commands
    from: command_queue
    processor: dynamic
    # 依訊息內容動態決定目標
```

規則存在 config DB，支援 HTTP API 熱更新（`GET /reload-rules`）。為什麼不用 file watcher？喔，你等等看踩坑實錄那段就知道了。劇透：它背叛了我們。

### Router 核心實作（Python asyncio）

```python
class EventRouter:
    """事件路由器 — 依 YAML 規則分發訊息"""

    def __init__(self, broker_url: str):
        self.broker = BrokerClient(broker_url)
        self.routes: list[Route] = []
        self.processors: dict[str, Processor] = {
            "classifier": ClassifierProcessor(),
            "fanout": FanoutProcessor(),
            "dynamic": DynamicProcessor(),
        }

    async def load_rules(self, path: str):
        with open(path) as f:
            config = yaml.safe_load(f)
        self.routes = [Route.from_dict(r) for r in config["routes"]]

    async def start(self):
        for route in self.routes:
            for _ in range(route.workers):
                asyncio.create_task(self._consume_loop(route))

    async def _consume_loop(self, route: Route):
        async for message in self.broker.consume(route.from_queue):
            processor = self.processors[route.processor]
            targets = await processor.process(message, route)
            for target in targets:
                await self.broker.publish(target, message)
```

```python
class FanoutProcessor:
    """Fan-out — 將訊息複製到多個目標 queue"""

    async def process(self, message: Message, route: Route) -> list[str]:
        return route.destinations  # 全部都發一份

class ClassifierProcessor:
    """分類 — 依 header 值決定目標 queue"""

    async def process(self, message: Message, route: Route) -> list[str]:
        for rule in route.rules:
            header_key = rule["match"]["header"]
            expected = rule["match"]["value"]
            if message.headers.get(header_key) == expected:
                return [rule["to"]]
        return []  # 不符合任何規則，丟棄
```

### 訊息佇列清單 -- 誰生的、誰吃的、幹嘛用的

| Queue | 生產者 | 消費者 | 用途 |
|-------|-------|--------|------|
| ingestion | 所有 Gateway | Event Router | 統一入口 |
| telemetry_queue | Router | Router (fanout) | 遙測數據中轉 |
| command_queue | Router | Router (dynamic) | 控制指令中轉 |
| persistence_queue | Router | Data Archiver | 時序資料持久化 |
| heartbeat_queue | Router | Heartbeat Monitor | 即時快取 + 離線偵測 |
| analytics_queue | Router | Rule Evaluator | 規則比對 |
| notification_queue | 各服務 | Notification Dispatcher | 告警通知 |
| audit_queue | 各服務 | Audit Logger | 操作日誌 |

## 關鍵設計決策

| 決策 | 選擇 | 捨棄 | 理由 |
|------|------|------|------|
| 路由規則格式 | YAML | JSON / 寫死在 code | 可讀性好、支援註解、好 diff |
| 實作語言 | Python asyncio | Java / Go | 快速開發、asyncio 天然支援高併發 I/O |
| Fan-out 方式 | 複製訊息到多個 queue | Topic（pub/sub） | Queue 有持久化 + 重試，Topic 會丟 |
| 多 worker 消費 | asyncio.create_task x N | 多 process | I/O bound 場景，asyncio 足夠 |
| 規則熱更新 | config DB + HTTP API | file watcher | Docker 裡 file watch 不可靠 |

## 踩坑實錄 -- 每一條都是真金白銀買來的

### Message Broker CVE -- Docker 隔離救了一命

某天早上打開資安通報，看到我們用的 message broker 爆了一個 CVSS 10.0 的遠端代碼執行漏洞。10.0 -- 滿分。就是那種「攻擊者可以對你的 broker 為所欲為」的等級。那個早上的咖啡突然變得很苦。

但因為整個系統跑在 Docker 裡，broker 被關在自己的 container 裡面，沒有直接暴露在外網，我們才有時間深呼吸一下。

處理方式：
1. Docker 隔離讓影響範圍限制在 broker container 內 -- 它想出去也出不去
2. 數小時內完成 container image 更新
3. Queue 有持久化，零資料損失

如果是傳統部署（broker 跑在宿主機），整台 server 都可能被打穿。這次事件之後，團隊裡再也沒有人質疑「為什麼要用 Docker」了。之前每次提 Docker 都有人翻白眼，這次之後白眼消失了。有些道理要用驚嚇來教。

### 為什麼用 Queue 不用 Topic -- 用眼淚學來的

Message broker 的 Topic 是 pub/sub，聽起來很美 -- 廣播嘛，大家都收得到。酷，我們用了。

然後我們發現了一個致命問題：消費者離線時的訊息會直接蒸發。人間蒸發。永遠消失。

我們的資料持久化服務偶爾會重啟（更新、OOM、各種你想得到和想不到的原因），如果用 Topic，重啟那幾秒鐘的設備數據就永遠消失了。「永遠」這個詞在這裡不是修辭，是字面意義。

Queue + fan-out（複製一份到每個 consumer 的專屬 queue）確保每個消費者都有自己的 buffer。重啟後繼續消費，一筆都不會少。多花一點記憶體，換來的是半夜不用被叫起來查「為什麼少了三分鐘的數據」。這個交易我們做得很開心。

### File Watcher 在 Docker 裡背叛了我們

初版用 file watcher 偵測設定檔變更 -- 改了 YAML 就自動 reload，聽起來很優雅。在本機開發的時候運作得完美無缺，我們還互相誇獎了一番。

然後部署到 Docker 裡。

Docker volume mount 的檔案變更通知？不可靠。有時候觸發，有時候不觸發，有時候觸發兩次。薛丁格的 file watcher。我們花了整整一天在 debug「為什麼改了設定沒生效」，試了各種方法，最後才發現是 inotify 在 Docker 裡的行為跟在你的 MacBook 上完全不一樣。

後來改成 config DB + HTTP API 觸發（`GET /reload-rules`），加上 cooldown（預設 1 小時）防止頻繁重載。不優雅，但可靠。我們從這件事學到一個生產環境的鐵律：「可靠」永遠贏過「優雅」。沒有例外。

# Case 3: Secure Architecture for AI Agent Controlling Physical Devices

> **English summary:** Design a security architecture that allows AI agents (LLM-based) to safely read and control physical IoT devices via MCP (Model Context Protocol). Covers semantic abstraction, access control, audit logging, rate limiting, human-in-the-loop approval, and safe testing with simulators. Implemented in Python.

---

# 設計 AI Agent 安全控制實體設備的架構

## 「讓 AI 去控制馬達吧，能出什麼事？」-- 很多事，非常多事

AI Agent（LLM）可以透過 MCP（Model Context Protocol）操作實體設備：讀取感測器、控制馬達、開關閥門。聽起來很酷，對吧？很未來，很科幻。老闆聽了很興奮，投資人聽了更興奮。

但 AI 不是人類。它沒有常識，沒有恐懼，也不怕被開除。它做蠢事的時候連眉頭都不會皺一下。它可能會：
- 把馬達轉速設成 99999（安全範圍？什麼是安全範圍？它不認識那個詞）
- 每秒發 100 次寫入指令（恭喜你遇到了指令風暴，設備正在抽搐）
- 對唯讀感測器嘗試寫入（「我覺得現在溫度應該是 25 度」-- 謝謝你的意見但溫度計不是這樣運作的）
- 在沒有人監督的情況下按下緊急停機按鈕（就是那種按下去整條產線都停的那顆）

軟體 bug 頂多 rollback，但馬達真的燒了就是燒了，閥門真的開錯了水就流出來了。所以問題不是「AI 能不能控制設備」-- 當然能 -- 問題是：怎麼設計一個架構，讓 AI 能有效做事，同時不讓它搞出需要叫保險公司的實體損害？

## 需求分析

### 功能需求
- AI Agent 透過 MCP 讀寫設備
- 語義化操作（「讀取溫度」而非「讀取 address 0 的 float32」）
- 存取控制（read-only / read-write 分離）
- 操作審計（誰在什麼時候對哪台設備做了什麼）

### 非功能需求
- 安全性：防止越權操作和指令風暴
- 可追溯：所有控制操作可審計
- 低延遲：讀取 < 1 秒，控制 < 2 秒
- 可測試：不需要真實設備就能完整測試

## 架構方案 -- 五層防線，因為偏執是一種美德

```mermaid
graph TB
    Agent["AI Agent<br/>(LLM)"] -->|MCP Protocol| MCP["MCP Server"]

    subgraph Security["Security Layer"]
        AC["Access Control<br/>(read/write permission)"]
        RL["Rate Limiter<br/>(per-device throttle)"]
        VR["Value Range Validator<br/>(min/max bounds)"]
        AL["Audit Logger<br/>(who did what when)"]
        HA["Human Approval<br/>(critical operations)"]
    end

    MCP --> Security
    Security --> Gateway["Gateway Core"]

    subgraph Abstraction["Semantic Abstraction Layer"]
        Profile["Device Profile (YAML)"]
        Converter["Data Type Converter"]
    end

    Gateway --> Abstraction
    Abstraction --> Plugins["Protocol Adapters"]
    Plugins --> Device["Physical Device / Simulator"]
```

### 第一層：語義抽象 -- 別讓 AI 碰 register address，拜託

AI Agent 不直接操作協議層。你不會想讓 LLM 去猜 Modbus register 的 address 是什麼 -- 它會猜，而且會猜錯，而且猜錯的後果是寫入到不該寫的地方，然後你就會接到一通很不愉快的電話。MCP Tool 提供語義化介面，讓 AI 只需要用人話說它要幹嘛：

```python
# AI 說「讀取工廠溫度」，MCP Server 翻譯成：
async def read_device(device: str, field: str) -> dict:
    profile = load_profile(device)      # YAML 查詢
    adapter = get_adapter(profile)      # 取得對應協議的 adapter
    raw = await adapter.read(device, field)  # 協議層讀取
    value = convert(raw, profile.type)  # 型別轉換
    return {"device": device, field: value, "unit": profile.unit}
```

**設備描述檔（YAML）定義了 AI 能操作的邊界** -- 這是最重要的安全機制之一。想像它是 AI 的活動範圍圍欄。YAML 裡沒列出來的東西，AI 根本不知道它存在：

```yaml
channels:
  temperature:
    address: 0
    type: float32
    access: read          # AI 只能讀
    description: "Ambient temperature"
  motor_speed:
    address: 4
    type: uint16
    access: read_write    # AI 可以寫
    min: 0                # 安全範圍
    max: 3000
    unit: "RPM"
```

AI 看到的是 `temperature`、`motor_speed`，不是 `address 0` 或 `register 4`。如果 YAML 裡沒有定義的欄位，AI 連提都不會提 -- 因為它根本不知道有這些東西。這不是信任 AI，這是根本不給它犯錯的機會。就像你不會把刀子放在幼兒園的桌上，然後跟小朋友說「不要碰喔」。

### 第二層：存取控制 -- 五道防線，聽起來偏執但我們睡得比較好

```mermaid
graph LR
    Write["write_device(motor_speed=1500)"] --> AC{"access == rw?"}
    AC -->|Yes| VR{"value in range?"}
    AC -->|No| Deny["Reject: read-only"]
    VR -->|"0 ≤ 1500 ≤ 3000"| RL{"rate limit ok?"}
    VR -->|"value=99999"| Deny2["Reject: out of range"]
    RL -->|OK| Execute["Execute write"]
    RL -->|"too frequent"| Deny3["Reject: rate limited"]
```

每一次寫入操作要過五關。是的，五關。你可能覺得太多了，但在 AI 控制實體設備這個場景裡，偏執狂才能生存：

| 層 | 檢查 | 拒絕條件 |
|---|------|---------|
| 1. 欄位存在 | YAML 裡有定義嗎？ | 未定義的欄位不可操作 |
| 2. 存取權限 | access == read_write？ | 唯讀欄位不可寫 |
| 3. 值域驗證 | min ≤ value ≤ max？ | 超出安全範圍 |
| 4. 頻率限制 | 同設備同欄位 N 秒內只允許 1 次？ | 指令風暴 |
| 5. 人工審核 | critical flag？ | 關鍵操作需要人工確認 |

```python
class SecurityGuard:
    """安全防線 — 所有寫入操作必經"""

    async def check_write(self, device_id: str, field: str, value) -> str | None:
        profile = self.profiles.get_channel(device_id, field)
        if not profile:
            return "field not defined"
        if profile.access != "read_write":
            return "read-only field"
        if hasattr(profile, 'min') and value < profile.min:
            return f"value {value} below minimum {profile.min}"
        if hasattr(profile, 'max') and value > profile.max:
            return f"value {value} above maximum {profile.max}"
        if not self.rate_limiter.allow(device_id, field):
            return "rate limited"
        if profile.critical and not await self.request_approval(device_id, field, value):
            return "human approval denied or timeout"
        return None  # 全部通過
```

### 第三層：審計日誌 -- 出事的時候你會跪著感謝它

每一次控制操作都記錄。不是「出了問題再加 log」-- 如果你有這個想法，讓我告訴你：等你發現需要 log 的時候，通常就是出事的時候，而出事的時候你回頭一看沒有 log，那種感覺就像需要安全氣囊的那一刻才發現車上沒裝：

```python
@dataclass
class AuditEntry:
    timestamp: datetime
    agent_id: str           # 哪個 AI agent
    action: str             # read / write
    device_id: str
    field: str
    value: Any
    previous_value: Any
    result: str             # success / denied
    deny_reason: str | None
    source: str             # stdio / http
```

### 第四層：人工審核 -- 有些事 AI 真的不該自己決定

```yaml
channels:
  emergency_stop:
    address: 10
    type: bool
    access: read_write
    critical: true          # 需要人工確認
    description: "Emergency stop all machines"
```

當 AI 嘗試操作標記為 `critical` 的欄位時，它不能自己決定。得有一個真正有血有肉的人類看一眼然後說「好，我同意」。畢竟，「AI 決定按下緊急停機按鈕」這個句子光是唸出來就讓人不舒服：

```mermaid
graph LR
    AI["AI: write emergency_stop=true"] --> Check{"critical?"}
    Check -->|Yes| Notify["通知管理員<br/>(Telegram / Dashboard)"]
    Notify --> Wait["等待人工確認"]
    Wait -->|Approved| Execute["執行"]
    Wait -->|Denied| Reject["拒絕"]
    Wait -->|Timeout 60s| Reject
    Check -->|No| Execute
```

```python
async def request_approval(self, device_id: str, field: str, value) -> bool:
    """發送審核請求，等待人工確認"""
    request_id = uuid4()
    await self.notifier.send(
        f"AI requests: {device_id}.{field} = {value}\n"
        f"Approve: /approve {request_id}\n"
        f"Deny: /deny {request_id}"
    )
    try:
        return await asyncio.wait_for(
            self.approval_queue.get(request_id),
            timeout=60
        )
    except asyncio.TimeoutError:
        return False  # 超時自動拒絕
```

超時 60 秒自動拒絕。寧可不做，也不要在沒人看的情況下做危險的事。你家小孩問你「我可以用剪刀嗎」，你沒回答，他就不應該自己拿。同理。

### 第五層：模擬器 -- 先在假的設備上盡情搞破壞

所有 MCP Tool 在開發和測試階段使用模擬器。你總不會想用生產環境的真實馬達來測試你的新 prompt 吧？那個馬達一台好幾萬，燒了你的薪水可能不夠賠。

```mermaid
graph TB
    subgraph Dev["Development / Testing"]
        Agent1["AI Agent"] --> MCP1["MCP Server"]
        MCP1 --> Sim["Simulator<br/>(fake devices)"]
    end

    subgraph Prod["Production"]
        Agent2["AI Agent"] --> MCP2["MCP Server"]
        MCP2 --> Security["Security Layer"]
        Security --> Real["Real Devices"]
    end
```

模擬器實作與真實設備相同的 Adapter 介面 -- AI Agent 分不出來自己在操作假設備。這確保：
- 開發階段不會意外控制真實設備（我們差點發生過。差點。那天大家的心跳都漏了一拍）
- CI/CD 可以自動化測試所有 MCP Tool
- 新的 AI prompt 可以先在模擬器上驗證行為，確認它不會做蠢事。壞掉的只是虛擬馬達，沒人需要填報銷單

## 關鍵設計決策

| 決策 | 選擇 | 捨棄 | 理由 |
|------|------|------|------|
| AI 介面 | MCP（語義化 Tool） | 直接 REST API | MCP 是 AI Agent 的標準協議，語義化更安全 |
| 存取控制 | YAML 宣告式 | 程式碼硬編碼 | 新設備只改 YAML，不改安全邏輯 |
| 值域驗證 | 設備描述檔定義 min/max | AI 自己判斷 | 不信任 AI 的判斷，用硬限制 |
| 審計儲存 | 結構化 dataclass | 純文字 log | 方便查詢和分析 |
| 模擬器 | 同 Adapter 介面 | Mock API | 端到端測試，不只測 API |

## 部署模型 -- 能少一個攻擊面就少一個

```mermaid
graph TB
    subgraph Site["現場 (firewalled)"]
        LocalLLM["Local LLM<br/>(Ollama)"]
        GW["IoT Gateway<br/>+ MCP Server"]
        PLC["Real Devices"]
        LocalLLM -->|"MCP (stdio)"| GW
        GW --> PLC
    end

    subgraph Remote["遠端開發"]
        Dev["Developer + AI"]
        Dev -->|"MCP (HTTP, VPN)"| GW
    end

    Firewall["Firewall"] --- Site
```

生產環境建議用 stdio transport（不走網路），MCP Server 和 AI Agent 在同一台機器上。為什麼？因為 MCP 協議走 HTTP 的話，就多了一個被中間人攻擊的表面。在控制實體設備的場景裡，能少一個攻擊面就少一個。這不是理論上的擔心 -- 工廠的網路環境你永遠不知道裡面有什麼奇怪的東西。

## 設計原則（又叫「被現實反覆毒打後領悟的原則」）

1. **最小權限** -- AI 只能操作 YAML 中明確定義的欄位。沒列的就是不存在。你不會給實習生 root 權限，對 AI 也是一樣的道理。
2. **不信任 AI** -- 所有寫入都經過值域驗證，不靠 AI 自律。你不會讓實習生直接 push to production，也不該讓 AI 直接寫入設備。AI 跟實習生的共通點：充滿自信，偶爾離譜。
3. **可審計** -- 每一次操作都有記錄。出事不可怕，不知道出了什麼事才可怕。沒有 log 的事故調查就像沒有監視器的車禍現場，大家各說各話。
4. **可測試** -- 模擬器讓 AI 行為可以在安全環境中驗證，壞掉的只是虛擬的馬達。虛擬馬達不會寄維修帳單給你。
5. **人在迴路** -- 關鍵操作需要人工確認。AI 可以建議，但不能獨斷。至少在我們有生之年，有些決定還是得由人來做。

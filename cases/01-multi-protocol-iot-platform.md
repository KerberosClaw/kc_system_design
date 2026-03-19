# Case 1: Multi-Protocol IoT Device Management Platform

> **English summary:** Design a plugin-based IoT platform that manages dozens of device types across multiple protocols. The core challenge: adding a new device brand should never require changes to the core system.

---

# 設計多協議 IoT 設備管理平台

## 「下個月要加一個新品牌的空調」-- 噩夢的開始

一家智慧建築公司需要一個 IoT 平台，整合不同品牌、不同協議的設備。一開始只有 3 種設備。三種耶，小菜一碟。我們信心滿滿，覺得這案子大概兩週就收工了。

然後客戶開始許願了（他們總是會許願的）：

- 「下個月要加一個新品牌的空調」
- 「這個案場用 Modbus，那個案場用 MQTT」
- 「客戶要求接 BACnet 設備」

如果每加一種設備就要改核心、重新測試、重新部署，數十種設備下來團隊會先崩潰。我們需要一種架構，讓「加新設備」這件事變成丟一個檔案進去就搞定，而不是改核心程式碼然後焚香祈禱不會爆。

## 需求拆解 -- 客戶說的 vs 客戶要的

### 功能需求
- 支援多種通訊協議（MQTT, Modbus TCP, TCP Socket, HTTP Webhook 等）
- 統一的設備資料模型（不管什麼協議，對上層呈現一致的介面）
- 設備即插即用（新設備類型上線不需要改核心程式碼）
- 雙向控制（讀取感測器 + 控制致動器）

### 非功能需求
- 新設備類型的開發週期 < 1 天
- 核心系統零修改（加設備不動核心）
- 支援多品牌共存
- 即時數據更新（< 3 秒延遲）

## 架構長這樣

```mermaid
graph TB
    subgraph Core["Core System (immutable)"]
        DM["DeviceService"]
        CM["TransportManager"]
        EB["Event Dispatcher"]
        PM["PluginRegistry"]
        DAO["Storage Layer"]
    end

    subgraph Plugins["Device Plugins (swappable)"]
        P1["ModbusAdapter"]
        P2["MqttAdapter"]
        P3["HttpAdapter"]
        P4["SimulatorAdapter"]
        P5["..."]
    end

    subgraph Transports["Protocol Transports"]
        C1["Modbus Transport"]
        C2["MQTT Transport"]
        C3["TCP Transport"]
        C4["HTTP Transport"]
    end

    PM -->|"discover & load"| Plugins
    Plugins -->|"ControlHandler"| Transports
    Transports --> Devices["Physical Devices"]
    Plugins -->|"report_data()"| DM
    DM --> EB
    EB --> Listeners["Persistence / Rules / WebSocket / Push"]
```

### 核心設計：Plugin 介面（被砍到見骨的那種）

所有設備 Plugin 實作同一個介面。這個介面最後被砍到只剩三個方法 -- 但這可是拿血淚換來的。初版有十幾個方法，後面踩坑實錄會講那段精彩的故事：

```python
class DeviceAdapter(ABC):
    """設備適配器 — 每種設備類型實作一個"""

    @abstractmethod
    def get_name(self) -> str:
        """適配器名稱，例如 'modbus_hvac'"""

    @abstractmethod
    async def setup(self, device: Device, config: dict) -> None:
        """初始化設備連線，設定控制回調"""

    @abstractmethod
    async def teardown(self, device: Device) -> None:
        """斷開設備連線，清理資源"""
```

每個 Plugin 只做一件事：**把特定協議的設備翻譯成統一的 Device 模型**。就這樣。不多做，不少做。聽起來很簡單？是的，但我們花了好幾個版本才學會「少就是多」這個道理。

### 設備資料模型 -- 整個系統最值錢的那層抽象

```python
@dataclass
class Channel:
    """單一數據通道（一個感測器讀數或控制點）"""
    channel_id: str                # "temperature", "fan_speed"
    name: str                      # 顯示名稱
    channel_type: ChannelType      # ANALOG_IN, DIGITAL_OUT, ...
    current_value: Any = None      # 最新值
    transform: str | None = None   # 數學轉換公式 (e.g. "x * 0.1")
    on_control: Callable | None = None  # 控制回調 → 指向 Plugin

class ChannelType(Enum):
    ANALOG_IN = "ai"       # 類比輸入（溫度、濕度）
    ANALOG_OUT = "ao"      # 類比輸出（風速設定）
    DIGITAL_IN = "di"      # 數位輸入（開關狀態）
    DIGITAL_OUT = "do"     # 數位輸出（開關控制）
    TEXT = "text"           # 文字（設備狀態描述）

@dataclass
class Device:
    """一台設備的完整描述"""
    device_id: str
    name: str
    adapter_name: str              # 使用哪個 Plugin
    channels: dict[str, Channel]   # channel_id → Channel
    metadata: dict = field(default_factory=dict)  # 連線參數等
```

不管底層是 Modbus register 還是 MQTT JSON，上層看到的都是 Device + Channel。這層抽象是整個系統最有價值的東西 -- 上層的 UI、規則引擎、推播通知完全不需要知道底層在講什麼鬼協議。認真說，這大概是我們做過最正確的設計決定。

### 上行資料流（設備 → 系統）-- 資料怎麼從現場跑上來

```mermaid
graph LR
    Device["Physical Device"] -->|raw data| Transport["Transport<br/>(Modbus/MQTT/TCP)"]
    Transport --> Plugin["Device Adapter"]
    Plugin -->|"report_data()"| DS["DeviceService"]
    DS -->|"update_channel()"| CH["Channel"]
    CH -->|"dispatch(event)"| EB["Event Dispatcher"]
    EB --> Save["Persistence"]
    EB --> Rules["Rule Engine"]
    EB --> WS["WebSocket"]
    EB --> Push["Notification"]
```

**Plugin 收到原始數據後，工作意外地簡單（簡單到你會懷疑是不是漏了什麼）：**

```python
# Plugin 收到設備原始數據後，只需呼叫一個方法
async def on_device_data(self, device: Device, raw: bytes):
    parsed = self._parse_protocol(raw)  # 協議解析
    for channel_id, value in parsed.items():
        device_service.report_data(device.device_id, channel_id, value)

# DeviceService 負責後續處理
def report_data(self, device_id: str, channel_id: str, raw_value):
    channel = self.get_channel(device_id, channel_id)
    # 套用轉換公式
    value = self._apply_transform(raw_value, channel.transform)
    channel.current_value = value
    # 廣播事件
    self.dispatcher.emit(DataEvent(device_id, channel_id, value))
```

### 下行控制流（系統 → 設備）-- 怎麼叫設備做事

```mermaid
graph LR
    API["REST API"] -->|"set_value()"| CH["Channel"]
    CH -->|"on_control()"| Plugin["Device Adapter"]
    Plugin --> Transport["Transport"]
    Transport --> Device["Physical Device"]
    Device -.->|"回報新狀態"| Transport
```

**控制回調的解耦 -- 老實說，這招我們自己都覺得挺漂亮的：**

```python
# Channel 不知道自己屬於哪個 Plugin
# 它只知道有一個 on_control callback
channel.on_control = adapter.handle_control  # Plugin 註冊的

# 上層呼叫
channel.on_control(channel_id="fan_speed", value=1500)
  # → Plugin 翻譯成 Modbus: write_register(addr=4, value=1500)
  # → 或翻譯成 MQTT: publish("device/cmd", {"fan_speed": 1500})
```

Channel 完全不知道 Plugin 是誰、用什麼協議。它只管呼叫 callback，剩下的不關它的事。這種「我不想知道你是誰」的設計，在物件導向裡叫做解耦，在人際關係裡叫做冷漠，但在軟體架構裡這是美德。

## 關鍵設計決策 -- 每個選擇都有代價

| 決策 | 選擇 | 捨棄 | 理由 |
|------|------|------|------|
| Plugin 發現機制 | 目錄掃描自動載入 | 設定檔列舉 | 新 plugin 丟進去就生效，零設定 |
| 事件傳遞 | 中央 Event Dispatcher | 直接呼叫 | 解耦，多個 listener 互不影響 |
| 設備模型 | 統一 Device + Channel | 每種設備自己的 Model | 上層（UI、規則、推播）只需要理解一種模型 |
| 控制回調 | Callback function | 直接呼叫 Plugin | Channel 不知道 Plugin 是誰，完全解耦 |
| Transport 管理 | TransportManager 統一管理 | 每個 Plugin 自己建連線 | 連線複用、統一生命週期管理 |

## 踩坑實錄 -- 在酒吧講會比較好笑的那種

### 那個十幾個方法的 Plugin 介面（又名「好心做壞事」）

初版介面有十幾個方法。我們當時覺得自己很有遠見，什麼情況都考慮到了，介面寫得又完整又漂亮。

結果每次有人要加新設備類型，打開介面一看 -- 十幾個 abstract method 瞪著你，其中大概有八個跟你的設備完全無關。新同事的反應通常是沉默三秒鐘，然後問：「這些全部都要實作嗎？」

後來我們痛定思痛，把介面砍到只剩 3 個核心方法（`get_name`, `setup`, `teardown`），開發效率從 3 天降到半天。教訓學到了：介面設計不是越完整越好，是越小越好。你以為在「未雨綢繆」，其實是在「未雨製造麻煩」。有些方法我們加進去兩年了，從來沒有任何一個 Plugin 真的需要它。

### Channel 的 transform 公式 -- code smell 聞到隔壁去了

有些感測器回傳的是 raw ADC 值（0-4095），需要轉換成工程單位。最初的做法很直覺：在每個 Plugin 裡各自寫轉換邏輯。看起來沒什麼問題，直到某天我 code review 的時候發現同一個轉換公式 `raw * 0.1 - 40` 在五六個 Plugin 裡面出現了五六次。那個 code smell 濃到不用靜態分析工具都聞得到。

改成在 Channel 上掛 transform 表達式，Plugin 只管丟 raw 值，轉換由框架統一處理：

```python
# 以前：每個 Plugin 自己轉換
value = raw_adc * 0.1 - 40  # 每個 Plugin 都寫一遍

# 現在：Channel 設定 transform
channel.transform = "x * 0.1 - 40"  # 框架統一處理
```

### 管了數十個 Plugin 之後的血淚教訓

這些不是教科書上抄來的，是真的被 production 教訓過之後才記住的：

1. **Plugin 不要有狀態** -- 狀態放 Device/Channel，Plugin 只做翻譯。有狀態的 Plugin 是 debug 地獄的入口。我們曾經花了一整個下午追一個 bug，最後發現是某個 Plugin 偷偷存了一個 counter，然後在重啟後歸零。
2. **錯誤隔離** -- 一個 Plugin crash 不能影響其他設備。用 try/catch 包住每個 Plugin 呼叫，不包你就等著半夜被叫起來。我們學會這件事的方式？你猜對了，就是半夜被叫起來。
3. **版本管理** -- 每個 Plugin 有版本號，方便追蹤哪個客戶用哪個版本。不然出問題時你連要從哪裡開始查都不知道，只能在幾十個 Plugin 裡面玩大家來找碴。
4. **設定外部化** -- 設備的連線參數（IP、port、slave_id）放設定檔不放 code。寫死在 code 裡的那天，就是你開始懷疑人生的那天。我們曾經因為一個寫死的 IP 位址，在客戶現場花了兩小時才找到問題。兩小時。寫死一個 IP 只需要兩秒。

# 「感測器怎麼又離線了？」— 系統設計案例集

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[English](README.md)

一系列在生產環境中用血淚換來的系統設計案例。每個案例都附帶踩坑紀錄，證明這些東西真的上線跑過，而且真的壞過。

沒有 LeetCode，沒有白板題。只有真實場域裡，設備死活不配合時想出來的架構。

---

## 案例

| # | 案例 | 到底出了什麼事 |
|---|------|-------------|
| 1 | [多協議 IoT 設備管理平台](cases/01-multi-protocol-iot-platform.md) | 28 種設備、6 種協議。不做 Plugin 架構的話，人會先壞掉。 |
| 2 | [高併發事件路由系統](cases/02-event-routing-system.md) | 一條 queue、六個搶食的 consumer。Fan-out 救了場，file watcher 沒有。 |
| 3 | [AI Agent 安全控制實體設備](cases/03-ai-agent-device-control.md) | 讓 AI 控制馬達，會出什麼事？（很多事。） |
| 4 | [雙模式部署的 IoT 平台](cases/04-dual-deployment-iot-platform.md) | 「我們不信任你的雲。」好吧，同一套平台打包成單機版給你。 |

---

## 怎麼讀

每個案例遵循一致的結構：

1. **問題描述** — 有人說「這應該很簡單」的那個瞬間
2. **需求分析** — 他們真正需要的（vs 他們嘴上說的）
3. **架構方案** — 解決方案，附帶你看得懂的 Mermaid 圖
4. **設計取捨** — 每個決定都有代價，我們把兩面都寫出來
5. **實戰經驗** — 教科書不會教的部分，大多在凌晨兩點學會的

---

## 誰適合看這個

- 準備系統設計面試、但已經看膩「設計一個短網址服務」教學的工程師
- 曾經盯著 Modbus register 回傳 65535 發呆的 IoT 開發者
- 相信架構圖應該附帶戰場故事的人

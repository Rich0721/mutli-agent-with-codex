# Multi-Agent With Codex

這一個專案設計主要透過Codex完成由主代理人呼叫不同的子代理人，實現人與代理人間自動交付開發任務的流程，從系統設計到程式實作再到程式碼審查，實現開發工作的自動化。

![架構圖](./images/架構圖.png)

## Agents

代理人功能與模型設置如下表說明，`模型`與`推理程度`可根據相關toml檔案進行調整

| 代理人 | 功能 | 模型 | 推理程度 |
| --- | --- | --- | --- |
| [system-design-agent](.codex/agents/system-design-agent.toml) | 提供系統設計 | GPT-6.2 Sol | low |
| [programmer-agent](.codex/agents/programmer-agent.toml) | 程式實作 | gpt-6.1-terra | medium |
| [code-review-agent](.codex/agents/code-review-agent.toml) | 程式碼審查 | GPT-6.2 Sol | low |  

## Skills
根據自身需求可以調整相關技能，代理人會根據技能來執行對應的任務，技能包含程式撰寫規範，提高程式碼品質，撰寫測試案例，進行系統設計等。

## 實際應用情況

實際使用此方法開發的相關Repositories如下：
- [台灣高鐵查詢與訂票](https://github.com/Rich0721/thsr-using-mutli-agent-with-codex)



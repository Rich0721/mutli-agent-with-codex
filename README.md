# Multi-Agent

如果使用不同的AI供應商客製化自己需要的代理人，有一些架構上差異，例如Codex需要使用toml檔案來配置代理人的相關設定；Anthropic則是使用Markdown檔案來配置代理人的相關設定。因此這一個Repo的目標是先將不同的AI供應商的代理人配置方式個別整理到各自的資料夾中，以利後續思考如何整併成統一的多代理人架構。
所以相關的版控尚未以最統一的方式進行管理，例如Codex的代理人有自己的資料夾與配置方式，而Anthropic的代理人則有自己的資料夾與配置方式。

## 目標
本Repo的目標是讓開發者只需要提出需求，呼叫主代理人開始作業後，系統會自動協調不同的子代理人完成整個開發流程，從系統設計到程式實作再到程式碼審查，實現開發工作的自動化。

![架構圖](./images/架構圖.png)

## 資料夾結構
| 資料夾 | 說明 |
| --- | --- |
| by-codex | 存放使用Codex完成的代理人配置 |
| by-claude | 存放使用Claude完成的代理人配置 |


## Codex Agents
使用Codex完成的代理人執行任務放置在`by-codex`資料夾中，主要區分不同的AI供應商設計。

| 代理人 | 功能 | 模型 | 推理程度 |
| --- | --- | --- | --- |
| [system-design-agent](by-codex/agents/system-design-agent.toml) | 提供系統設計 | GPT-6.2 Sol | low |
| [programmer-agent](by-codex/agents/programmer-agent.toml) | 程式實作 | gpt-6.1-terra | medium |
| [code-review-agent](by-codex/agents/code-review-agent.toml) | 程式碼審查 | GPT-6.2 Sol | low |  

## Skills
Skills的相關寫法是最`統一`的架構，無論哪一個架構都是使用放在skills folders內，只是差異是會需要先放在`.codex/skills`或`.claude/skills`資料夾中。
待後續研究如何可以讓不同的AI供應商讀取技能配置路徑統一化。

## 實際應用情況

實際使用此方法開發的相關Repositories如下：
- [台灣高鐵查詢與訂票](https://github.com/Rich0721/thsr-using-mutli-agent)



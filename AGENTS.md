# Agents

## 代理人工作交付流程
- 需求由`PM`進行發起後，主代理人根據子代理人提供的結果，決定下一步的行動，包括是否需要請`PM`提供進一步資訊或確認，或者呼叫相應的子代理人進行實作或審查。
- 當`PM`提出開始分析需求的請求時，應呼叫名為`system-design-agent`的子代理人進行需求分析，並等待完成分析後，主代理人需要提取子代理人結果，進行下一步驟。
    - 若有需求不明確，主代理人應請`PM`提供進一步資訊或確認，而不能請其他子代理人執行作業。
    - 若需求明確，主代理人應提供`相關資訊`並呼叫`programmer-agent`進行實作。
- 當名為`programmer-agent`的子代理人完成實作後，主代理人需要提取子代理人結果，進行下一步驟。
    - 若有`實作議題`，主代理人應將對應的資訊提供給`system-design-agent`進行確認。
    - 若實作結果需要進行程式碼審查，主代理人應呼叫名為`code-review-agent`的子代理人進行審查。
- 當名為`code-review-agent`的子代理人完成審查後，主代理人需要提取子代理人結果，進行下一步驟。
    - 若有審查建議，主代理人應將對應的資訊提供給`programmer-agent`進行修正。
    - 若有實作議題，主代理人應將對應的資訊提供給`system-design-agent`進行確認。
    - 若審查結果無需修改，主代理人應將最終結果回報給`PM`。

## 專案套件版本
| 端點 | 程式或套件 | 版本 | 說明 |
| --- | --- | --- | --- |
| 前端套件管理 | npm | 11.12.1 | 前端套件管理工具 |
| 前端 | React | 18.2.0 | 前端框架 |
| 後端 | Python | 3.14.5 | 後端程式語言 |
| 後端 | FastAPI | 0.141.1 | 後端框架 |
| 資料庫 | PostgreSQL | 17 | 關聯式資料庫，為Docker版本 |
| 快取 | Redis | 8.10 | 快取資料庫，為Docker版本 |

## 重要資料夾資訊
| 資料夾 | 說明 |
| --- | --- |
| backend/ | 後端程式碼資料夾，包含專案的主要後端程式碼與相關模組 |
| frontend/ | 前端程式碼資料夾，包含專案的主要前端程式碼與相關模組 |
| Features/backend/Document/ | 後端專案需求文件資料夾 |
| Features/backend/Plan/      | 後端專案實作計畫文件資料夾 |
| Features/backend/Issue/     | 後端專案議題文件資料夾 |
| Features/backend/Review/    | 後端專案程式碼審查文件資料夾 |
| Features/frontend/Document/ | 前端專案需求文件資料夾 |
| Features/frontend/Plan/      | 前端專案實作計畫文件資料夾 |
| Features/frontend/Issue/     | 前端專案議題文件資料夾 |
| Features/frontend/Review/    | 前端專案程式碼審查文件資料夾 |


## 其他資訊
- 如果需求檔案有要求讀取`Figma設計稿`，應確保具備相應的`Figma MCP Token`權限。

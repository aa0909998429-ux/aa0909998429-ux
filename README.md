# Hi, I'm Kuan-Wei (Eric) Peng 👋

我是長庚大學資訊工程學系學生，主要關注 **AI Agent、系統整合、資料分析與互動式應用**。  
我喜歡把課堂概念做成能實際執行、測試與展示的作品，也會在文件中清楚區分已完成、待驗證與後續規劃。

## 精選專案

### 🚦 [AI 智慧交通號誌控制](https://github.com/aa0909998429-ux/traffic-agent-project)

以 SUMO 與 TraCI 建立 2×2 四路口模擬，比較固定號誌、單一 Agent 與多 Agent 協調控制。

- 建立一般、尖峰、事故與高左轉四種正式情境
- 完成 3 種控制方式 × 4 種情境 × 10 組亂數種子的 120 次實驗
- 網站可實際呼叫 SUMO，呈現排隊、通行率、切換次數與 Agent 決策紀錄
- 額外加入雨天與大型活動車流，作為互動式情境展示
- 目前採規則式自主 Agent；實驗結果顯示多 Agent 並非所有指標都一定較好

**技術：** Python · SUMO · TraCI · HTML · CSS · JavaScript

---

### 💊 [Smart Medicine Cabinet｜智慧藥櫃](https://github.com/aa0909998429-ux/Smart_Medicine_Cabinet)

以 Flutter 製作智慧藥櫃原型，整合中／日文 OCR、條碼掃描、SQLite 藥品搜尋、庫存與效期管理，以及重複有效成分提醒。

- 內建具來源與授權說明的 TFDA 藥品資料快照
- 支援庫存、服藥紀錄與 JSON 備份
- 透過 GitHub Actions 執行 analyze、test 與 debug APK build
- 專案僅供學習與原型展示，不宣稱提供醫療診斷

**技術：** Flutter · Dart · SQLite · Google ML Kit · GitHub Actions

---

### 🔐 [Taiwan PII Filter｜本地端個資過濾](https://github.com/aa0909998429-ux/tw-pii-filter)

在資料送往雲端 AI 前，先於本機偵測並去識別化臺灣常見個資，降低敏感資料外洩風險。

- 結合格式規則、檢核碼驗證、NER 與風險評分
- 規劃瀏覽器擴充與 AI coding agent API Proxy 兩種使用方式
- 僅使用合成測試資料，不收錄真實個資
- 團隊專案；我參與 Agent 防護、還原流程與系統整合

**技術：** Python · JavaScript · NLP · Browser Extension · API Proxy

---

### 🕸️ [Distributed Wikipedia TF-IDF](https://github.com/aa0909998429-ux/distributed-wikipedia-tfidf)

以 Docker Compose 建立分散式 Wikipedia 文字分析系統，透過多個 Python Worker 處理爬取、中文斷詞與 TF-IDF 關鍵字分析，並以 PHP 儀表板呈現結果。

**技術：** Python · Docker Compose · PHP · Jieba · TF-IDF

## 其他作品

| 專案 | 簡介 |
|---|---|
| [StockLens AI Agent](https://github.com/aa0909998429-ux/stocklens-ai-agent) | 可離線執行的股票 CSV 分析原型，計算報酬、波動度、最大回撤與移動平均，並保留工具呼叫紀錄。 |
| [Stock Prediction Dashboard](https://github.com/aa0909998429-ux/Stock-Prediction-Dashboard) | 使用 Flask 與 Shioaji API 製作台股分析儀表板。 |
| [Smart Weight Scale](https://github.com/aa0909998429-ux/Smart_Weight_Scale) | 使用 Python 與 Bleak 連接 BLE 智慧體重計並解析即時資料。 |
| [Future Crossroads](https://github.com/aa0909998429-ux/future-crossroads) | 讓使用者比較不同選擇、代價與下一步的互動式情境網站。 |

## 研究與團隊經驗

**Sarcopenia Skeletal Detection（私人專案）**  
與團隊製作結合凱比機器人、C922 攝影機與骨架分析的肌少症初步風險篩檢原型，定位為可行性研究而非醫療診斷。我主要負責系統整合、凱比互動、語音辨識、硬體連線測試與競賽文件；部分完整實機流程仍在驗證中。因專案涉及醫療個案資料，程式庫不公開。

## 技術工具

- **Languages：** Python · TypeScript · JavaScript · PHP · Dart · Solidity
- **Frameworks：** Flutter · Flask · Next.js · React · Express
- **AI / Data：** MediaPipe · Whisper · NER · TF-IDF · Jieba
- **Systems：** SUMO / TraCI · Docker · BLE · ADB · Git / GitHub

## Contact

- Email: [aa0909998429@gmail.com](mailto:aa0909998429@gmail.com)

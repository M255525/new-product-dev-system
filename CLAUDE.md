# new-product-dev-system — 新品開發系統化工作坊

單檔靜態網頁（`index.html`＋`data.js`＋`manual.html`＋PWA）。依課程簡報〈新品發展的系統化方法〉（`SynologyDrive/簡報資料/2025/輔仁大學/20251216_Amazon電商平台銷售策略制定.pptx`）把整套流程做成 10 步驟（0–9）互動工具：產品資料 → 評論優缺點（A02）→ 客戶痛點（C04）→ 產品五層次（PR01）→ 七種創新方法（L10_4）→ 3C（A4）→ 曼陀羅（L18）→ 五星檢核表 → 創新類型（連續／動態連續／非連續）→ 概念提案＋新產品開發七階段。2026-11-01 建立。

- 本機預覽 port **8846**（`.claude/launch.json` 的 `new-product-dev-system`）。
- 與 `new-product-strategy-studio`（五層次＋SWOT＋定價＋競品）分工：本工具＝課程的「評論→痛點→創新發想→提案」系統化流程。
- 已上線：repo `M255525/new-product-dev-system`，GitHub Pages（Actions workflow，push master 自動部署）<https://m255525.github.io/new-product-dev-system/>；visitor-badge `m255525.newproductdevsystem`。

## 架構重點
- `data.js` 是規則引擎唯一真實來源：16 個評論面向 `ASPECTS`（kw／fix／unmet／checks／facet）、情緒詞（`NEUTRALIZE` 先把「不錯、不會漏」等轉正面再計數）、8 類產品模板 `CATEGORIES`（客群、五層次、屬性、逆向假設、結構維度、腦力激盪）、強迫關係／全新情境素材、曼陀羅 8 面向、創新類型、開發七階段、5 個虛構範例。
- **關鍵字不要放單一常用字**：「重」會抓到「重複／減重」、「裝」抓到「包裝」、「設計」抓到「營養師設計」，都踩過。
- 引擎：`analyzeReviews`（五星評論按逗號拆子句、回饋整行判斷）→ `buildPains` → `buildLevels` → `buildMethods` → `buildC3` → `buildMandala` → `buildChecklist` → `buildProposal`，`ORDER`＋`rebuildFrom(k)` 依序重建；下游一律讀 `eff(k)`（AI 結果優先、否則規則式）。
- **AI（BYOK）**：`aiPromptFor(k)`＝課程提示詞＋「只輸出 JSON，結構同此範例」＋規則式結果當 schema；回傳用 `conform(rule, got)` 逐鍵型別對齊，缺鍵退回規則式。檢核表另外處理（重算 id）。重新按「開始分析」會清掉 AI、勾選與手動修改。
- 使用者手動狀態：`picks`（勾選構想，null＝預設前 3 個）、`mandEdit`（格子 key `面向_序號`）、`checks`（星數／完成／備註，key＝項目文字 hash）、`extraChecks`、`itype`、`road`、`propEdit`。
- 報告：`buildPrint()` 填 `#printReport`＋`@media print` 只印報告與 `#pdfWatermark`（馬克老師浮水印，`watermark-source.png` 480px 內嵌 base64，position:fixed 每頁重複）；`buildMd()` 下載 Markdown。⚙ 報告設定有姓名／學號／系所／組別（`settings.stuName/stuId/dept/group`，`idRows()` 只取有填的；舊 `author` 載入時自動搬到姓名），印在 PDF／Markdown 開頭表格；`downloadCert()` 用 Canvas 畫 1000×700 練習證明 PNG，印「產出時間 YYYY/MM/DD HH:mm:ss」（裝置時鐘，檔名 `練習證明_姓名_YYYYMMDD_HHmmss.png`）（`data-act="cert"`，報告設定與步驟 9 工具列都有；比照跨境電商工具練習證明做法，**刻意用圖檔不用 PDF**）。
- 儲存鍵前綴 `npdSys.`：settings／draft（自動保存）／projects（最多 40）／warned／setOpen／marquee。
- **貼網址自動填入**（2026-11-01 使用者要求）：步驟 0 `.urlcard`，`S.input.urlMe／urlComp` 各一個「🔗 自動填入」（`data-act="urlfill" data-k="me|comp|all"`）。`parseProductUrl()` 免金鑰辨識平台／幣別／網址裡的商品名；**momo 內建讀取已於 2026-11-25 移除（智財調整，不可恢復）**；有金鑰才用 `callLLMWeb()`（Claude web_fetch／Gemini url_context／OpenAI Responses web_search／OpenRouter web plugin）讀頁，prompt 規定讀不到填 null、評論只能抄頁面原句。`applyUrlData()` **只填空白欄位**、讀不到維持空白；幣別不同時售價留空、不換匯（`S.input.cur`，`curUnit()` 取代原本寫死的「元」）。類別用 `catFromText()` 對應 8 類，`S.catSet` 記錄類別是否已被使用者／範例／網址設定過（select 永遠有值，不能用空白判斷）。
- 網址區是 `<details id="urlCard">`（使用者要求收合讓版面精簡）：預設收合，展開狀態存 `npdSys.urlOpen`；summary 右側 `urlSummary()` 顯示已貼幾個網址／幾個欄位自動填入。
- **✨ 請 AI 補齊空白欄位**（`aiFillBlank()`）：不讀網頁，依已知資料推測 `blankFields()`，只補空白；評論是模擬資料（狀態列與手冊有寫）；沒金鑰時改為複製 `buildBlankPrompt()`。
- 來源標記 `S.src[欄位]`＝`'url'`（🔗 網址）／`'ai'`（✨ AI 推測），顯示在欄位標籤 `.srcb#b_欄位`；使用者改欄位時（input 事件）刪標記與 badge。
- **RWD**：≤980px 步驟列橫向捲動；≤700px 單欄、網址列改上下排（按鈕撐滿）、輸入框 16px 防 iOS 縮放、工具列按鈕兩欄、曼陀羅改清單。320／360／414／768／1024 皆驗證無水平捲動。
- **登入序號閘門（六件套第 6 件，2026-11-01）**：比照 ecommerce-competitor-analyzer。`#entryGate` 全螢幕擋住整個工具，script 在 `</body>` 前獨立 IIFE（`window.__npdGate`）。序號表＝共用試算表「跨境電商工具」（`1sUrMVQ7T3_JOG_vMY1peGWxxxbw8PTxbbXBhj2IPM6s`）分頁 **「新品開發系統化工作坊」**；表頭比對「序號／開始日期／結束日期」，12 個月；選填「人數限制」「目前登入人數」（只在登入當下把關，`renew:true` 背景重驗不踢人，40 分鐘逾時，pagehide sendBeacon 釋出）。後端 `gas/Code.js`（`SHEET_NAME` 固定、找不到分頁回 server_error，不退回第一個分頁），clasp scriptId `1D6FWEofMdrLN0aZRz3b-9XkmoUe8MWYIy0R8ftp17Y0QY3OFyGBETc7C`（`gas/.clasp.json` 不進版控）；改後端：`cd gas && clasp push --force && clasp deploy -i AKfycbxBO293elJaqDJczIOP2XYGdmFDlQXsK0bQ6Ye0q0gHeFYI14lJdmDXj3nV43GjPSA-SA`（更新既有部署，網址不變）。localStorage `npdEntrySerial`／`npdEntryClientId`（刻意不用 `npdSys.` 前綴，清除本機資料不會登出）。頂部 `#headcountChip`、⚙「🔐 登入序號」區（`#licBadge`／`#headcountBadge`／`#btnLogout`）。⚠ 純前端閘門，懂 DevTools 可移除遮罩（已知取捨）。測試時 mock `AKfycbxBO293` 的 fetch 並預設 `npdEntrySerial`。
- 標準配備：跑馬燈（工作區公告 GAS、滑鼠移入暫停；**必備、不可關閉**——⚙ 不提供開關，載入設定時強制 `marquee=true` 覆蓋舊存檔）、⚙ 常用設定（收合式＋關於本工具）、警語（頁面橫幅＋首訪彈窗）、manual.html#creator 完整版、PWA、visitor-badge。
- 測試掛鉤 `window._npd`。曼陀羅 ≤700px 改為清單版；導覽 ≤980px 變橫向捲動列。

## 驗證（2026-11-01，Python Playwright）
5 個範例都能分析、10 步驟渲染、勾選構想／換一批／星數／打勾／自訂項目／創新類型／提案修改／重整後保留、9 段提示詞、Markdown 與列印 PDF（5 頁）；360／414／768 無水平捲動；無 console 錯誤。AI 真實金鑰未測。網址填入以 mock（momo Worker 回應、Claude web_fetch 回應、頁面擋下、AI 補齊）驗證四種情境，真實網站未測。

## AI 備援
**AI 備援共用檔 `ai-backup.js`**（2026-12-30 加，正本在 `小工具/tool-scaffold/template/`，改正本後跑 `node ai-backup-sync.mjs --write`，不要直接改這份）：攔截送往 6 家 AI 官方網址的請求——停用的舊模型名稱自動換新、額度用完／忙碌／下架時換同一家其他模型（Gemini 都有免費額度的全試，其他家只往更便宜的換）、失敗時丟出中文原因與處理方法；要在其他程式之前載入。

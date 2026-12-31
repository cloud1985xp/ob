# Init

請在這個目錄下初始化一個 elixir + phoenix 專案，名稱：mayday (Mayday)
- 用最新穩定版本的 elixir + erlang otp (用 asdf 安裝)
- 用最新穩定版本的 phoenix + liveview + postgres
- 前端用 esbuild + tailwindcss + daisyui 為基礎
- 用 storybook 來做元件庫的定義預覽
- 可用 phoenix 內建的 user 登入系統先建立用戶機制
	- 但未來會裝自架的 OAuth 服務做 SSO (之後再討論&處理)

目前只做專案的初始化，若有任何不確定的問題請與我討論


# 進行業務功能實作

Mayday 我簡單將它定位為一鍵讓 Agent 代理執行 skill 的平台

角色包括
- 使用者，一般登入的 user，主要使用者
- 管理人員，後台的系統端管理人員，admin user

主要功能：
- 系統端管理人員會在平台上架許多不同功能的 Agent Skill 工具包
- 開放讓用戶使用 skill

每次執行，使用者要依該 skill 所需的資料，輸入參數或上傳檔案，按下執行
然後啟動 AI Agent 執行該 Skill，執行後將結果產出回傳給用戶

## 實作計畫

預計至少分成三個階段

### 一、AI Agent 運作機制
第一核心是 AI Agent 運作的機制
透過 ACP 啟動 agent 並與使用者端的操作介面程式交互
並在 Agent 啟動時，
- 建立獨自隔離的工作區
- 載入 skill (可能包括這次要執行的 skill 以及一些系統預設要有的 skill)
- 這個 Agent 啟動運行的環境配置是透過程式持續更新、維護、強化的
Agent 依收到的 prompt 去執行 skill 然後完成工作，回傳結果給 user

開發測試時，會使用系統端定義的 LLM Provider 與 API Token / Subscription Token
實際上線時，可能會同時允許：使用系統端 或 使用者自行提供的 Provider + Token
這部分保留彈性，視商業模式而定，例如：
- 有的 skill 開放直接使用，或
- 需要訂閱資格取得配額使用
- 或直接讓使用者自行設定 Token 使用

### 二、輸入輸出介面定義
第二部分是格式化的輸入與輸出
要簡化操作和減少錯誤，用戶不需要自己下 prompt 來啟動 Agent
而是每個 skill 上架時，需要先定義好 prompt template 和所需要輸入的參數
執行時將使用者輸入的參數用放進 template 做為 prompt 再呼叫 Agent
換言之，使用者其實不知道背後到底是不是 AI Agent 在做事
對用戶而言一樣只是填寫表單，背後完成一項工作而己
輸出的部分也是透過定義，讓 Agent 以符合輸出格式的產生結果
好讓得到的結果能再由程式以友善的表現端在頁面上呈現給用戶
例如 markdown 文件、產出檔案的下載、報表圖片…等

因此，使用者端執行的介面，會是依 Skill Setting 定義好好的表單
使用者只要從表單填寫資料(但如填日期'或上傳檔案)
程式再將對應的輸入放進 prompt template 產生 prompt text 來啟動 Agent 執行 skill

透過在 prompt 裡要求 Agent 輸出的格式
輸出端就是將 Agent 的產出視為一種 Artifact，可能是 markdown 文件、html 文件、pdf、或其他產出的附件檔等

這階段的重點在定義介面與格式
重點要設計一套定義的方式來表示如何「產生表單」、「產生輸出」
但針對現有加入的幾個 skill，依然是用程式寫死的輸入、輸出的定義

### 三、編輯管理工具
第三階段，實作讓使用者「管理」Skill 的功能
除了上傳 skill 之外
需要實作線上的編輯器/管理工具，讓系統營運人員可以自行編寫「輸入」的表單，
存成第二階段定義的介面
同理，輸出的部分也需要可以從管理功能直接設定這個 skill 產出的結果

到這裡的目標就是讓後台營運人員可以自行上架 skill：
- 上傳 skill 內容
- 定義 skill 的輸入表單 
- 定義 skill 的輸出格式

然後未來再開放讓各使用者也可以上架自己做的 skill


第一階段可以先實作 agent 層
輸入輸出先維持單純的 prompt 輸入，並直接輸出 agent 的回應內容

第二階段定義格式化的輸入、輸出
包括輸入端依 skill 設計表單，輸出端定義各種格式的輸出


## 技術
- LiveView 實作用戶互動網頁
- Oban 做非同步工作處理
- ACP (預計使用 arbor_acp 這個 package，請研究如何使用)
- Flame 做負載分散 (預計上線會使用 GKE + Autopilot)

前端框架一樣使用 Tailwindcss + daisyui + esbuild + lucide icon system 為基礎
若有其他需要確認的問題或建議也請提出

## 範例資料

目前已有三組預計要建立的 skill 工具，放在 @~/Downloads/mayday 路徑下，請參考


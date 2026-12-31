# Init

請在這個目錄下初始化一個 elixir + phoenix 專案，名稱：mayday (Mayday)
- 用最新穩定版本的 elixir + erlang otp (用 asdf 安裝)
- 用最新穩定版本的 phoenix + liveview + postgres
- 前端用 esbuild + tailwindcss + daisyui 為基礎
- 用 storybook 來做元件庫的定義預覽
- 可用 phoenix 內建的 user 登入系統先建立用戶機制
	- 但未來會裝自架的 OAuth 服務做 SSO (之後再討論&處理)

目前只做專案的初始化，若有任何不確定的問題請與我討論


# 功能實作

Mayday 我定位為讓 Agent 代理執行 skill 的平台

係上架一個 skill 工具

開放讓用戶使用 skill
每次執行，會依該 skill 的需要，輸入所需的參數、資料
啟動 AI Agent 執行該 Skill
將結果產出回傳給 用戶

第一是 AI Agent
透過 ACP 啟動 agent 並與使用者端的程式交互

再來是格式化的輸入
用戶不直接下 prompt 來跟啟動 agent
而是每個 skill 會設定好 prompt template
只有需要使用者輸入的部分用 placeholder 取代

而使用者端啟動的介面，仍會是依 template 設計好的表單
使用者只要從表單填寫(或上傳檔案)
程式再將對應的輸入放進 template 產生 prompt 來呼叫 agent 執行 skill

輸出端也

第一階段可以先實作 agent 層
輸入輸出
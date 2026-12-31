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

上架一個 skill 工具
開放讓用戶使用 skill
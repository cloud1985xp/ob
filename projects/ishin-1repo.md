# 1Repo 合併
## 背景
這個 repo 長期會 merge 上遊 (remote = jp) 的程式碼，再進行本專案(ishin-gl) 所需的國際版功能調整
可以參考 skill 理解過去 merge upstream 的流程與作法

## 目的
我想要開始將 gl 版本的變動，拆分成 branch 發送 pr merge 回 jp 的版本 (過去已經)

- 用環境變數 ISHIN_GL=true 來區分 gl 或 jp 版本
	- 在 app 層可用 OneRepo.gl? , OneRepo.jp? 來判斷
- 所有 merge 回去的修改不可破壞 jp 原版的功能，在支援雙版本情況要用  ISHIN_GL 來控制切換
- GL 特有的 rspec 測試案例用 :gl tag 標記，

## 作法
請先比較 gl 與 jp 的 `master` branch 的差異，排除掉
- db/fixtures
- config/globalization/models
- 其他(你判斷)

先仔細理解目前 gl 與 jp 的差異
將差異規劃拆分成多個變動範圍：
- 依相關的功能且最小可運作範圍拆分
	- 可依相依性堆疊，但盡量清楚且避免太多層
- 對受影響的地方，補上 rspec gl 的測試
	- 若有需要也補上原 jp 版的測試
- 若有寫在程式碼中的日文字串，盡量改用 i18n 處理
	- admin 端的部分優先度比較低，甚至可以不處理

注意：日後 gl(本地) 與 jp (remote) 的 master 仍會繼續更新，之後會需要持續比對

詳細分析差異內容後，先擬定拆分變動範圍的計畫，提出與我討論
討論後再決定下一步

## 20261201
第一次產報告 (jp v6.7.0 vs gl v6.7.0)
差分合回計畫：
https://claude.ai/artifact/6sQvq2WdPXjBNFLHUMe7fC?sk=1_RpmOSwdji2iTVSr03X4Q

比較嚴重要確認
先 GL 內確認
- funds_transfer_log: gl 現狀
- device token 錯誤: client 現在是看哪個 error code?
	- `device_token_error` → `illegal_device_token_error`？
- Admin SAML Role 映射
	- GL 應設法改成跟 jp 一樣吃 saml 的 role 屬性？
- ExceptionsController 與 ApiRequestLogger
	- GL 在 production 關掉例外 log、縮小 request log 上限，可能是成本或量的考量。
- docker-build.sh 與 permission_table
	- 是否先改成跟 jp 一致
- GL 裡已有的 bug
	- line/bnid view、capy JS、ADJUST dotenv、sqlite.rake 的 I18n、captcha 的 nil ENV、頂層方法、spec tag，共 8 處。


直接與 JP 確認
- gasha rate 網頁 -> 後面 6.8 好像也有修改
	- 若在 v6.8 jp 就直接改完，那這項就可以略過
- Timezonization jp 要不要直接關閉這項功能，等於 OneRepo.gl 才啟用

- Popup#contents gl 另外加的，為了讓 popup 也可以產生 by user 的資料 (Redirectable)
	- 確認 jp 要不要也 merge 這個功能
	- 目前先用 Gate 處理 (#9)
- 

其他
- master_load 平行化
	- 應該可以並存，

- locales (message / models / views ..etc) 可以考慮不用 merge 回 jp，
	- 基本上都是新檔，不會有 conflict
	- jp 不需載入這些 locales
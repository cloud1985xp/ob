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
	- GL 關掉例外 log、縮小 request log 上限，可能是成本或量的考量。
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
- **master_load** 平行化
	- 應該可以並存，

- locales (message / models / views ..etc) 可以考慮不用 merge 回 jp，
	- 基本上都是新檔，不會有 conflict
	- jp 不需載入這些 locales
- check-master 的寫法能怎麼優化
	- -> 有些類似情況目前會用 Gate，但可以考慮用 settings 決定要不要開啟？
		- 例如 gl 多加了 iap product cheker
		- 例如 gl 要關掉 check_status 裡的 fangate 



# 必 merge
- master_load
- timezonization

# 12/7 JP Discussion


JP 在 Slack 提出的點：

```
- From the JP side, it’s still somewhat unclear which items we should prioritize. If the GL team already has some ideas about this, it would be helpful to hear them.
  
- We’d also like to revisit the goals and expected benefits of 1Repo, as these have become somewhat unclear over time.
  - As part of this, we’d like to discuss whether it makes sense to continue the 1Repo effort on an ongoing basis, or to integrate only the necessary changes as a one-time effort.
```

我方的觀點：

一、是否仍要繼續 1repo 合併、帶來的益處？

1. GL SE 方明確有感受到經過 1repo 後，明顯對 GL Side 在 merge 版本作業上順暢很多
	1. conflict 減少了很多
	2. 許多新功能或修改到的地方，感謝 JP SE 會更考慮到  GL 端的情況或預先幫 GL 作好配置，GL 在 merge 後能更清楚知道那些地方可能需要 GL去更改設定
2. 當然也可以接受，只合併需要的部分。


二、 GL 認為比較希望可以合併的部分

A: master_load  相關的程式
因為這段 GL 調整的內容比較大，主要是 GL 是六語言，所以有作平行處理
但程式碼的變動會直接多了一層縮排
因而 master_load 的程式碼一旦有修改，解衝突相對就比較麻煩
而平行6語言處理對 JP (單語言) 應該影響不大

B. Timezonization 的功能
這部分想了解 JP 的狀況
就我們理解這個功能當初 jp 就是為 GL 開發，但其實 jp 並沒有啟用
後來 GL 作了滿大的修改，希望可以回到 JP 但 JP 若可以的話直接關掉它


C. 有關合併計畫中，能夠透過「放到 Settings」裡的部分(2、12、22、32)

D. 其他項目待討論
但 GL 目前打算分成
- 有一些 GL 可以直接修掉，盡量改回跟 JP 一致
- 有一些建議 JP 也可以採用的變動
- 有一些仍維持用判斷 1Repo.gl? or 1Repo.jp? 來走分支

### 簡報
https://claude.ai/artifact/YQS9jijzDvxXKAMg1rWgsK?sk=ERYTYuewMRrL8EQmVq-A4w

## 會議結論

1. Settings 和 GENERIC 的修改，大多可以直接發 pr 給 jp
2. GATE 的部分，也是 GL 主動改好後發 PR 到 JP，但 GL 這可以先把會影響的範圍列出來請 jp 看看排程上有沒有什麼要注意的 \(考慮會不會 jp 未來也有相關的修改\)
3. 目前目標都先放在 `v6.9.0` \(freeza\)，若有情況再調整
4. master\_load 可以先做進入端的六語言平行的調整，但後面 jp & gl 各走自己的路的作法，還是希望有朝一日可以整合，不過這可能會也需要跟 gl planner 確定使用上會不會要調整
5. Timezonization 的功能，目前算在對象外，因為 jp 那邊公告組也有計畫導入類似功能，但目前仍在規劃討論中

目前 PR 可以直接用JP server eng的tag
> 以v6.9.0為目標，全部都發給v6.9.0的環境＆負責人看能對應哪些都對應進去，其他來不及的就在往後放

另 JP 也提出日後 GL 在做版更時
若及早發現有需要調整的，也可以盡快在當個版本發 PR 給 jp 合併回 upstream

訊息紀錄：https://docs.google.com/spreadsheets/d/1pxvtQidBk-Bj9g5WNFbqPWHS_0wef8JW420MrXRqEUg/edit?gid=1671326860#gid=1671326860

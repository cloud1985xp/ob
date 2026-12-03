# 更新 Translation Source Admin

一、調整 show 頁面
目前進到 show 頁面預設就是連到 source string 這個子頁面
但載入 source string 會拖慢速度
我想改成預設是另一個簡單的 summary 頁，要瀏覽 source string 時再點擊 source string 的頁籤

二、增加 segmentation rules 管理
目前 show 頁面裡有 segmentation rules 的子頁面，會列出 rules
這邊要加上可以新增/修改/刪除 segmentation rule
請實作這項功能

追加修改：
三、優化 Translation Sources 列表
可參考目前 /subjects 的作法，主要包括
- 查詢 namespace + property 的作法，改成 string 欄位，並自動依「.」 判斷比對 namespace 或 namespace + property
	- 其他篩選條件保留
- 在 full name 旁加一個 edit 的 icon 連去 edit 頁面
	- 移除 view 和 edit 的按鈕	- 
- 移除 delete 按鈕，移到 show 頁面右上方的 page action，要有 confirmation 才執行 delete
- Enabled, Ingestion 等資訊合併到 Full Name 欄，獨立一行排列顯示
- Translation strategy 欄用和 /subjects 頁列表一樣的呈現方式 (共用 component)
	- 所以 pattern 欄會合併進 translation strategy
- Associated Glossary 維持現在呈現，要可以一眼看清有哪些，但改成依文字排序


# 重新設計 UI

我要搭配 claude design 來重新設計整個 application 的視覺與介面
請基於以下需求幫我完成委託 claude design 進行作業

## 基本 layout 調整
將主選單移到上方 navbar，選項用 dropdown 向下展開
有些功能在進入後，才會再採用有左側欄的頁面 layout (後面說明)

## 重整選單
調整選單結構如下：
- Dashboard
- Database
	- Subjects
	- Masterdata
	- Glossary
- Operation
	- Source Documents
	- Packages
	- Export
	- Import
- Tools
	- Reviews
	- Corrections
	- Translation Batches
- Management (原本的 settings)
	- Trainings
	- Translation Sources
	- Source Strings
	- Kotoba Models
	- LLM Usage
- Dev (另增加的項目，放仍在開發測試中的功能)
	- Agents
	- Evaluations
	- Search

## 重新設計 UI / Layout / Components
基於前述的調整，我需要整合用 claude code 來重新設計整個專案的設計
包括 配色視覺定義、基礎元件、各項功能項面、共用元件等

我列出幾個明確主題的需求：

### 一、基礎元件
包括像是選單、breadcrumb、page action buttons、row action buttons
各種表單元件、篩選器等

### 二、兩階段資訊顯示的頁面
像是 Masterdata, Glossary 這類功能，會有「先選擇 namespace」，再顯示列表的兩層
我想做成有左側 sidebar 選單先選擇 namespace，右方顯示資料列表：

- 左側列表有 text field 可以快速篩選 namespace
- 右方列表畫面，有 breadcrumb、page header、資料 table
- 有篩選/搜尋功能

這樣的頁面 layout 需要被設計

### 三、關鍵元件
有一些屬於這個 app 的重要 ui 元件，會在多個地方使用，我特別提出來：
#### TextContent
用來顯示 翻譯(包括原文) 文字
同時有單行或多行
顯示要完全維持原本文字的格式，不自動換行
也要避免掉因 lint format 造成 html 內容的起始空白
用到的地方很多，包括
- glossary/masterdata 的資料列裡的各語言文字內容
- export 的結果，也會顯示各語言的內容，也要替換成統一的組件
- source document，parse 完後的結果(原文)，也屬於文字內容
- packages 顯示的原文和譯文
- translation batch / corrections 的內容
- translation source 下的 source strings 或直接瀏覽 source strings，顯示的內容

目前現有許多不同的實作方式，像是：
- package_translation_card 裡的顯示內容
- glossary_live/index.html.heex 裡直接輸出的寫法
- 以及套用 .whitespace-pre-wrap 樣式的作法

此外，要對這個組件加上「可以點擊直接複製內文」的功能
#### TranslationSource (Subject) Card
目前沒有這個元件，會需要增加
主要是有許多頁面會同時列出多個 translation source 下的資料的巢狀資訊
例如在 package 裡，有多個 translation sources 的資料列
目前是用類似 tab 頁來呈現
但使用者在這裡會需要可以觀看關於 translation source 的資訊，主要包括它的 translation strategy 的內容，用哪種 strategy、用哪種 model、有哪些 pattern、關聯哪些 glossaries
(可參考 /subjects 裡的資料列的資訊)
所以我想定義 SubjectCard，可以在 translation source 被點擊或滑過時，show 出 subject card

### JobLog 
多個情境會有「長時間執行的背景工作」會讓使用等候，並在畫面上印出 log 紀錄
這個目前應該已經有共用元件，請考慮為它優化視覺設計


### 四、特別功能頁
有幾個功能的資訊比較複雜，例如 packages、reviews
請依這個些功能現有的內容、操作需求，產生要 claude design 進行設計的規劃
並設計獨立的頁面版型給我確認

### 五、基本的 CRUD 
Settings (Management) 下的功能，基本會有
- 列表頁 (帶有搜尋/篩選)
- 瀏覽頁
- 新增/編輯的表單頁

## 其他注意
- dev 下的功能 (agent、evaluation、search)，可先不特別設計，先套用基本的 CRUD 的基本樣式即可
- 此次目標只做視覺/UI的改善，切記不可以影響所有現有的功能運作
- 可以擅用 ui-ux-pro-max 的 skill 來強化你的設計規劃

## 目標
請詳細了解現有專案的功能、常見ui元件 pattern
建立一份可以讓 claude design 進行完整提案的規格，
並指引我向 claude design 合作進行這項作業




# 同步 Jenkins GPU Status

原因：
當 Jenkins 正在進行 model training (gpu 使用率高)時
會無法進行其他工作 (ex: 執行翻譯、再進行別的 training)
但目前 rosetta 端並不會知道 jenkins 端的狀態，所以使用者仍有可能執行動作
造成長期等候或是得到 jenkins job 失敗

目標
在 rosetta 端增加一模組
會用 jenkins token 去呼叫 https://jenkins.dev.ishin.global/job/kotoba-gpu-usage/lastSuccessfulBuild/artifact/gpu-usage.json 這個 artifact 取得 json 結果，例如：

```
{
  "host": "prophet",
  "checked_at": "2026-11-10T08:39:08Z",
  "gpus": [
    {
      "index": 0,
      "name": "NVIDIA GeForce RTX 4090",
      "memory_total_mib": 24564,
      "memory_used_mib": 1,
      "memory_free_mib": 23994,
      "utilization_pct": 0
    }
  ],
  "processes": [],
  "unattributed_mib": 1,
  "running_training": []
}
```

來得到目前的 gpu (index = 0) 的可用記憶體量
用來判斷該 host 目前是否處於忙錄狀態： free memory < 50%

如果 jenkins 處於忙錄狀態
會在

- packages 功能
- training 功能

的頁面上，顯示一個 warning 的 component，讓用戶知道目前 jenkins 正處於忙碌狀態

可以加入一個排程，每 10 分鐘去更新一次 jenkins gpu status 的資訊

請先評估需求，擬定實作計畫，再開始進行
若有建議或問題請提出討論

??
在 Package 下載 excel 時，各版本的選項附上版本差異的詳細說明

# UI Update 1113

請依以下需求進行修改：
## HTML Title 會隨著頁面變化
- 請讓 HTML 頁面的 Title 元素，隨著當下正在瀏覽的頁面變化，依目前在主選單所屬的選項，例如 Rosetta - Packages, Rosetta - Subjects, Rosetta - Masterdata
- 且當 環境變數 ENVIRONMENT != production 且不為空時，會在 title 前加上 [#{ENVIRONMENT}] 的標記
## Packages List
- 列表同時顯示該 package 包含的 namespace + property (document subject 的 scheme 與 columns)
	- ex: mission `name` `description`, passive_skill_sets `itemized_description`
## Subjects List
- index 列表的 glossaries 欄，要可以展開列出所有的 glossary name
## Source Strings List
包括 `Admin -> Source Strings` 與 `Admin -> Translation Source -> SourceSrings`
調整成像瀏覽 package (processed) 時的列表一樣：
- 有凍結 header 的效果
- 有凍結 column 的效果：固定住前兩欄 (identifier 和 原文內容)
- 各語言文字的顯示方式，依照 /translations/masterdata/:namespace 頁面的格式
	- 支援切換「自動換行」、「顯示空白」
- 點擊資料列會連到 admin/source_strings/:id
	- admin/source_strings/:id 目前點擊會發生錯誤，也請修正

## identifier 欄：
將各項面顯示 identifier 欄
- 都調整成固定寬度 (20個半形字元)
- 超出寬度的內容自動截斷


# Update Export Function

更新現有的 exports 功能
增加 mode 欄位，來代表不同的匯出行為

## Masterdata 模式
原本的匯出功能命名為 :masterdata 模式，並設成預設值
它會參照設定的 googlesheet 的內容：
- 依每個 worksheet 當作 namespace，每一列的指定欄當作 property
- 然後用資料列裡的 id 或 ja 原文，來查找翻譯
- 將結果送回 googlesheet

## Glossary 模式
然後要另加一個模式 :glossary
- 建立 export 時可以設定 googlesheet 和 subject_names
	- 新增欄位 metadata 用 json 將 subject_names 存在裡面
- 每個 subject name 格式會是 {namespace}.{property} 或 {namespace}
	- 若沒有 property，表示 property = "value"
- 建立時會檢查是不是所有 subject names 都有對應的 translation source，若有無法對應的，則不允許建立

glossary mode 執行時就會將 subject_names 的 namespace + property 去找對應的 translation source
然後將該 ts 下的 source_strings 且 purposes 有 :glossary 的 source string content 與 translations
全部寫入 googlesheet 中
- 用 subject name 當作 sheet name
- 輸出 ja 原文 + all support languages 的譯文
- 執行時若發現 subject name 找不到 translation source 時
	- 仍建立 worksheet 但內容即為訊息告知找不到對應的 translation source

所以原本的 export 瀏覽畫面就要因 mode 而有不同的流程顯示

當 mode = :masterdata，依原本的設計跑完流程
當 mode = :glossary，一開始建立完是 pending 狀態，可以呼叫 start action
- start action 呼叫 enqueue_job，將狀態切為 in_progress，並將 Oban worker 建立
- worker 呼叫 process function，因 mode 是 glossary 而走新建立的處理路徑，
	- 過程中寫入 job log，反應在 export show 的畫面中
	- 完成後將 export 的狀態設為 completed
- 結果只紀錄匯出的時間、多少資料量，不真的將匯出的資料寫入 export 裡
	- 畫面顯示匯出的 ts 與資料量、時間

## 修改 Export 的表單
Export 的新增/編輯表單
會需要增加選擇 mode 的欄位 (radio button)
選擇了 mode，要動態調整欄位，出現 / 隱藏 subject names 的輸入欄位


開發時，務必確保原本的 masterdata 模式，所有行為/功能不應受影響
若有問題或建議，請提出討論

## 增加 Export API
實作增加   exports 的 API (ex: Api.ExportController)：支援
1. 建立 export
	1. name 若是空值自動用 timestamp (yyyymmdd_hhiiss)
	2. subject names 參數改成陣列
		1. 一樣檢查若有 subject name 不合法就回傳錯誤
	3. 建立成功後直接 enqueue 進行
	4. 建立成功回傳 export 的 id 和基本屬性，包括
		1. mode
		2. googlesheet_id
		3. 若 mode 是 glossary，回傳 subject_names
2. 查詢 export (show)
	1. get 依 id 取得
	2. 回傳 基本屬性和狀態
		1. 若狀態為 completed 且 mode 是 glossary 回傳匯出數量的 summary


# TODO

## Unify Number Format

請調整 NumberFormat 產生的數字格式規則，依照以下需求

要是 id 類型 例如 card_id: xxxx 這種，一律純數字
其他要依照語言進調整：

ZH-TW
- 一律純數字，ex: `1000`, `10000`

DE:
- 5位數以上，用 "." ，ex: `10.000` , `100.000`
- 4位數用純數字，ex: `1000`

ES
- 5位數以上，用空格 " " ， ex: `10 000`
- 4位數字純數字，ex: `1000`

KO
- 4位數以上，用 "," ，ex: `1,000`, `10,000`

EN
- 5位數以上，用 "," ，ex: `10,000`
- 4位數用純數字，ex: `1000`

FR
- 預設純數字，ex: `1000`, `10000`
- 但當是以下 subjects 時用 空格，ex: `1 000`, `10 000`

```
achievements.description
achievements.name
enemy_skills.description
equipment_skill_items.description
jukebox_unlock_conditions.description
missions.description
missions.name
missions.panel_name
```

# discussion
1. 省略版 -> 規則待 LQA 確認
2. export 時，同 id 日文不同 在 google sheet 上標顏色
3. 正在做資料翻譯(export) 被被改  發通知
4. mission 快速依 panel name 有無資料選取分包
5. transform加上規則時區 JST 轉 CST -> 要等 edward 給 scope (哪些 table 欄位)
6. 產export 時用到的翻譯分佈在哪些翻譯包
7. 翻譯包輸出 直接資料夾


Hi @edward 
上週的討論，我列出需要請你補齊資料的部分

一、關於「新一般版」
需要完整規則，哪些情況要被保留或省略
-> 目前己知，同 table 裡某個 id，若全部欄位都是既有資料(canonical) 時才省略，否則保留
是否有其他規則想要在新一般版中省略，請補充
(但這跟後面工程師有個提案可能有點相關，參考後面說明)

補充: 省略版(= 舊一般版)
只要是既有資料翻譯就省略 (不同管同 id 的其他欄位)

二、轉換內容時區JST to CST
需要提供：哪些 table / 欄位 要加上這個轉換處理

三、產出翻譯包改為 google sheet 格式 (原本 excel)
要決定產出的 googlesheet 要放在哪裡、需不需要開 folder

另外我們想問能不能輸出 googlesheet 就不要管顏色樣式了
讓 Rosetta 只負責輸出資料
調整 sheet 樣式那些，可以用 app script 自動化處理
這樣你們隨時想調格式也可以改 (或 Akash 那邊好像有 mikoto 的腳本可以用)
如何？


*另外 Engineer 經過討論後，想提出的一個建議*

在產生 translation diff (jenkins job) 時，就將產出拆分成兩個版本:
> a. 送審版
> b. 不送審版

直接設立一些規則來區分 送審 or 不送審，
例如目前已知：
- mission 當該資料屬於 CP Mission 時的欄位
- 內容是 json 的欄位 (ex: active_skills.efficacy_values)
- 可以再擴充更多規則來判斷

跑一次 diff jenkins job 後，產出直接變成兩份不同的 GoogleSheet

這樣 Edward 在 Rosetta 做資料時直接當作兩份 DocumentSource: dA, dB 來處理
分別將資料表拆成不同的翻譯包
- dA (要送審的)
	- package_others
	- package_master
	- package_character
	- ...
- dB(不送審的)
	- package_no_submission
	- ...不確定，可能只需要做成一包

這樣只要把 dA 做出來的翻譯包們，提供給 LQA 跑送審流程
dB 做出來的翻譯包就走自己的處理流程，(處理完放進 05 資料夾？)

所以呼應前面說的「新一般版」，
有些資料若在 Jenkins 跑 diff 階段就有規則可以決定不用給 LQA，就可以直接進「不送審版」
(但要到查找既有翻譯時才能決定的情況，就還是要保留在送審版，讓 Rosetta 決定)

再進階一步，可以再設立規則拆分成第三個： `c. 不翻譯版` 
這樣這些資料就也不用進到 Rosetta
例如你有跟 Akash 提過的：屬於 mission rewards 的 Achievement -> 不需要翻譯

Recap:
上面的 一、二、三要請你再提供資料/確認
然後討論看看你們覺得 translation diff 結果分成: 送審版、不送審  (+ 不翻譯版)  這個方案如何



## Grammar Pattern

我想開始實作另一種 pattern： grammar (相較於 n1 pattern, number format)
它和 n1 pattern 有點類似，主要是多支援了被定義在 glossary 裡的詞字，要抽成佔位符，可被替換成對應的翻譯

在原文裡可以有 glossary 和 數字 可被抽成 佔位符/變數
例如

> 「最強を超える超絶覚醒」
ステージ2 SUPERを条件付きクリアA

裡的 `最強を超える超絶覚醒` 是 glossary (subject = areas.name)
`2` 是數字

normalize 後，變成一條 formatted_string 像是

> 「{{glossary:areas.name}}」
ステージ{{n}} SUPERを条件付きクリアA

以及它的 formatted_translated_strings

註：
- glossary 格位或 數字個位 都可以有多個，但 glossary 格位至少有1個，數字格位可以0個
- glossary 格位會是哪些 subjects 就看該 translation_source 設定的 glossaries 是哪些


當要翻譯時(推論)，例如輸入原文是

> 「暴虐非道の銀河戦士」
ステージ2 SUPERを条件付きクリアA

normalize 後，會跟前面是同樣的 pattern，db 裡的 formatted string
就套用相樣的 formatted string 與 translations
並把對應的 glossary (areas.name)翻譯 和數字代換回去

這個 pattern module
要可以整合進 TranslationPipeline 裡，像 N1 Pattern 一樣被使用來做 PatternStage 的翻譯
也就是 TranslationSource 的 PatternStrategies 被設定成 :grammar 時，會用這種 Pattern 來處理

實作這個 pattern 後
我會需要可以在 admin/translation_sources/:id 下，在 formatted  strings 頁籤下

- 按一個按鈕執行重建 formatted_string
	- 可以參考呼叫 Patterns.process_n1_pattern_formations
- 可有測試輸入一段文字，normalize 後
	- 查找符合的 pattern(formatted_string) 和 glossary
		- 若有符合的，預覽翻譯的結果
		- 若不符合，回覆 pattern 不符 或 glossary 找不到
- 上述兩個功能照理說可以同時 grammar 和 n1 pattern 都可以使用

請詳細理解需求後，規畫實作計畫
若有問題或建議，請提出討論


優化 package translation

現在跑 package full translation (with ai translation)
會花很長的時間，至少有以下2個問題

一、主 pod 若掛掉，
- 連後產生的 pod 也會受影響嗎 <- 請確認
- oban process 會被停掉 <- 我觀察到是這樣

會造成 package translation 的工作跑不出結果

二、log
目前 package translation 會再啟動 translation batch
又有可會再啟動 correction
但在 package#show 的頁面，job log 並不會出現 translation batch 和 correction run 的狀況
是否能優化這個問題

將 package 跟 translation batch、correction run 建立起關聯
例如加上 trigger by polymorphic association，讓 package#show 裡道要抓哪些 translation batch、correction run 的 log？

甚至最好可以在 package processing 的畫面，直接看到與 translation batch、correction run 的關係，並直接顯示到進度與狀況，讓使用者可以掌握到狀況

另外就是剛才提到的，將 Package 跑 translation 的工作也改成用 FLAME 啟動

請幫我調查評估，規劃修改的計劃


## 實作 Newlines Correction

接下來要實作 Newlines Correction

原則上運行方式與 GlossaryCorrection 類似
需要對 Prompts Purpose 多增加一種類型：newlines_correction
並且 Newlines Correction 一樣會有一組預設的 prompt

這個 prompt 的內容主要目的是：
因為 mt5 翻譯的結果會去掉所有換行
所以要讓 LLM 參考原文的換行結果，在譯文裡對應的地方加上換行，盡量符合原文的結構
並且切記 `不能修改譯文的語意或任何詞字`、`只做換行的調整`
請幫我設計好這個共用的預設 prompt
(一樣，使用者還是可以透過 translation source 的 prompt management 去自訂特定的 prompt for newlines correction)

Newlines Corrector 在執行時，會先判斷
- 如果原文沒有任何換行，就略過 (維持譯文結果)
- 如果原文有包含任何換行，就需要進行校正

請先了解現行 Corrector / Correction 的運作方式
來規劃 Newlines Corrector 的實作計

若有任何問題或建議請提出討論

## 實作 Time format Transformer

在 Transformer (Rosetta.Translations.Transformer) 裡增加一種轉換
當 namespace.property 是以下組合時
```
treasure_items.description 
special_items.description 
missions.description
```

需要對內文進行轉換
- 只需要 normalize，不需要 denormalize，目的是 source document 進來後要經過轉換，輸出回 package時不需要再轉回來

內文轉換是將原文裡可能出現的日期時間，進行時區轉換
原文的日期時間格式例如：

> 10/14(火)23:59 

代表的會是 JST 的時間，需要被轉換成 Taipei (CST) 時區 (UTC+8)，並自動補上年份

> 2025/10/14 22:59 CST

其中年份要用當下的時間自動判斷，
預設用當下的年份，但如果該日期在當下年份，會是過去時間的話，就要把年份 +1

例如現在當下時間是 2026/11/26
若原文的日期是 1/14，那轉換後的日期就會是 2027/1/14
若原文的日期是 12/21，那轉換後的日期就會是 2026/1/14

另外是日期與時間的格式
日期是不補零的格式，例如 2026/1/3 不是 2026/01/03
而時間是要補零的 24小時製，例如 23:59, 03:59，不需要秒數

請詳細理解上述規則需求，規劃實作
可以考慮是否要重構 Rosetta.Translations.Transformer module，方便未來擴充/管理更多的轉換邏輯

請評估後規劃實作計畫
若有問題或建議請提出



## 更新翻譯包瀏覽功能

我要對翻譯包瀏覽功能進行更新，即 `/miles/packages/:id`
對已 processed 的 package，在瀏覽和輸出時的功能
### 現況
目前翻譯包 (Packages) 的輸出功能，可以選擇要輸出的版本，目前有

- standard (一般版): 輸出包括「未翻譯」、「部分既有翻譯」、「自動翻譯」、「用 pattern 格式翻譯」，排除「各語言都是既有翻譯」的 term
- simple(精簡版): 只輸出自動翻譯的版本
- full(完整版): 輸出所有資料
- source_only(完整版不含翻譯): 輸出所有，但把翻譯資料移除

並且，這只有在輸出成 excel 的時候，才能選擇版本

### 修改目標

#### 一、拆開「資料版本」與「預覽」和「輸出」

原本是在輸出 excel 時才選版本
但現在調整成在網頁上「預覽」時也可以瀏覽不同的版本」

#### 二、修改資料篩選的行為

在產生資料供預覽或輸出時，增加以下幾個過濾行為
注：過濾行為都是限定在同個 subject(scheme + property) 範圍裡

A:「整組既有翻譯」
除了現有的「一個 term 的六語言全是既有翻譯」，需增加一種是「先用 identifier 分組」，該組裡的所有 term 都是「全既有翻譯」時才將該組的所有 terms 過濾掉，換句話說，如果該組裡有任一個 term 不是「全既有翻譯」，則該組的所有 terms 都要被保留

B: 排除完全相同的資料
會放在最後的篩選，將最後的結果，排除文字全完全相同的資料，即：
當原文與各語言翻譯完全相同時，只保留一組 (uniqueness)

#### 三、調整格式版本
修改成以下新的格式版本，分成：
- standard(一般版):
	- 輸出包括「未翻譯」、「部分既有翻譯」、「自動翻譯」、「用 pattern 格式翻譯」以及排除「整組既有翻譯」
		- 原本是既有翻譯就被排除，但改成要是「整組都是既有翻譯」才被排除
	- 並排除完全相同的資料
- simple(省略版):
	- 輸出包括「未翻譯」、「部分既有翻譯」、「自動翻譯」、「用 pattern 格式翻譯」，排除「各語言都是既有翻譯」的 term
	- 類似原本的一般版，並且要排除完全相同的資料
- full(完整版): 輸出所有資料 (不變)
- source_only(完整版不含翻譯): 輸出所有資料，但把翻譯資料移除 (不變)

### 四、增加 GoogleSheet 輸出模式
原本是輸出成 excel，現在要加上可以選擇：
- 輸出 excel (原本的行為)
- 輸出至 GoogleSheet

當使用者選擇要輸出成 GoogleSheet 時：
- 選擇要輸出的格式版本
- 可以填入一個日期
	- 若沒填時，就用該 Package 的 date
- 可以填入一個 version 文字欄位 (不可為空白)
	- 填入後會自動預覽顯示「即將在 drive 上建立檔案的路徑」的預覽 (後面說明)
- 按下後即會開始輸出

在 Drive 上建立的路徑：
- 系統端會設定一個固定的 Google Drive 位置 (folder_id) 在 config 裡，預設為：`1gcyqKMG_cGz1zSp-AIwKCX05ADRMWsLw`
- 建立的路徑是在指定的 Drive folder 下，再依 date 和 version 參數，加上 package.name 組成：

```
{folder_root}/{yymm}_{version}_{MonthName}/{yymmdd}_translation_packs/{package.name}
```

例如: 
- package name = v6.7_Jan_0105_CP_mission_master
- date = 2027/01/05
- version = v6.7

那會在 folder 裡建立
```
/2701_v6.7_Jan/270105_translation_packs/v6.7_Jan_0105_CP_mission_master
```

的 Google Sheet 檔案

把產生的 worksheets 資料寫入
寫入時可以忽略原本 excel 版設定的樣式

請詳細理解上述需求規格，制訂實作計畫
若有問題與建議請提出來討論

## 調整 Export 功能

目前在做 export (從 googlesheet 資料清單查找)時
已知產生的輸出資料會分成 4 種情況：
1. id 與原文完全相符
2. 原文相符但 id 不同
3. id 符合，但原文文字不同
4. 找不到符合

### 調整目標
在執行 export 寫回 googlesheet 時，
要在 googlesheet 的資料列未加一欄「備註」
如果寫回的資料是屬於 「(3) id 符合，但原文文字不同的情況」
要在備註欄加上「原文分岐」

請先詳細理解原本的實作，不要破壞原有的功能行為
規劃好實作計畫再開始進行


## 調整 Import 功能支援 json 資料

目前的 import 功能，輸入的 google drive file 只支援 duckdb 的檔案
我要調整成 google drive file 也可以是 json 的格式

輸入一樣是 google drive file
當下載檔案回來後，判斷檔案的格式
如果是 json 就改走新的匯入處理模組，若是 duckdb 就依照的處理方式
(若都不是就視為錯誤、import 失敗)

JSON 資料格式
目前已有一份資料可做為測試：
> /private/tmp/claude-501/-Users-aaron-kuo-aktsk-ishin-tw-ishin-muse/341c6293-d0d6-4e8c-a85d-e12dcf401cb1/scratchpad/t8/out-json2/2026-12-03.json

並可以參考 `ishin-muse` 這個 session 的工作內容取得相關資訊
請依這個格式，實作和原本 Duckdb 類似的匯入功能，但另外加上：

- 將 report 資訊紀錄在 import 中，在 #show 畫面可以瀏覽 report 的資訊
- 將每筆翻譯的來源檔案名稱 (source_filename)，存入 translated_strings 的 metadata 中
	- 若該語言翻譯為空白、source 為空，則不更新
		- 原本的 duckdb 版本應該也是翻譯為空就略過，不進行更新 -> 請確認

此次修改不可以破壞原本 duckdb 版的匯入功能，仍要相容原本用 duckdb import 的行為
- 儘管 duckdb 版沒有 report 資訊和翻譯的 source 檔名，#show 畫面顯示 report 資訊無法取得即可

請詳細了解上述需求，制訂實作計畫
若有任何問題或建議請提出討論




# TODO

## Export 功能
- 附上 sheet url 可以直接前往
- Case III (原文分岐可以)
- Case IV (Not Found) 重製更靈活的產翻譯功能
- UI 優化？


## 確認：Package 在做 lookup 時
取錨點的機制，是否也有使用 Grammar Pattern 來取錨點
(會需要記錄錨點當初是用哪種 pattern 嗎？或者還原 members 時會再找一次 pattern，用找到的 pattern 來做還產？)

## 加功能 to 比對同原文不同翻譯的 glossary
例如 area.value vs areas.name
方便我們決定要把哪一邊的 purpose 改掉



  要注意
  - 要重建才會生效。 dev 上現有的 N1 formations 要重建後才會套用新規則。下次產生訓練資料時會自動重建；也可以在 admin 的 Formatted Strings 頁籤按「重建 N1」。
  - 26 筆 zh_tw 誤判會被排除。 這些譯文刻意使用「の」（例如「戰慄の超級天才」），會被當成沒翻，影響很小。
  - 兩件事還沒處理，需要另外決定：
    - Canonical stage 遇到完全相同的文字時，仍會回傳日文原文的「翻譯」；
    - N1 檢查裡韓文的檢查從來沒有執行過（語言鍵是 atom 的 bug）。

把 excluded terms 目前的結果也放進報告中
包括被排除的文字、舉例說明原因

## 設定時機自動 rebuild Formations

- Rebuild N1 Formations
- Rebuild Grammar Formations

## Glossary Import
- 若內容沒動，就不要更新 updated_at
	- 不然現在 glossary sheet 一直 import，都會被當作最新的，
		- 但應該要是 masterdata 最新的才被選用？

## Grammar Pattern
可能可以加上：在原文 「xxxxx」引號間的字，就是要整個 match 才能算 glassary placeholder？
不然像
> 「謎の怪物セル」

只取到 `セル` 也很怪 -> 沒意義的 pattern？

## Layout
- Add favicon 
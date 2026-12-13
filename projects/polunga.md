## 優化錯誤處理
目前 master resources / announcement 等功能
有時候會發生錯誤，應該是因為使用者自行輸入網址造成的
例如造訪：

```
/master/staging/foobar
```

時，會發生

```
wrong constant name foobar
```


另外 zbattle_stage 會被轉成 ZbattleStage，但應該要是 ZBattleStage

例如存取

```
/master/beerus/zbattle_stage/check/216
```

時，會發生
```
uninitialized constant IshinServer::V6_7_0::ZbattleStage (NameError)
```


或有其他有可能因為參數錯誤，產生 Invalid Locale 或 uninitialized constant 的情況
請幫我檢查並加上顯示錯誤畫面，提示錯誤訊息，不要直接回傳 500 server 錯誤

## Promo Card Custom Type Label
在 Promo Card 目前的 type label (形態變化文字 形態変化テキスト) 是從下拉選單選擇後
直接顯示在 canvas 上，我希望改成：

- 選擇後是將文字放入 json 中
- canvas 是從 json 中取得的文字再更新在 canvas 中

目的是為了讓使用者可以有彈性從 json 中自訂調整這個文字要顯示的內容

# TODO
## Masterdata Viewer 支援 non-globalized resource
支援瀏覽沒有多語化 (單純查看 gamedata) 的 table
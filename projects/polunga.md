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

## Masterdata Viewer 支援 non-globalized resource
支援瀏覽沒有多語化 (單純查看 gamedata) 的 table
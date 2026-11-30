# 換季（切到新球季）

網站一次只顯示一個球季：`RAW_DATA` 裡的那一季（`currentSeason()` = 第一筆的年份）。**切換球季是手動的一步，不會自己發生**——程式和畫面還沒準備好就換資料，會出現標題寫 2026、賽程是 2027 的狀況，而且「我的」會只剩新球季（空的）。

## 每季資料放哪

```
data/seasons/<年>/games.json      該季全部場次（欄位同 RAW_DATA，每次更新重寫）
data/seasons/<年>/briefings.json  賽事記錄快取
data/seasons/<年>/box/<sno>.json  單場戰績
```

- sno 每季從 001 重編，所以賽事記錄和戰績表**一定要分季存**。2026-11-30 以前它們放在 `data/briefings.json`、`data/box/`，沒有年份；那樣換季後新球季第 1 場會直接沿用上一季的內容。
- 打卡只存座位／評分／心得（key 是 `'2026-001'`），比賽本身要到 `games.json` 查。往年紀錄的畫面（年份切換）之後做，資料已經留好了。

## 腳本怎麼決定球季（`scripts/update-scores.ps1`）

- 預設：讀 `index.html` 裡 `RAW_DATA` 第一筆的年份，也就是「網站現在顯示哪一季就抓哪一季」。
- `-Season 2027`：指定球季。跑一次之後 `RAW_DATA` 變成 2027，之後排程照預設就一直是 2027。
- API 回來的年份跟要求的不一樣會直接報錯、不寫檔。
- **參數要用小寫** `calendar=YYYY/01/01&location=&kindCode=A&teamNo=`。大寫的 `CalendarDate` / `KindCode` 會被 API 忽略，回傳「今年」的賽程（2026-11-30 實測：用大寫要 2025，回來的是 2026）。舊版腳本就是這樣寫的，所以它其實會在 2027 年自己切過去。
- **下一季賽程預抓**：本季所有場次都過去之後，每次執行會順便問下一年的例行賽賽程。官方一公布就存成 `data/seasons/<下一年>/games.json`，log 會有一行 `NEXT SEASON: ...`。網站不會因此切換。
- `-SkipLive`：不打單場 getlive（賽事記錄、戰績表），驗證時用。

## 換季步驟

官方公布新賽程後（`data/seasons/<新年份>/games.json` 出現），照這個順序：

1. 開 feature branch（另一個 git worktree）。
2. **畫面上寫死的年份**：`index.html` 還有很多處寫死「2026」（標題、Hero、頁尾、`VENUES_2026` 等）。對照新賽程逐項處理。
3. **球場清單**：`VENUES_2026`（球場巡禮徽章、球季回顧的 X/11）要對照新賽程的球場。
4. **國定假日**：`HOLIDAYS` 目前有 2026、2027。之後每年要補；來源是人事行政總處「政府行政機關辦公日曆表」（每年 6 月前後公布次年版本），逐日核對，不要用推算的。
5. **主題日**：`data/theme_days.json` 是當季內容，換成新球季（方法見 [theme-days.md](theme-days.md)）。
6. 切資料：`powershell -File scripts\update-scores.ps1 -Season <新年份>`。
7. 本機開瀏覽器驗證：賽程、篩選、戰績表、打卡、「我的」。
8. 使用者看過才 merge。

沒在用的舊腳本 `scripts/fetch-scores.sh`（GitHub Actions，排程已停用）還寫死 2026，也還是用大寫參數；要重新啟用得先改。

# 換季（切到新球季）

網站一次只顯示一個球季：`RAW_DATA` 裡的那一季（`siteSeason()` = 第一筆的年份）。**切換球季是手動的一步，不會自己發生**——球場清單、主題日這些還沒準備好就換資料，畫面會對不上。

2026-12 起，畫面上的年份（頁籤標題、Nav、Hero、季後賽區、戰績表副標、頁尾）都跟著 `siteSeason()` 走；「我的」有球季切換，往年的打卡紀錄切過去就看得到（讀 `data/seasons/<年>/games.json`，說明見 [features.md](features.md)「我的：球季切換與往年球季」）。

## 每季資料放哪

```
data/seasons/<年>/games.json      該季全部場次（欄位同 RAW_DATA，每次更新重寫）
data/seasons/<年>/briefings.json  賽事記錄快取
data/seasons/<年>/box/<sno>.json  單場戰績
```

- sno 每季從 001 重編，所以賽事記錄和戰績表**一定要分季存**。2026-11-30 以前它們放在 `data/briefings.json`、`data/box/`，沒有年份；那樣換季後新球季第 1 場會直接沿用上一季的內容。
- 打卡只存座位／評分／心得（key 是 `'2026-001'`），比賽本身要到 `games.json` 查。切換後「我的」看往年就是讀這個檔，所以**上一季的 `games.json` 要留在線上，而且切換前要是最終版**（含季後賽；切換後腳本只會重寫新球季的檔）。

## 腳本怎麼決定球季（`scripts/update-scores.ps1`）

- 預設：讀 `index.html` 裡 `RAW_DATA` 第一筆的年份，也就是「網站現在顯示哪一季就抓哪一季」。
- `-Season 2027`：指定球季。跑一次之後 `RAW_DATA` 變成 2027，之後排程照預設就一直是 2027。
- API 回來的年份跟要求的不一樣會直接報錯、不寫檔。
- **參數要用小寫** `calendar=YYYY/01/01&location=&kindCode=A&teamNo=`。大寫的 `CalendarDate` / `KindCode` 會被 API 忽略，回傳「今年」的賽程（2026-11-30 實測：用大寫要 2025，回來的是 2026）。舊版腳本就是這樣寫的，所以它其實會在 2027 年自己切過去。
- **下一季賽程預抓**：本季所有場次都過去之後，每次執行會順便問下一年的例行賽賽程。官方一公布就存成 `data/seasons/<下一年>/games.json`，log 會有一行 `NEXT SEASON: ...`。網站不會因此切換。
- `-SkipLive`：不打單場 getlive（賽事記錄、戰績表），驗證時用。

## 切換前：下一季開幕預告（`NEXT_OPENER`）

2026-11-24 官方先公布了 2027 的日程對戰（日期、對戰、主客場），場地和開賽時間沒有，賽程 API 到 2026-12-23 也還是空的。這段時間網站維持上一季，只在賽程頁 Hero 下方多一塊精簡版看板（倒數、開幕戰、說明），畫面說明見 [features.md](features.md)「下一季開幕預告」。

- 資料是 `index.html` 裡手動填的 `NEXT_OPENER`（球季、開幕日、客隊、主隊），註解寫了來源。**不是 API 來的**，官方改期或改對戰要手動改，兩份 HTML 都要改。
- 切到新球季後 `siteSeason()` 追上 `NEXT_OPENER.season`，看板自動收起，不用處理。
- 之後每年：官方公布再下一季的開幕戰後，把 `NEXT_OPENER` 換成新的一筆，看板就會在休賽期再出現。

## 換季步驟

官方公布新賽程後（`data/seasons/<新年份>/games.json` 出現），照這個順序：

1. 開 feature branch（另一個 git worktree）。
2. **畫面上的年份**：程式載入後會用 `applySeasonLabels()` 換成 `siteSeason()`，不改也不會錯；但 HTML 裡的預設文字還是舊年份，載入瞬間會閃一下。換季時把這幾處一起改掉：`<title>`、`.nav-title`、`#hero-eyebrow`、`#po-zone` 的標題、`#standings-sub`、`#footer-season`。專案的 `CLAUDE.md`、README 標題另外看要不要改。
3. **球場清單**：在 `SEASON_VENUES` 加新球季一行（對照新賽程的球場）。球季回顧的「X / N 座」用那一季的清單；徽章分頁的球場巡禮用各季的聯集。沒加的話新球季沿用上一季的清單。
   **上下半季分界**：在 `FIRST_HALF_MAX_SNO` 加新球季一行（上半季最後一場的 sno）。沒加的話沿用上一季的值。
4. **國定假日**：`HOLIDAYS` 目前有 2026、2027。之後每年要補；來源是人事行政總處「政府行政機關辦公日曆表」（每年 6 月前後公布次年版本），逐日核對，不要用推算的。
5. **主題日**：`data/theme_days.json` 是當季內容，換成新球季（方法見 [theme-days.md](theme-days.md)）。
6. 切資料：`powershell -File scripts\update-scores.ps1 -Season <新年份>`。
7. 本機開瀏覽器驗證：賽程、篩選、戰績表、打卡；確認 Hero 下方的開幕預告看板已經收起。「我的」要用有上一季打卡紀錄的資料看：最上面出現球季切換、統計是本季卡＋上一季卡、切到上一季看得到回顧和打卡紀錄、徽章的球場巡禮還在。
8. 使用者看過才 merge。

沒在用的舊腳本 `scripts/fetch-scores.sh`（GitHub Actions，排程已停用）還寫死 2026，也還是用大寫參數；要重新啟用得先改。

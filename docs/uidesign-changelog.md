# UI 實作紀錄與教訓

CPBL 2026 進場倒數網站的 commit 實作摘要、Bug 修正、開發教訓。設計原則見 [uidesign.md](uidesign.md)。

## Commit 實作紀錄

### 2026-12-29 — 開幕看板底下的說明改成書面語，順便修掉它把三欄擠歪的問題（分支 `fix/opener-board-copy`）

上線當天使用者看了首頁說：「剛發現首頁這句話也太口語了吧」，指的是看板底下那一條「官方已公布日程對戰，場地與開賽時間還沒公布。完整賽程出來後，整個網站會換成 2027。」

| 項目 | 做法 |
|------|------|
| 文字 | 改成「日期與對戰依官方公告，場地與開賽時間尚未公布。完整賽程公布後，網站將更新為 2027 球季。」；手機只留「場地與開賽時間尚未公布」。口氣對照站上既有的說明句（戰績表下方那一段）。規則補進 [uidesign.md](uidesign.md)「文案規則」 |
| 三欄寬度 | `.ob-foot` 的 `width: 100%` 改成 `width: 0; min-width: 100%`，底下那一條的句子長度不再影響上面三欄 |

**改文字時才發現的排版問題（當天上線的版本就有）**：底下那一條橫跨三欄，而第三欄的最小寬度是 `max-content`，瀏覽器會把那一條「整句排成一行」的寬度算進第三欄。說明句有四十幾個字，第三欄因此被撐到 623px，中間的開幕戰那一欄只剩下剩餘空間：

| 視窗寬 | 修之前（倒數／開幕戰／主隊的開季） | 修之後 |
|--------|------|------|
| 1025px | 222／98／623，主隊標籤和對戰兩隊都被擠成兩行 | 222／299／422 |
| 1082px | 222／155／623，同上 | 222／356／422 |
| 1180px | 222／253／623，主隊標籤掉到下一行 | 222／407／469 |
| 1240px 以上 | 222／273／623，味全龍的標籤剛好放得下、中信兄弟的放不下 | 222／417／479（1：1.15，和完整版看板一樣） |

（示範球迷＝味全龍迷，倒數兩位數時量的。）新句子比舊的長 17px，沒修的話連 1240px 以上味全龍的標籤也會掉到下一行，所以兩件事一起改。769–1024px 和手機的排法不受影響（修改前後量到的欄寬相同、手機截圖逐像素相同）。完整版看板在 1262px 以上不變；1025–1100px 中間那格多 30–40px。

#### 開發教訓

- **說明句也是文案，要對照站上既有的口氣**：這句是我照跟使用者講話的口氣寫的，放在頁面上就顯得隨便。動筆前先找站上同類的句子來對。
- **「沒有左右溢出」不等於排版沒問題**：12/29 上線前各寬度只量了有沒有溢出，中間那格是 `minmax(0, 1fr)`、擠到多窄都不會溢出，所以量不出來。之後看寬度要連欄寬、有沒有換行一起量（`run.js` 的 `layout:` 那一行），並且實際看 1025–1280 之間的截圖，不能只看 1280、820、375。
- **橫跨多欄的元素會影響欄寬**：grid 裡跨欄的東西，只要跨到的欄有 `max-content`／`auto` 的最小寬度，它的內容寬度就會被分給那些欄。跨欄的說明列、頁尾列一律寫 `width: 0; min-width: 100%`。
- **headless Chrome 的 `--window-size` 不是視窗內容區的寬度**：這台電腦上內容區比設定值少 18px（設 1280 量到 1262）。下面 12/28 那則「實測」列的 769／900／1024／1025／1100／1280px 都是設定值，實際各少 18px（寫 1025px 的其實是 1007px，還在平板排法裡）。要量某個寬度，視窗寬要設成目標 +18，或用內嵌框（`crop.sh`／`pshot.sh`，寬度是準的）。

### 2026-12-29 — 切換前的看板加上「主隊的開季」（分支 `feat/season-2027-rollover`，2026-12-29 上線）

使用者看完 12/28 的完整版看板後說：「官方沒有公布賽程沒錯，但各隊應該都有新聞講到主場開幕賽，先用這個資訊」。我的理解（她沒有明講是哪一塊）：不用等官方 API，切換前的看板就先放各隊主場開幕的資訊。

先查來源（細節在 [features.md](features.md)「下一季開幕預告」、[season-rollover.md](season-rollover.md)「切換前」）：

- 新聞有的：各隊主場開幕的**日期和對手**（中央社、聯合、自由、ETtoday、中時 2026/11/24；商周 12/03），和官方日程對戰圖一致。
- 新聞沒有的：**場地和開賽時間**。只有味全龍開幕週兩場，中央社寫「預期將安排在台北大巨蛋」。中職官網、六個球團官網 12/29 都沒有進一步公告。
- 有一家（TSNA 11/24）寫「樂天桃猿主場2連戰28日起出戰台鋼雄鷹」，和官方圖（3/30 起）、中央社、聯合都對不上，沒採用。

| 項目 | 做法 |
|------|------|
| 資料 | `NEXT_OPENER` 從一筆開幕戰改成官方日程圖的前 22 場（3/27–4/5，到六隊都打過主場開幕為止）；`[日期, 客隊, 主隊, 場地, 預計]` |
| 畫法 | 切換前改用和完整版同一個 `renderOpeningBoard()`，資料來源不同而已（`nextOpenerPreview()`）。原本另外寫的精簡版三格拿掉 |
| 第三格 | 「主隊的開季」，規則和完整版相同；沒設主隊列開幕戰隔天三場 |
| 場地 | 有報導的兩場寫「大巨蛋（預計）」（`obField()`），其他不寫；開賽時間不放 |
| 底下那一條 | 原本第三格的賽程說明移到這裡（`.ob-foot-note`，`<div>`、不能點、中性底色不跟主隊色） |
| 沒有的東西 | 收藏鈕（還沒有場次編號，`.ob-preview` 每場少一欄）、「去年的你」；Hero 資訊列和戰績表不動 |
| 只有開幕戰一筆時 | `.ob-solo`：不放第三格（之後某一年官方只先公布開幕戰時用） |
| 手機標籤欄 | 62px → 66px、加 `white-space: nowrap`：統一獅迷的「首戰・主場」原本會斷成兩行（完整版也有這個問題，一起修掉） |

**我補的**（回報時逐項列給使用者看過）：除了主場開幕也列首戰（沿用完整版規則）；場地的「預計」標法；說明移到底下那一條；手動資料抄到 4/5。

**上線**：使用者看過預覽後 2026-12-29 說「好 整包上」——這個分支的三塊（「我的」球季切換＋每季里程碑、完整版開幕看板、切換前看板加主隊的開季）同一天一起 merge 回 main。上線前把 main 併進分支，並在分支上實跑一次 `scripts/update-scores.ps1`，確認排程的自動更新在新版 HTML 上照常運作。

實測：六隊＋沒設主隊＋第一次來，切換前的內容都和官方日程圖一致；設定主隊、換主隊、去「我的」再回來都正常；開幕當天顯示「2027 開幕日／今天」，隔天收起；320–1280px 看板沒有左右溢出；完整版（模擬 2027）和「我的」的既有測試全部照舊通過。沒有在真的手機上測過。

#### 開發教訓

- **「新聞有寫」要分清楚寫了什麼**：使用者記得新聞有講主場開幕，實際上報導只有日期和對手，場地、時間各家都寫「尚未安排」。先把每一家的原句抓出來對，再決定畫面上能放什麼；「預期」的場地要標出來，不能當成已確定。
- **媒體之間會互相矛盾**：同一天的報導裡有一家把一隊的主場日期寫錯。日期、對戰、主客場一律以官方公告為準，媒體只拿來補官方沒有的（這次是「預計」場地）。
- **球團官網多半是程式載入**：一般的抓取讀不到最新消息，要用瀏覽器實際開（headless Chrome `--dump-dom`）才看得到；還是讀不到的（這次是中信兄弟的消息列表）要照實寫「沒確認到」。
- **測試情境要用對資料**：`extra` 情境要在真實 2026 資料上跑，誤帶 `sim=2027` 會因為沒有已完賽的場次而丟例外，不是程式壞掉。

### 2026-12-28 — 首頁完整版開幕看板（分支 `feat/season-2027-rollover`，2026-12-29 上線）

2027 換季的首頁部分。視覺稿 `design/season-2027-preview.html` 第 1 節，使用者 2026-12-23 定案（決定 2 選 E）。功能說明在 [features.md](features.md)「開幕看板（完整版）」。切換前的精簡版看板（12/23，`.ob-*`）沿用同一格、同一套樣式，這次往上加。

| 項目 | 做法 |
|------|------|
| 判斷 | `preseasonOpener()`：這一季還沒有任何一場打完、最早那一場的日期還沒過。看板、Hero 資訊列、戰績表三處都問它，不會對不上 |
| 看板 | `.ob.ob-full`：倒數｜開幕戰（`.ob-date small` 時間、`.ob-meta` 球場、右上角收藏）｜主隊的開季（`.ob-row`，沒設主隊用 `.ob-row.wk`）；底下 `.ob-foot`「去年的你」是一整條的 `<button>` |
| 收藏 | 重用賽程卡片的 `.card-fav-btn`＋`#bb-favorite`，另外加 `.ob-fav`：圖示 28px，`::before` 把可點範圍加大到 44px |
| 顏色 | 看板根元素帶 `--tc`（主隊色，`getTeamColor()`），「去年的你」底色 `color-mix(in srgb, var(--tc) 10%, #FFFAF0)`；沒設主隊用中性的 `#C9A46B` |
| Hero | `.hero.hero-preseason .hero-info { display: none }`，標題區其餘不動 |
| 戰績表 | `.standings-wrap.is-folded` 只留標題那一行；右邊副標換成按鈕 `.st-fold`（字 12px，`::before` 把可點高度加到 42px），點開／收回 |
| 寬度 | 三格 `auto minmax(0,1fr) minmax(max-content,1.15fr)`：第三格至少放得下一整行；769–1024px 第三格移到下面一整排；≤768px 每場兩行 |

和視覺稿不同、或視覺稿沒畫到的地方（**我補的，使用者還沒看過**）：

- 視覺稿只有 1280 和 375 兩種寬度。實作時發現 769–1000px 三格並排會把第三格擠到一個字一行，所以這個範圍改成第三格在下面一整排。
- 戰績表那一行的箭頭做成真的可以點開（視覺稿畫了箭頭但沒說）。
- 「去年的你」整條都能點（視覺稿只有右邊那句是連結；手機上那句縮成一個箭頭，只點箭頭太小）。
- 開幕戰延賽 → 看板指向實際最早的一場；開幕日過了但比分還沒進來 → 看板先收起。
- 沒設主隊那一格的標題：那天不是週末時寫「開幕週」而不是「開幕週末」。
- 倒數三位數時手機的格子縮小（精簡版看板也一起套用）。

實測（模擬的 2027 賽程，前三週照官方 2026/11/24 公告的對戰，沒有任何比分）：味全龍／中信兄弟／樂天桃猿／沒設主隊／第一次來，開幕當天、開幕隔天、開幕戰延賽、時間球場未公布，都和規則一致；320–430px 手機、769／900／1024／1025／1100／1280px 沒有左右溢出；真實的 2026 資料下首頁和改之前一樣（精簡版看板、資訊列、戰績表都在）。沒有在真的手機上測過。

#### 開發教訓

- **視覺稿沒畫的寬度要自己拍**：視覺稿只畫了電腦和手機，平板寬度是實作時逐一截圖才發現第三格被擠壞。格線用 `minmax(max-content, …)` 讓內容決定最小寬度，比猜一個斷點可靠。
- **測試工具自己會弄髒量測**：把測試結果用 `<pre>` 加在頁面底部，長長的一行把頁面撐寬，量出「814/375 溢出」其實是假的。輸出區塊要 `position: fixed` 不佔版面。
- **截圖框裡的 `focus()` 會捲動外層**：頁面把焦點移到按鈕時，外層的截圖框跟著被捲走，拍到的是錯的位置；拍之前把外層捲回原點。

### 2026-12-28 — 球季切換併到分頁那一排（分支 `feat/season-2027-rollover`，2026-12-29 上線）

使用者看了 12/24 的預覽，貼球季切換＋分頁那一段的截圖說「版面設計好像不太好」。原本是分頁上面自己一排、有底色的大框，和下面的分頁變成兩排長相不同的切換疊在一起，而且比分頁還搶眼。做了三個排法疊在預覽上並排給她選（A 併到分頁那排右邊／B 做成頁面標題「2027 球季」＋另一季文字連結／C 位置不動、改成小字），**她選 A**（我建議的是 B）。

| 項目 | 做法 |
|------|------|
| 結構 | 有球季切換時，`renderMyHead()` 把切換和 `<nav class="my-tabs">` 包進 `.my-head`；沒有往年紀錄的人不包，版面和原來一樣 |
| 排法 | `.my-head` 用 `flex-flow: row-reverse wrap`：放得下 → 分頁在左、切換在右；放不下 → 切換自己一排靠右、分頁在下面。手機和「之後球季變多」靠同一條規則，沒有寫死寬度 |
| 尺寸 | 切換縮小（13px 字、整塊 28px 高）、底色改淡 `#F4EEE4`；圓角照規範 12px |
| 觸控 | 按鈕只有 24px 高，`@media (pointer: coarse)` 用 `::before` 把可點範圍加大到 40px 高，外觀不變 |

實測（示範球迷、兩個球季）：375、430 寬是兩排，600 以上是一排；模擬三個球季時 769 寬自動變兩排、900 以上一排；都沒有左右溢出。

#### 開發教訓

- **給人看的本機預覽要確認還活著**：預覽跑在 Docker 容器裡，Docker Desktop 一關網址就連不上（12/28 使用者回「連不上」）。容器改用 `--restart unless-stopped`；請人看之前先 `docker ps`。
- **headless Chrome 測不到觸控**：`pointer: coarse` 的規則在 headless 不會生效，量可點範圍時要把同一條規則不帶條件地套上去再量。

### 2026-12-24 — 「我的」球季切換、每季重算的里程碑（分支 `feat/season-2027-rollover`，2026-12-29 上線）

2027 換季的準備。視覺稿 `design/season-2027-preview.html` 第 3、4 節，使用者 2026-12-23 定案（決定 1 選 D、決定 3 選 C＋「本季第一場」）。功能說明在 [features.md](features.md)「我的：球季切換與往年球季」。

| 項目 | 做法 |
|------|------|
| 看往年 | `withSeason(年, fn)` 暫時把 `allGames`／`currentSeason()` 換成那一季，「我的」原有的統計、回顧、打卡紀錄直接重用，不另寫一套 |
| 往年場次 | 讀 `data/seasons/<年>/games.json`，只有往年有打卡紀錄的人才讀 |
| 新樣式 | `.my-seasonrow`／`.my-seg*`（球季切換）、`.sn-*`（本季卡、往年卡、打卡紀錄空白）、`.sm-*`（里程碑進度條）、`.vp-scope`／`.vp-yeartag`（球場巡禮的標籤）。圖示只用既有的 `bb-checkin`、`bb-favorite` 和隊徽 |
| 場數門檻 | `[5, 10]` → `[1, 5, 10]`。2026-04 寫的「加更低值會讓老用戶補跳」實測不會：偵測只在「存檔前不到 n、存檔後達到 n」那一刻觸發，已經超過 1 場的人不會再跨過 1 |
| 里程碑 id | `checkin-{N}` → `checkin-{球季}-{N}`（schema v4 遷移）；`venue-*` 不變，改看生涯 |

#### 開發教訓

- **Git Bash 的 `sed -i` 會把 CRLF 整份換成 LF**：`index.html` 工作區是 CRLF，用 `sed -i` 改完整份變 LF（git 因為 autocrlf 看不出差別，但工作區的檔已經變了）。改完跑 `unix2dos` 換回來，或一律用編輯工具改。
- **「我的」的列表原本不會自己更新**：文件寫「存檔後列表自動更新」，實際上 `saveCheckinForm`／`deleteCheckinForm` 只呼叫 `render()`，沒有重畫「我的」。這次補上。文件寫的行為要實際點過才算數。
- **預覽不放假比分**：模擬「已切到 2027」的預覽只放還沒打的場次；要驗證 2027 打卡後的行為，用自動測試裡的假資料跑，不放進給人看的頁面。

### 2026-04-28 — Phase 2-D 主程式實作（分支 `feat/phase2d-milestone-toast`）

把 Phase 2-D 從「設計收斂」推進到「主程式上線」。設計分支 `feat/phase2d-confetti-preview` 已 merge 進 main（`4b54f86`），此分支從 main 拉出寫主程式，4 個 commit 推完。

#### 實作分割

| Commit | 範圍 |
|--------|------|
| `466fe07` `feat(phase2d): schema v2 + 里程碑偵測函式（無 UI）` | `USER_STORE_VERSION` 升 2，加 `shownMilestones: {}` 與遷移；`detectMilestonesAfterCheckin()` 純邏輯 |
| `6602f4f` `feat(phase2d): 里程碑 toast HTML/CSS + 三類內容渲染` | L4 佈局 toast HTML/CSS、`getMilestoneContent()` 三類 ID → 顯示內容 mapping |
| `af7b4d1` `chore(phase2d): 動畫風格探索 preview` + `124f24b` `feat(phase2d): 進場/退場動畫 + 多里程碑排隊系統` | 三選一動畫探索（① 優雅 / ② 卡通彈跳 / ③ 派對狂歡）→ 選 ③；`enqueueMilestones` 排隊系統 |
| `85bd968` `feat(phase2d): 接線 saveCheckinForm 觸發里程碑 + 刪除倒退` | 接到實際打卡流程；刪除時 `cleanupShownMilestonesAfterDelete` 倒退 milestones |

#### 關鍵決策

| 項目 | 決策 |
|------|------|
| 場數門檻 | `CHECKIN_THRESHOLDS = [5, 10]`，**將來只往上加**（→ 25 / 50）。加更低值會讓老用戶補跳，要避開 |
| 里程碑 ID 命名 | `checkin-{N}` / `venue-{球場名}` / `venue-all` |
| 進場動畫 | ③ 派對狂歡：toast `scale 0.5→1.1→1` 500ms cubic-bezier 大彈跳 + confetti `scale 0→1.25→1` 700ms 延遲 150ms + `rotate -25°→0°` |
| 退場 / 防重播 | `msOverlayFadeOut` 200ms；`shownMilestones` map 阻擋重播；多 milestone 排隊間隔 300ms |
| 主隊晉級 | **本期不做**。CPBL 上下半季規則尚未在 code 中建模，且 2026 賽季 4 月才剛開季，最早 6 月底才有觸發機會。先做 ① 打卡達標、② 球場巡禮，③ 主隊晉級擱置 |
| 刪除語意 | **狀態反映**而非「成就一次解鎖永久」：刪到低於門檻就移除對應 `shownMilestones` key，下次達成可再跳。理由 — user 直接質疑「刪除不就應該是沒有要打卡嗎」，我之前推測「通常是修錯」沒根據 |
| 觸發點同源 | 三類偵測都掛在 `saveCheckinForm` 寫入後，避免散落各處 |

#### 開發教訓

- **「沒看到 toast」要先確認快取**：commit 2 user 開瀏覽器測 `showMilestoneToast()` 沒反應，原因是 `file://` 開檔被瀏覽器 cache 鎖住舊版（不是 code 問題）。下次 user 報「沒效果」優先請對方 `Ctrl+Shift+R`；本機開發必須走 HTTP server（`python -m http.server`），`file://` 還會撞 CORS 擋 fetch
- **不要替使用者腦補**：第一輪我寫「刪打卡通常是修錯不是真的沒去」推銷選 A（永久解鎖），user 直接反問「刪除不就應該是沒有要打卡嗎」。我承認沒根據後選 B（狀態反映）。教訓存進 memory `feedback_dont_project_assumptions_on_user.md`
- **動畫風格探索值得獨立 preview**：commit 3 前我用文字描述「scale 曲線 / confetti 整張 vs 拆碎片」user 看不懂，做了 `design/phase2d-animation-preview.html` 三變體並排可重播，user 看完一秒選 ③。能視覺比對的決策**不要靠文字溝通**
- **測試 artifact ≠ production bug**：`showMilestoneToast('venue-天母')` 在 console 直接呼叫時顯示「你已走訪 0 座球場」，正式流程不會（toast 觸發時 venue 已寫入 checkins）。但仍加 `Math.max(1, visited)` 保險（一行成本換永久不出醜）
- **Schema 升版用 spread 合併最省**：v1→v2 只加 `shownMilestones: {}`，不需寫遷移函式分支，`{ ...defaults, ...data, shownMilestones: { ...defaults.shownMilestones, ...(data.shownMilestones || {}) } }` 一行搞定。原來的 `migrateUserState` 結構已預先設計好

### 2026-04-27 下午 — Phase 2-D 成就 toast 設計探索（分支 `feat/phase2d-confetti-preview`，commit `82f01fb`，**未 merge / 未實作主程式**）

把 Phase 2-D 從「尚未開始」推進到「設計收斂完成」。本次只動 `design/` 與 `icon-preview/confetti-candidates/`，主程式 `index.html` / `cpbl-planner.html` 不動。

#### 設計決策

| 項目 | 決策 |
|------|------|
| confetti SVG | svgrepo `#325796` `party-confetti`（多色卡通風）— 與 `bb-favorite` / `bb-checkin` 同來源，免費商用 |
| toast 佈局 | L4：頂部 140px confetti 為主視覺，「成就解鎖」tag → h3 標題前置 28px inline icon → divider → desc → count pill |
| 球場巡禮 inline icon | Flaticon `stadium-484466.png`（既有素材，production 加 attribution） |
| 打卡達標 inline icon | `bb-checkin` sprite（與全站打卡按鈕語彙一致） |
| 主隊晉級 inline icon | `TEAM_LOGO` map 取使用者主隊 logo（CPBL 官方 CDN） |
| 動畫節奏 | 一次性：進場 scale 0.7→1.05→1（~400ms 卡通彈跳）+ confetti burst（~600ms）；之後靜止待 dismiss；fade-out 200ms |
| 防重播 | `shownMilestones` localStorage；多里程碑同步觸發採排隊間隔 ~300ms |

#### 設計 exploration 檔（4 份 HTML）

- `design/phase2d-confetti-preview.html` — **路線 1（自繪 SVG）失敗紀錄**：6 種自繪方向（光線放射 / 手繪緞帶 / 棒球周邊 / 小旗串 / 幾何粒子 / 棒球+星星）全部被 user 評為「都不太好看」。memory `feedback_no_freehand_complex_shapes.md` 再次驗證 — 我手繪複雜形狀本來就不行
- `design/phase2d-confetti-candidates.html` — **路線 2（svgrepo 精品）成功**：8 個現成候選縮圖檢視 + 套進 toast 上方的小型對照
- `design/phase2d-confetti-layouts.html` — 選定的 svgrepo SVG 套進 4 種佈局：L1 光環背景 / L2 拿掉徽章 / L3 縮小淡化 / L4 inline icon
- `design/phase2d-three-milestones.html` — L4 套三類里程碑驗證 inline icon 並排視覺平衡

#### 開發教訓

- **「不要 emoji」是視覺風格層，不是渲染技術層**：第一輪我把 user 的「不要 emoji」誤解成 uidesign.md L99 的「原生 emoji 跨平台不一致」規則，提了 Twemoji + Fluent 3D 當「替代方案」，當場被駁回 — 那兩個視覺上仍是 emoji。教訓存進 memory `feedback_no_emoji_includes_twemoji_fluent.md`
- **設計任務不要擅自修改任務外元素**：第一份 confetti preview 我順手把球場徽章從 Flaticon 立體建築 PNG 換成 `bb-checkin` 菱形 sprite，理由是 Flaticon 需要 attribution。但 (1) Flaticon 不是禁用素材、(2) 兩張圖意義不同（建築 vs 場地俯瞰）、(3) user 沒授權我動那塊。被指正「又偷懶沒驗證」。教訓存進 memory `feedback_no_unsolicited_fixes_in_design_task.md`
- **手繪 SVG 不是出路**：花了一輪做 6 個自繪方向才回到「該去既有素材庫」的結論。下次設計任務一開始就應該先列「(a) 用既有 sprite/icon-preview/、(b) 去 svgrepo / Flaticon 找精品、(c) 自繪」三條，自繪放最後 — 不要跳過 (a)(b) 直接動手畫
- **inline icon 用既有素材最省**：三類里程碑各自需要 inline icon，三個都從既有素材庫取（`stadium-484466.png` / `bb-checkin` sprite / `TEAM_LOGO` map），0 新增依賴。設計負擔最低、各 milestone 識別最清楚

### 2026-04-27 — Phase 1-D 打卡紀錄 sub-tab（分支 `feat/phase1d-checkins-tab`，merge `88bea42`）

把「我的 → 打卡紀錄」從 placeholder 換成正式列表，Phase 1-D 至此完整收尾。

#### 功能總覽

| 區塊 | 決策 |
|------|------|
| Row layout | `grid-template-columns: 72px 1fr` — 日期方塊 + 主內容；沿用收藏 tab 的 `月/日 / 週X` 日期 block 跟 `.fav-team` / `.fav-score` 對戰元件保持系列感，但拿掉收藏的右側 ★ 欄（打卡列不需要單獨 affordance，整列就是觸發器）|
| 主內容堆疊 | match → meta（球場 · ★ · 座位 chips）→ 同行 → 心得；同行/心得只在有值時 render，避免空殼撐高 |
| 摘要 pill | `.ck-summary` 跟徽章 tab `.vp-field-note` 同奶油底 + 赤陶圓點分隔風格保持一致；「最常去」只在 ≥2 次才出現 — 單筆打卡時講「最常去」是冗詞 |
| 星評樣式 | `.ck-stars` 5 顆 ★ 並排，未達等級用 `.off` 奶茶灰；不用 emoji ⭐ 因為 emoji 字寬不齊 |
| 座位 chips | `.ck-seat` 小奶油底圓角 + 赤陶紅字，跟延賽 pill 同色系；多選時並排 wrap |
| 心得 | `.ck-note` 奶油底 + 赤陶橙左 border，`white-space: pre-wrap` 保留使用者輸入的換行 |
| 互動 | 整列 `cursor: pointer` + `:focus-visible` 赤陶紅 outline；點/Enter/Space 都 call `openCheckinModal()`；走既有 modal 編輯/刪除流程，省一套全新 UI |
| 空狀態 | `bb-checkin` sprite 48×48 赤陶紅 — 不要 📍 emoji，跟打卡功能 icon 語彙一致（CLAUDE.md icon 命名表規則）|

#### 開發教訓

- **第一次處理使用者自由輸入文字**：之前 favorites/checkins 的 modal input 都靠 DOM property（`.value`）回填，這次首次以 HTML innerHTML 渲染 `note` / `companions` / `seat`。寫 `escapeHtml()` helper 統一通過，避免 `<script>` 直接注入。教訓：之前 codebase 沒有 escape helper 是因為沒這個需求，加新 feature 前要先檢查邊界條件。
- **重複的 match HTML 沒去抽公用**：`.ck-row` 的對戰 HTML 跟 `renderFavoritesList` 幾乎一樣（差別只在 `.fav-*` class name）。考量這次只有兩個地方共用 + DRY 後 class prefix 還是要 parameterize 反而更醜，刻意保留重複。教訓：過早抽象比重複還糟，但要在註解或 commit message 留下「下次再共用就抽」的訊號 — 這次靠 commit message + features.md 留痕。
- **「placeholder → 實作」最便宜的進場方式是延用既有元件**：這次完全沒新增 modal、沒新 schema、沒新 state — 點 row 直接打開原本打卡 modal 就 work，因為 modal 設計時已經有 `existing` 分支。教訓：Phase 1 schema 跟 Phase 1 modal 都預先想好「未來會再進來編輯」的入口，這次 sub-tab 收尾完全沒卡。

### 2026-04-23 下午 — Phase 1-D 收藏 sub-tab + 篩選 segment 重構（分支 `feat/phase1d-favorites-tab`）

補上原 Phase 1-D 設計的「收藏」sub-tab 內容（從 placeholder 升級為實際列表），同時把篩選區 2 個獨立 checkbox 重構為互斥 segment control。

#### 功能總覽

| 區塊 | 決策 |
|------|------|
| 收藏 sub-tab | row 格式（日期 72px / 對戰 + 場地 / ★ 40px），分「即將到來」asc + 「已過」desc 兩組；重用 `.card-fav-btn` 樣式做 ★；點 ★ call `toggleFavorite()` 後 row 立即消失 |
| `toggleFavorite()` 擴充 | 原本只 call `render()`（主賽程），現在同時 call `renderMyView()` 讓收藏 tab 即時更新 |
| 篩選區收藏/打卡 | `f-favorites-only` + `f-checkins-only` 兩個 checkbox → 單一 `f-ownership` 三段 segment（全部/只看收藏/只看已打卡），互斥、跟「場次狀態」segment 同樣式 |
| Schema 遷移 | `userState.lastFilter` 加 `ownership` 欄位；`applyFilterToUI` 自動偵測舊 `favoritesOnly`/`checkinsOnly` 轉成 `ownership` — 不需清除使用者 localStorage |
| 篩選區排版 | 原本 5 個 filter-group 換行擠 2 列，壓縮 gap / padding / 字級讓 5 條件 + 重設按鈕排一列 |
| 位置 | 原初把 segment 放在賽程 section header 下方（頂部 chip 風格），user 要求回篩選區跟其他條件並排 — 改回篩選區內 |

#### 設計 exploration

- `design/favorites-filter-chip-preview.html` — 4 個 chip placement 變體（B1 獨立 toggle / B2 segment / B3 inline / B4 單主 chip）對比。選定 B2 後，進一步 user 要求放回篩選區（而非頂部 chip），所以最終形態是 B2 style 但留在原位置

#### 開發教訓

- **「位置」跟「樣式」是兩個獨立決策**：user 最初選 B 是「把篩選移到頂部」，但後來發現「segment 樣式」本身更重要，「放哪裡」反而傾向保守（留在篩選區跟其他條件並排）。教訓：呈現 preview 時把 placement 跟 visual style 分開讓使用者挑，不要綁在同一個變體裡
- **schema 遷移主動處理**：這次 `lastFilter` 從 2 欄位（`favoritesOnly`/`checkinsOnly`）變成 1 欄位（`ownership`），在 `applyFilterToUI` 裡做 fallback 偵測舊格式 → 使用者的 localStorage 不需要清掉。Phase 1 `schema: v1` 設計當初就有預留空間容這類擴充，這次實際運用到
- **排版一排的要求要算總寬**：user 要求「條件排一排」，要先計算現有各 filter-group 總寬是否容得下 container（~1120px 內）。算完發現要壓縮 `.toggle-btn` padding（從 8/20 縮到 6/12）+ select min-width 才能擠入。教訓：排版類需求先拿尺量，不要憑感覺縮 padding

### 2026-04-23 — Phase 2-A 球場巡禮徽章 + 個人中心殼（分支 `feat/phase2a-venue-badges`）

Phase 2-A 實作進「我的」tab，同時把 tab 升級為 sub-tabs 個人中心殼對齊原 `design/phase1-2-preview.html` Phase 1-D 設計。

#### 功能總覽

| 區塊 | 決策 |
|------|------|
| IA | 「我的」tab 從單頁 stack 升級為 4 個 sub-tab（統計 / 徽章 / 打卡紀錄 / 收藏），純 CSS `.active` toggle 切換；打卡紀錄 + 收藏為 placeholder，待 Phase 1-D 延伸實作 |
| 球場徽章 layout | 4 欄 × 3 列網格（11 球場 + 1 bonus 進度環）填滿 `.my-view` 1200px 容器內側；max-width 720px 選項被否決以留徽章牆完整感 |
| visited / locked 差異化 | visited 暖色漸層底（`#FFF5DC` → `#FFFEFA`） + 2px 赤陶橙實線框 + 柔光 shadow + **右下角 72px 半透明 `bb-checkin` 印章**（opacity 0.28 / rotate 8°，跟打卡功能的 `.checkin-stamp` 同風格）；locked 奶茶灰底 + 虛線 + 無 shadow，icon grayscale 0.45 |
| 主隊識別 | 有明確主場的 6 座（天母/味全、新莊/富邦、桃園/樂天、洲際/兄弟、亞太/統一、澄清湖/台鋼）在球場名前顯示隊徽 22px；大巨蛋（6 隊共用）+ 4 座副主場（嘉義市、斗六、花蓮、台東）不顯示隊徽 |
| bonus 格 | SVG 進度環（r=28、6px stroke、赤陶紅弧），中央顯示 `N/11`，取代最早的 ✨ emoji 版 |
| Field note | `.vp-card` header 下方 pill「你最常去 XX，已達成 N 次」— 跨球場統計，跟主隊無關 |
| Hero 招呼語 | 全站 hero `.hero-greet` 加「哈囉，XX 迷 👋」（15px 赤陶紅），主隊暱稱 map（兄弟迷 / 獅迷 / 猿迷 / 悍將迷 / 龍迷 / 雄鷹迷），只在設定主隊時顯示 |
| 重疊整併 | 原初版本把招呼語放在 `.my-view` 內 hero，但跟頂部 nav 的主隊資訊重複 → 改移到全站 hero 一次，`.my-view` 直接從 tabs 開始 |
| Section header 調整 | 拿掉 `.my-view` 原本的「我的看球故事」section header —  與 hero 內容重複，頁面視覺被切兩段 |

#### 設計 exploration

- `design/phase2a-badges-preview.html` — 從 A（網格）vs A+B（地圖）→ 純 A → 比較 A-F 6 種 visited 角標樣式 → 定案 G「球場印章」對齊打卡 icon 語彙

#### 開發教訓

- **球隊主色 single source of truth 散在多處**：`index.html:getTeamColor()` 是 production 真相來源（味全 `#D8252D` 紅），但 `design/phase1-2-preview.html` CSS vars 過時（寫成 `#6D30B8` 紫）、`index.html` 內 `.chip.active[data-team=]` 又第三套。我先抄 preview vars 給味全龍上紫色被糾正。根治：`docs/uidesign.md` 加「球隊主色」章節正規表 + 指明 single source of truth；`phase1-2-preview.html` CSS vars 同步到 production；memory 加例外規則「動到球隊色一律 grep `getTeamColor` 不抄 preview」。教訓：docs 沒寫清楚的 convention，preview file 就不是權威。
- **手繪 Taiwan SVG 是自找麻煩**：A+B 地圖版嘗試手刻 Taiwan path 兩次都被「很不像」退回，最終 user 放棄地圖版改走 β（北中南東 lanes），又再回到純 A 網格。教訓：複雜 real-world shape 不要手繪，要嘛匯入 CC-BY SVG 要嘛換別的視覺化方式。
- **隨機 demo data 會被當成邏輯**：preview 早期在天母 cell 隨機貼「首達」標章，user 問「為什麼」我才意識到自己在 demo data 裡塞了跨 Phase 的 placeholder。根治：寫 `feedback_preview_demo_data_consistency.md` — demo 資料每格 meta 都從同一份假設推導，未來階段的 feature 只能在 legend 示意。
- **sub-tabs 殼先做、tab 內容後填**：user 觀察現況 stack 跟原設計有偏離，選擇補回 4-tab 個人中心殼而非維持 stack。打卡紀錄 + 收藏 先放 placeholder，未來 phase 再填內容。教訓：整體架構早做一點會比事後重構輕鬆。
- **重複訊息反覆收斂**：頁面最上先有「我的看球故事」section header，中間 hero 又有「哈囉，XX 迷」和「主隊：XX 變更」，下面 stats 橫列又顯示 `2 / 11` `1.000` 跟 tab 內容重複 — 三層重複迭代 debug 完才乾淨。教訓：iteration 時要主動檢查「這個資訊在其他地方已經出現了嗎？」

#### Footer attribution

production 部署前在 footer 加 Flaticon 球場 icon attribution（`icon-preview/icons/stadium-flaticon-484466.png` 用於 visited/locked cell + card header，符合 Free License 要求）。

### 2026-04-22 `0946022`..`227a24e` — Phase 2-B 我的看球故事（8 commits + merge `7ddca8d`）

Phase 2-B（現場戰績卡 + Streak）實作到分支 `feat/phase2-stats-streak`，已整批 merge 到 main。流程：3 個 feature commit（tab 框架 → 戰績卡 → streak banner）→ 2 個 fix（下一場排除已完賽 / CSS class 衝突）→ design exploration docs → E2 大卡重構 + 顏色與 nav icon → stats section 隱藏修正。

#### 功能總覽

| 區塊 | 決策 |
|------|------|
| IA | Nav 新增「我的」tab（`bb-favorite` 小圖示 14x14），data-view="my" 切換隱藏戰績表 / 篩選 / stats / 賽程卡片。URL hash `#my` 可書籤；initMyViewFromHash + hashchange listener 處理前進/後退。Personal strip、打卡歷史 list 留待未來 iteration |
| 戰績卡 layout | E2 左右分欄（720px 寬）：左欄勝率 + W/L/T，右欄主隊賽季近 10 場 dot + 下一場；header 整合 team logo + streak pill（條件 count ≥ 2） |
| 視覺主題 | 主題 1 暖色漸層：`linear-gradient(135deg, #FFFEFB → #FFF5E6)` + 米色邊框 + 柔陰影，跟 hero 氛圍一致 |
| Streak 邏輯 | 只計主隊出賽 + 有打卡 + 非延賽，依日期+時間排序 current 連勝/敗；count < 2 或首筆是和局不顯示 pill |
| Dot 邏輯 | 原本 A「只算打卡」在打卡稀疏時 label 誤導；改 B「主隊賽季近 10 場完整戰績」label 改「主隊賽季近 10 場」；底部加 field note「你現場見證最近 N 場 W L W · 日期範圍」（最多 5 場）保留現場 signal |
| 顏色對調 | 勝 / 勝率 `#1A6B3A` 綠 → `#C2573A` 赤陶紅（台灣傳統紅=吉祥，跟站內主色呼應）；敗 `#B52828` → `#1A6B3A` 綠；和維持灰 `#9B8E7E` |
| 下一場 | `isFuture && !postponed && !completed`；曾漏 `!completed` 導致今天已完賽場次被當下一場 |

#### 設計 exploration

三份 preview 記錄決策過程：
- `design/streak-banner-preview.html` — 5 個整體主題（暖色漸層 / 米底清爽 / 赤陶紅 / 手帳貼紙 / scoreboard）+ 里程碑 Lv1/2/3 動態強化
- `design/my-view-bigcard-preview.html` — E1/E2/E3/E4 四種大卡 layout 對比
- `design/my-view-e2-themes-preview.html` — E2 × 5 主題最終對比

#### 開發教訓

- **「空感」不是加留白可以解決的**：原本 streak banner + 小戰績卡兩個 480px 置中元件被反映「下半頁空曠」。解法不是加 padding，而是重排 layout — 整合成 720px 大卡，塞進最近 10 場 + 下一場 + field note，資訊密度才夠。教訓：頁面空感通常要重排內容，不是加留白。
- **`.n.l` class 名稱衝突**：敗的數字 class `<span class="n l">` 同時被 `.l` 的 label CSS（11px 灰字）命中，specificity 相同後者贏，敗的數字變小字。rename 為 `num/lbl` + `win/loss/tie`。教訓：class 名避免單字母、小心 specificity。
- **dot 選項三方權衡**：A 只算打卡（簡單但稀疏時 label 失真）/ B 主隊賽季全部（資訊量足）/ C dot + 去過標記（最豐富但打卡不在近 10 場內就 degrade）。最後選 B + field note 兼顧兩個 signal。教訓：資料稀疏情境要預先考量，避免 label 與實際內容脫節。
- **切 tab 漏隱藏 #stats**：`MAIN_VIEW_SECTION_IDS` 只列了 standings-wrap / filters / games，漏掉 `#stats` 獨立 section。教訓：加新 top-level section 時要回頭檢查 tab switch 清單。
- **原 design 稿 p1home 更完整**：使用者提醒 `design/phase1-2-preview.html` 有 Personal strip + 通知卡 + 我的中心頁的 dashboard IA，本次只做了「我的中心頁」的一部分。當時選 C 方案漸進演進（保留 tab + 未來加 Personal strip），C 方案的 Personal strip 還沒做。

### 2026-04-22 `97f5dae`..`50e656f` — Phase 1 個人化功能（5 commits + merge `4e7c11a`）

Phase 1 engagement roadmap 實作到分支 `feat/phase1-personalization`。5 個 commit 依序：Schema v1 → 篩選記憶 → 場次收藏 → 主隊設定 → 觀戰打卡。當日整批 merge 到 main。

#### 視覺決策總表

| 元件 | 決策 |
|------|------|
| 收藏 icon | `bb-favorite` SVG（svgrepo 139073，棒球 + 投球動線）+ 已收藏時卡片 2px 赤陶紅 `outline`（非 border，避免 layout shift）|
| 打卡 icon | `bb-checkin` SVG（svgrepo 480624，棒球場俯瞰）+ 已打卡時卡片右下 `rotate(8deg)` / `opacity: 0.30` 半透明蓋章 |
| 主隊標記 | `cap-mainteam` = Phosphor `baseball-helmet-fill`（MIT），side view 含耳罩。戰績表主隊列隊名後 20px，顏色跟該隊主色（`getTeamColor`）|
| Modal | 白底 24px 圓角 + 半透明黑遮罩（`rgba(61,49,34,0.6)`）。首次進站主隊 modal 強制選或跳過（點背景不關、ESC 不關），已設後可點外/ESC 關閉 |
| Footer 精簡 | 移除冗餘 badge（今日/週六/週日/已結束/未來），保留假日與延賽；賽事記錄 pill 搬到左下與 tags 同區 |
| 球隊主色 | 對齊 CPBL 官方：中信 `#FACD01`、味全 `#D8252D`、樂天 `#7B1A1A`（接受中信黃白底對比度 1.3:1 的 tradeoff） |

#### 開發教訓

- **「先讀 design sprite 再選 icon」規則在 Phase 1 中途才加進 CLAUDE.md**：Step 3 當初憑印象用 ⭐，被指正才知道 `design/phase1-2-preview.html` 視覺稿已備好 `bb-favorite` SVG；Step 5 規劃時又用 📍 shorthand 引起誤會。規則已硬化（commit `2e46251`）納入「開工前必讀」章節與「客製 icon 命名表」。
- **stamp opacity 初版 0.18 太淡**：沒開瀏覽器目視驗證就交差，使用者反映後 debug 才知道 DOM 正常但 opacity 太低。之後調 UI 視覺必須開瀏覽器或 DevTools 實際看，不能只靠 brace/paren 結構檢查當作通過驗證。
- **`sno` ↔ 日期對應必須查 `RAW_DATA`**：Step 5 demo 指令誤把 sno 050/051 當 4/19 場次（實際是 4/21，commit `5d5074b` 訊息原本就寫錯）。後續涉及 sno 要先 grep `RAW_DATA` 對照。
- **中信官方黃 `#FACD01` 白底文字對比度 1.3:1**：視覺最「中信」但 WCAG 不及格。Tiffany 確認接受這個 tradeoff（文字用 `font-weight: 600` 略補）。
- **CSS 特異性：子元素背景蓋住父層 inset box-shadow**：整圈紅框原本用 `box-shadow: inset 0 0 0 2px` 但 `.card-top` 的 `background: #FFFAF2` 把頂部紅框遮住，看起來只剩下半部。改用 `outline: 2px solid; outline-offset: -2px;` 解決（outline 畫在最外層、不被子元素蓋）。

### 2026-04-22 `2e46251` — 強化「開工前必讀」規則

因為連續兩個 Step（⭐→bb-favorite、📍→bb-checkin）都犯「憑印象選 emoji」的錯，CLAUDE.md 把「開工前必讀」升級為硬規則，明確要求任何 icon / 視覺元件選擇前先查 `design/phase1-2-preview.html` 最上方的 `<defs>` SVG sprite 區，並新增「客製 icon 命名表」（bb-favorite / bb-checkin / cap-mainteam 正規定義）。記憶檔 `feedback_read_docs_first.md` 同步擴充。

### 2026-04-20 `3fec3c0` — 卡片「📋 賽事記錄」pill

已完賽場次卡片 footer 多一顆米底赤陶字的「📋 賽事記錄」pill，點擊展開 CPBL 賽事記錄（連勝連敗、個人里程碑）。

| 項目 | 決策 |
|------|------|
| 觸發條件 | `g.completed && g.sno && BRIEFINGS[g.sno]` — 只在已完賽且有賽事記錄內容時顯示 |
| 位置 | `card-footer-buttons` 最右（購票/高鐵為未來場次，跟賽事記錄互斥不會同時出現） |
| 視覺 | 20px 圓角，`#F5EEDE` 米底 + `#E8DDBE` 細框；hover `#ECE3CC` |
| Popover 架構 | 複用天氣 popover 模式：桌面彈窗（360px 寬）、手機 bottom sheet（70vh 高、可滾動） |
| 內容渲染 | `innerHTML` 直接塞 CPBL HTML（`<p>`、`<span>`、`<br />`），`.briefing-body p` 加 margin 讓段落有間距 |
| 資料 key | RAW_DATA 加第 13 欄 GameSno（3 位零填），索引 `const BRIEFINGS` 對應物件 |

詳見 [briefings.md](briefings.md)。

### 2026-04-17 — Hero 手套圖放大

使用者反映手套圖偏小，存在感不足。調整尺寸：

| 裝置 | 原尺寸 | 新尺寸 |
|------|--------|--------|
| 桌面 | 78px | 108px |
| 手機 | 36px | 52px |

右側棒球（72 / 32px）維持不變，讓手套視覺上更像主角、棒球當配角。使用者看過後確認比例 OK。

### 2026-04-17 — 天氣改用 ECMWF IFS 模型提升準確度

使用者反映天氣不夠精確。Open-Meteo 預設 `best_match` 為多模型聚合，改指定 `models=ecmwf_ifs025`（歐洲中期天氣預報中心 IFS 模型，公認全球最準）。

| 項目 | 決策 |
|------|------|
| 模型選擇 | ECMWF IFS 0.25°（`ecmwf_ifs025`） |
| 試過 JMA | 日本氣象廳 `jma_seamless` 對台灣可能更貼近，但不回傳 `precipitation_probability`（全 null），否決 |
| 快取處理 | localStorage key `weather_` → `weather_v2_`，舊模型資料自動失效 |
| 改動範圍 | `cpbl-planner.html` + `index.html` 僅改 fetch URL 和 localStorage key |

教訓：
- 換 Open-Meteo 模型前必須驗證該模型是否支援所有需要的欄位，尤其 `precipitation_probability` 並非每個模型都提供
- 模型列表參考：https://open-meteo.com/en/docs（Weather models 段落）
- 若 ECMWF 仍不夠準，下一步可評估切換至 CWA 中央氣象署 API（鄉鎮級預報，台灣最準，但需註冊 API key 且解析邏輯要重寫），評估已記於 [weather.md](weather.md)

### 2026-04-15 `478a038` — jf 粉圓體 + Hero B 動態資訊列

方案 ① jf 粉圓體 + Hero B 動態資訊列正式套用到 `cpbl-planner.html` 和 `index.html`。

| 項目 | 決策 |
|------|------|
| jf 粉圓體套用範圍 | 只改 Hero + Section 標題（戰績/賽程），其他維持 Noto Sans TC |
| Hero 三格資訊列 | 動態計算（讀 RAW_DATA）：今日場次／剩餘場次／賽季狀態 |
| 分隔線裝飾 | 保留原幾何風 `● —— ◆ —— ●` |
| Emoji 統一 Twemoji | 暫不動，待試 Flaticon Stickers 後再決定 |

技術細節：
- `@font-face` 載入 jf-openhuninn，CDN `cdn.jsdelivr.net/gh/marsnow/open-huninn-font@1.1` 已驗證回 200
- Hero h1：42px/700 Noto Serif → 56px/500 粉圓體 + 字距 4px
- Section 標題：18px/700 Noto Serif → 20px/500 粉圓體 + 字距 1.5px（粉圓體在 700 會略糊）
- `buildHeroInfo()` 於 `loadData()` 呼叫：
  - 今日場次 = `date === todayStr && !postponed`
  - 剩餘場次 = `isFuture && !postponed`
  - 賽季狀態 = 未開幕／熱烈進行中／已結束
- Hero `<p>` 抒情短語移除，改為膠囊資訊列 `.hero-info`

### 2026-04-15 `e95258b` — Hero 圖示卡通化、字體一致性

| 項目 | 決策 |
|------|------|
| Hero 左圖示 | 🏏（板球）→ 自繪 SVG 棒球手套（赤陶紅主色） |
| Hero 右圖示 | 原生 ⚾ → Fluent 3D 棒球 PNG |
| Hero 裝飾線 | 保留 `● —— ◆ —— ●`（試過 `⭐ 〰 ⚾ 〰 ⭐` 被否決） |
| 各隊戰績標題 | 加 Fluent 3D 獎盃 icon |
| 賽程總覽標題 | 加自繪 SVG 棒球場 icon |
| 字體一致性 | `.nav-title` / `.filter-card-title` / `.footer` 全換 jf 粉圓體 weight 500 |

工作流程收穫：
- 建立 `icon-preview/hero-icons-preview.html` 對照頁，用**完整 Hero 區塊**（含實際 `.hero-info` class 結構）並排顯示，比文字描述有效
- 對照頁 markup **必須複用真實網站的 class**，不然分隔點會繼承 body 色變黑偏離真實效果
- 自繪 SVG 反覆迭代：第一版球棒兩段拼接粗糙，第二版才用單一 path 做出標準棒球球棒輪廓（圓頂→桶身→漸細→握把→knob）

### 2026-04-15 `92844c4` — 新增 favicon

| 項目 | 決策 |
|------|------|
| 載入方式 | inline SVG data URI，不另放檔案避免 404 與快取問題 |
| 主視覺 | 赤陶紅圓底 + 米白棒球 + 赤陶紅縫線與縫針 |
| iOS 版本 | `apple-touch-icon` 圓角方形底 + 棒球（無縫針細節） |
| 檔案範圍 | 同步 `index.html` 與 `cpbl-planner.html` |

為什麼用 inline SVG data URI：
- 不需額外 `favicon.ico` 或 PNG，減少部署負擔
- SVG 原生可縮放，分頁（16/32px）與書籤（任意大小）都清楚
- data URI 直接嵌在 HTML 裡，不會有獨立快取與跨網域問題

專有名詞：瀏覽器分頁圖示正式名稱是 **favicon**（favorites icon，IE5 引進）
- `rel="icon"` — 一般 favicon（分頁、書籤、歷史）
- `rel="apple-touch-icon"` — iOS/iPadOS 加到主畫面
- PWA `manifest.json` 的 `icons` — Android 主畫面與 splash screen

### 2026-04-15 `f7b0cf0` — Nav 置頂 + 手機版 Hero 圖示排版修正

| 項目 | 決策 |
|------|------|
| Nav 置頂 | `position: sticky; top: 0; z-index: 100`，滾動時固定頂部，兼當「返回頂部」功能 |
| 手機版 Hero 圖示 | 取消 `position: absolute`，改用 `flex-wrap` + `order: 2` 讓手套與棒球排到文字下方並排置中 |
| 手機版 hero-deco | 隱藏 `● —— ◆ —— ●` 裝飾線，兩個 icon 並排已有裝飾效果 |
| 手機版 icon 尺寸 | 手套 36px、棒球 32px（桌面版不變） |

技術細節：
- `.hero` 手機版加 `flex-wrap: wrap; gap: 12px`
- `.hero-content { width: 100%; }` 讓文字獨佔第一行
- `.snoopy-float { position: static; transform: none; order: 2; }` 兩個 icon 都排到第二行
- `justify-content: center`（繼承桌面版）讓第二行 icon 自動置中
- 桌面版不受影響：`flex-wrap`、`width`、`order` 都只在 `@media (max-width: 768px)` 內

迭代過程：
1. 第一版直接 `display: none` 隱藏 → Tiffany 反饋想保留圖示
2. 第二版改 `position: static` 但沒加 `flex-wrap` 和 `width: 100%` → icon 跑到 info pill 旁邊
3. 第三版加 `flex-wrap` + `hero-content width: 100%` 但沒加 `order` → HTML 順序導致手套在文字上方、棒球在下方，各自獨佔一行
4. 第四版加 `order: 2` → 兩個 icon 都排到文字下方同一行，正確

### 2026-04-16 `1905310` — 新增球場天氣預報功能

| 項目 | 決策 |
|------|------|
| 資料來源 | Open-Meteo 免費 API（不需 key、支援 CORS） |
| 觸發時機 | 頁面載入後非同步自動 fetch，不需排程 |
| 快取策略 | localStorage 每球場獨立存，TTL 3 小時 |
| 顯示範圍 | 未來 7 天內、非延賽的場次 |
| 72 小時內 | 比賽開打那小時的逐時預報：`18時 ☀️ 28° · 10%💧` |
| 3~7 天 | 當日白天概況（10:00-21:00 高低溫 + 最大降雨率）：`全日 ⛅ 22-28° · 40%💧` |
| 超過 7 天 / 已完賽 / 延賽 | 不顯示 |
| 卡片位置 | card-top 列，時間與球場之間 |
| 樣式 | 12px 暖米底 `#FFF9F0` 圓角 pill，手機版 11px |
| 降雨率警示 | ≥ 50% 轉紅色 `#C25B5B` |
| 載入中 | `⏳ 天氣載入中…` 脈衝動畫 |
| API 失敗 | 靜默跳過，不影響原功能 |
| 時間標示 | hourly 顯示「18時」、daily 顯示「全日」，讓使用者辨別預報時段 |

技術細節：
- `STADIUM_COORDS`：10 球場經緯度對應
- `WMO_WEATHER_MAP`：WMO 天氣代碼 → emoji + 中文（晴/多雲/霧/毛毛雨/雨/陣雨/雷雨）
- `loadWeather()` 於 `loadData()` 最後呼叫，先 render 載入動畫 → fetch → 再 render 實際天氣
- `fetchWeatherForStadiums()` 用 `Promise.allSettled()` 平行 fetch + `AbortController` 10 秒逾時
- localStorage 滿了只用記憶體快取，`try/catch` 靜默處理
- `forecast_days=7` 實際涵蓋今天 + 未來 6 天（API 行為），第 7 天場次可能無資料但不報錯

## Bug 修正紀錄

### 2026-04-15：Hero「今日場次」少算一場（時區 bug）

**症狀**：今日（2026-04-15）實際有 3 場比賽，但 Hero 資訊列顯示「今日 2 場」。卡片「今日」橘色 badge 也錯標到前一天場次。

**原因**：`loadData()` 與 `buildHeroInfo()` 都用 `today.toISOString().slice(0, 10)` 取得今日字串。`toISOString()` 會轉成 UTC：
- 台灣 UTC+8 本地午夜 `2026-04-15 00:00 +08:00`
- 對應 UTC `2026-04-14 16:00`
- `toISOString().slice(0,10)` → `"2026-04-14"`

`todayStr` 永遠比實際本地日期早一天，比對 `g.date === todayStr` 自然抓錯場次。

**修正**：改用本地時間自行組字串，避開 UTC 轉換：
```js
const todayStr = `${today.getFullYear()}-${String(today.getMonth()+1).padStart(2,'0')}-${String(today.getDate()).padStart(2,'0')}`;
```

同步修正 `index.html` 與 `cpbl-planner.html` 的兩處（loadData、buildHeroInfo）。

**教訓**：JavaScript `Date.toISOString()` 一律輸出 UTC，任何「本地日期字串」需求都不能直接用它 slice。處理日期字串前先想清楚要的是 UTC 還是本地時區。

## 開發教訓

### 修改 CSS/字體/視覺後必須自行驗證

- CSS 特異性衝突：組合選擇器（如 `.hero-preview h1`）會蓋過單純 class，改完要實際檢查
- 載入第三方字體要驗證 CDN URL 有效（曾犯 404 錯誤、`@font-face font-family` 名稱不符等）
- 日文字體用於中文前要確認字形覆蓋（數 vs 数 等差異）
- 不可只靠推理假設「應該會生效」就交差

### GitHub Pages 快取

- Favicon 比 HTML 頁面本身更頑固，更新後可能需要關掉分頁重開才換新圖
- 一般頁面更新後使用者可能需 Ctrl+Shift+R 硬重整才會看到最新資料

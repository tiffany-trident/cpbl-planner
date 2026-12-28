# 功能清單

CPBL 2026 進場倒數目前已實作的功能。

## 篩選與檢視

- **想看的隊伍（單選下拉）**：預設「全部（完整賽程）」；設有主隊時，主隊以 `⚾ …（主隊）` 釘在選單最上（全部之後、分隔線隔開）。主隊變更會即時重建選單（`rebuildTeam1Options()`）
- **對手（多選 logo chip）**：圓形隊徽 chip，可多選；active 加隊色外環 + ✓ 角標。清單**自動排除**目前「想看的隊伍」（不跟自己比，`renderTeam2Chips()`）
- **球場／月份下拉**：dropdown 選擇
- **週末／週末+國定假日**：toggle 篩選，台灣 2026 國定假日內建
- **場次狀態三段切換**：未來場次（預設）／全部／已結束
- 以上全部收在**單一「篩選」卡**內（原「隊伍篩選 / 條件篩選」兩張卡合併，2026-07-16）
- **篩選記憶**：`lastFilter.team1` 存 0–1 元素陣列（相容舊多選 schema，還原時取第一個）

## 卡片顯示

- **已完賽**：比分（勝方奶茶棕、敗方灰）+ W/L/SV/MVP 彩色 pill 標籤
- **延賽**：紫色 badge，不顯示比分
- **今日**：橘色 badge + 淡橘背景高亮
- **同日多場分組**：
  - 桌面版：日期僅首場顯示 + 分隔列
  - 手機版：日期標題分組
- **狀態 badge**：僅「全部」模式顯示（未來／已結束／延賽）

## 統計列

- **篩選結果／週末／假日**：依篩選條件計算
- **已完賽／未來／延賽**：從全部資料計算（不受篩選影響）

## 各隊戰績排行榜

- 位置：頁頂 Hero 之後
- 依勝率排序
- 表格欄位：排名編號、球隊（logo + 名稱）、勝、敗、和、勝率、勝差 GB
- 領先者淡金底色
- 資料來源：`https://cpbl.com.tw/standings/season`

### 上半季／下半季／全年分頁

- 三個分頁：`上半季`、`下半季`、`全年`，各自套用相同排行邏輯、只餵入不同場次子集
- **半季歸屬一律用賽事編號 sno 判斷**（`sno ≤ 180` 上半季、`≥ 181` 下半季）；補賽沿用原 sno，故自動算回原半季，比用日期切穩（常數 `FIRST_HALF_MAX_SNO`，分季記錄：`{ '2026': 180 }`，用 `firstHalfMaxSno()` 取；沒列到的球季沿用最近一季，換季時對照新賽程補一行）
- **預設分頁依當天日期**：今天 < 下半季開打日 → 上半季（含季中空檔）；下半季開打日 ≤ 今天 ≤ 球季最後一場 → 下半季；季末後 → 全年
- 六隊一律先補 0-0-0，半季尚未開打時表格仍完整呈現
- caption 說明賽制：半季勝率第一鎖定季後賽門票；全年勝率決定季後賽種子序與外卡；同隊包辦兩冠時改由全年第 2、3 名爭挑戰賽
- **半季冠軍標章**：以**數學封王**判定（`clinchedHalfChampion`）——第一名在「自己剩餘全輸、對手剩餘全贏」最壞情況下勝率仍嚴格高於所有對手時，即於勝率第一列顯示「上／下半季冠軍」，不必等該半季每場打完；尚未封王則只顯示「暫居第一 領先」，不發冠軍。剩餘場次以 sno 去重計，估計保守（不會誤發）

### 季後賽席次（`renderPostseasonSeats`）

- 位置：戰績卡標題下、分頁上方；**下半季開打後才顯示**，與分頁切換無關
- 版型：方案 B「冠軍賽道」（視覺稿 `design/postseason-seats-preview.html`）。三張卡：上半季冠軍 / 下半季冠軍 / 外卡；同隊包辦兩冠時外卡卡片變「外卡 ×2」列兩隊
- 已確定 → 隊色淡底卡 + 大隊徽；爭奪中 → 每隊一條跑道（淡色段 = 剩餘全勝～全敗的勝率範圍、白球 = 目前勝率、虛線 = 領先者／暫居外卡者保底），最多 4 條，其餘列「另有 X 仍有機會」；打完仍同勝率 → 「待官方判定」
- 欄寬依卡片型態由 JS 寫入 `--ps-cols`（確定 0.9fr、賽道 1.5fr）；平板 769–1024px 跑道改緊湊欄、手機單欄
- **判定（`postseasonOutlook`）**：剩餘場次（sno 去重）≤ 16 時**窮舉每場勝負**（2^n），得出各席次確定／仍有機會／僅平手情境／已無機會，並產生「若 X 奪下半季冠軍，外卡為 Y」條件句；剩餘更多時退回各隊獨立範圍的保守估計（`halfContenders`；外卡被兩隊以上保底壓過才算出局）
- 平手不替官方判定：只在同勝率才有機會的隊伍不畫跑道，列「僅平手情境」
- 外卡卡片的跑道標「爭下半季」= 該隊也在爭下半季冠軍，奪冠即改以半季冠軍晉級、外卡順延
- 限制：窮舉不含和局結果；官方若取消某場延賽不補，該 sno 永遠算剩餘，席次不會轉「已確定」

### 例行賽結束後（`isSeasonOver`）

- 沒有任何未來場次時：場次狀態預設改「已結束」（不寫入篩選記憶）、「已結束」改為**最近的比賽排最上**、手動切「未來」顯示「2026 例行賽已全部結束」
- Hero 狀態文字「賽季已結束」改為「例行賽已結束」

## 季後賽（2026-10 起）

資料格式與 API 見 [data-source.md](data-source.md)「季後賽」段；設計稿 `design/postseason-page-preview.html`。

### 賽別篩選
- 篩選卡「場次狀態」左邊新增「賽別」：全部／例行賽／季後賽；**有季後賽資料才顯示**
- 例行賽打完且還有未來季後賽 → 預設切「季後賽」（維持「未來場次」）；全部打完 → 狀態預設「已結束」。都不寫入篩選記憶
- 統計列（已完賽／未來／延賽）範圍跟著賽別走
- 空狀態：選「例行賽＋未來」時提示切到季後賽；選「季後賽」但尚未公布 → 「季後賽賽程尚未公布」

### 季後賽卡片
- 卡片結構與例行賽相同（天氣、收藏、購票、高鐵、打卡、點卡片開 Box `#box=E001`）
- footer 標籤：`挑戰賽 G1`／`台灣大賽 G1`；下一場可能分出勝負時加「中信聽牌」（兩隊都差一勝 → 「決勝戰」）；最早可能分出勝負之後的場次加虛線「若需要」
- 系列已分出勝負後，沒打的「若需要」場次不再列出
- 系列狀態 `seriesInfo(kind)`：挑戰賽中屬於半季冠軍的那隊先取 1 勝（同隊包辦兩冠時無優勢）；挑戰賽 3 勝、台灣大賽 4 勝晉級

### 季後賽專區（`renderPostseasonZone`）
- 位置：Hero 正下方、戰績卡上方；有季後賽資料就顯示；**台灣大賽分出冠軍後整塊收起**（2026-11-23 使用者定案，休賽期不需要；明年季後賽開打自動回來）。**只放對戰樹**，場次卡片在下方賽程總覽（使用者定案，不放「下一場」）
- 左挑戰賽、右台灣大賽，中間箭頭（手機改直排）。每個系列：兩隊勝場（挑戰賽優勢隊標「先取 1 勝」）、每場圓點（比分／下一場日期／「若需要」／系列結束後「未進行」）、晉級條件說明
- 台灣大賽公布前：直接晉級隊（`postseasonSeeds().bye`，全年勝率較高的半季冠軍）＋「挑戰賽勝隊」；挑戰賽結束後換成晉級隊並標「賽程待公布」
- 封王：台灣大賽卡蓋「總冠軍」印章、下方總冠軍橫幅

### 季後賽期間的其他改動（`isPostseasonPeriod()` = 例行賽打完且有季後賽資料）
- Hero：小標「中華職棒季後賽 · 2026」；「剩餘 N 場」改「下一場 M/D（週）」；狀態「季後挑戰賽 10/9 開打／進行中」「台灣大賽…」；封王後改「🏆 總冠軍 X ● 2026 球季已結束」
- Hero 主隊格：主隊有下一場季後賽 → 「下一場 M/D」，沒晉級或已打完 → 隱藏
- 戰績卡副標「2026 例行賽・已結束」
- **有季後賽賽程（專區出現）就收掉季後賽席次卡**（不必等例行賽打完；對戰樹已列出三隊，使用者 2026-10-06 決定），「全年」分頁隊名後改標「上半季冠軍／下半季冠軍／外卡」。程式保留，下一季下半季照常出現

## 下一季開幕預告（休賽期，`renderNextOpener`）

2026-12 做。使用者 2026-12-23 選定「精簡版看板」（視覺稿 `design/season-2027-preview.html` 第 2 節做法 B，檔案在分支 `feat/season-2027-rollover`）。

- **用途**：官方已公布下一季開幕戰，但場地、開賽時間和賽程 API 的資料還沒出來，網站還停在上一季的這段時間。Hero 本身不變，下方多一塊看板。
- **位置**：`#next-opener`，Hero 正下方、季後賽專區／戰績卡上方。**只在賽程頁出現**（列在 `MAIN_VIEW_SECTION_IDS`，「我的」「新聞」、Box 頁會收起）。
- **三格**：
  - 「距離 2027 開幕」＋倒數天數（一位數一格；開幕當天改成「2027 開幕日／今天」）
  - 「2027 開幕戰」＋日期（週幾）＋客隊 vs 主隊（隊徽＋完整隊名）＋「場地與開賽時間待官方公布」
  - 「2027 賽程」＋兩句說明：官方已公布日程對戰、場地與時間還沒公布；完整賽程出來後整個網站會換成 2027
- **手機**（≤768px）：倒數和開幕戰並排，說明在下面一整列。
- **主隊標籤**：主隊剛好打開幕戰，才在「2027 開幕戰」旁加「味全龍首戰・主場」／「中信兄弟首戰・客場」，顏色由 `getTeamColor()` 混色。其他主隊、沒設主隊都不加。換主隊時跟著更新（`updateMainTeamUI()` 會重畫）。
- **資料**：手動填的常數 `NEXT_OPENER = { season, date, visitor, home }`，來源寫在程式註解（CPBL 官網 2026/11/24 公告的日程對戰圖）。**不是 API 資料**；官方沒公布的場地、時間不放，也沒有收藏按鈕（還沒有場次編號）。
- **顯示條件**：`recapIsOffseason()`（例行賽和季後賽都打完）、`siteSeason()` 小於 `NEXT_OPENER.season`、開幕日還沒過，三個都成立才顯示。網站切到新球季後自動收起，不用刪程式。不顯示時內容清空，由 CSS `.ob-wrap:empty` 收起。

## 外部連結按鈕

### 購票按鈕
- 顯示條件：未來非延賽場次
- 連結依主場球隊對應售票網站
- 連結清單見 [external-links.md](external-links.md)

### 高鐵訂票按鈕
- 顯示條件：未來非延賽場次、球場有對應高鐵站
- 花蓮場次不顯示（花蓮無高鐵）
- 球場→高鐵站對應見 [external-links.md](external-links.md)

## 球場天氣預報

- API：Open-Meteo（即時）
- 範圍：未來 7 天內場次
- 內容：
  - 72hr 內 → 逐時溫度 + 降雨率
  - 3~7 天 → 全日概況
- 快取：localStorage 3 小時
- 詳見 [weather.md](weather.md)

## 賽事記錄

- 位置：已完賽場次卡片 footer 的「📋 賽事記錄」pill
- 點擊展開：CPBL 連勝連敗、里程碑紀錄
- 詳見 [briefings.md](briefings.md)

## 主場主題日

- 位置：卡片上顯示主題日 badge
- 詳見 [theme-days.md](theme-days.md)

## 中職相關新聞

- 位置：Nav tab「新聞」（賽程與我的之間），URL hash `#news`
- 純**連結聚合器**：只顯示標題＋來源＋發布時間，點擊導回原始媒體，不轉載內文（版權安全）
- 來源：自由時報體育 RSS（過濾中職相關）
- 排序：依發布時間新到舊，依日期分組；時間以 Asia/Taipei 顯示
- 資料流：本機 `scripts/fetch-news.ps1` 抓 RSS → `data/news.json`（隨比分排程一起 commit），前端 runtime `fetch` 載入
- 詳見 [news.md](news.md)

## 個人化功能（Phase 1）

localStorage 儲存 schema v1，讓網站記得使用者身份與偏好。未來 Phase 4 跨裝置同步會沿用此 schema。分支 `feat/phase1-personalization`，已 merge `4e7c11a`。

**場次 key 帶球季年份（schema v3，2026-11）**：`favorites` / `checkins` 的 key 是 `'2026-001'`、`'2026-C005'`（`userGameKey(sno)`），不是單純 sno——CPBL 每季 sno 從 001 重編，只存 sno 會讓 2027 第 1 場顯示成已打卡並蓋掉舊紀錄。網站這一季取 `RAW_DATA` 第一場的年份（`siteSeason()`）。`migrateUserState` 把沒年份的舊 key 一律補成 `2026-`，可重跑（syncPull 拉到舊資料也安全）。畫面與統計透過 `seasonCheckins(season)` / `seasonFavorites(season)` 一次只看一季；往年紀錄在「我的」用球季切換看（見下方「我的：球季切換與往年球季」）。

**schema v4（2026-12）**：進場里程碑改成每季重算，`shownMilestones` 的 id 加球季（`'checkin-5'` → `'checkin-2026-5'`）；球場的 id（`'venue-天母'`、`'venue-all'`）是生涯累計，不動。遷移同樣可重跑。

### 主隊設定
- 首次進站彈出 modal（6 隊 3×2 網格）選主隊；可按「先跳過」
- Nav 列：未設 → 虛線「⚾ 設定主隊」按鈕；已設 → logo + 名稱 + 「切換」連結（奶茶底實心 pill）
- Hero 資訊列多一格「[logo] 今日 N 場 · 剩餘 N 場」
- 戰績表主隊列隊名後加打擊頭盔 icon（Phosphor `baseball-helmet-fill`），顏色與隊名同色

### 場次收藏
- 卡片 card-top 右上 `bb-favorite` SVG 按鈕（svgrepo 139073 棒球 + 投球動線）
- 未收藏：淡棕輪廓；已收藏：赤陶紅實心 + 整張卡片 2px 赤陶紅 `outline`
- 已完賽／未來皆可收藏（延賽除外）
- 篩選區「只看收藏」checkbox

### 觀戰打卡
- 已完賽場次 footer pill「打卡」→ 打卡後變赤陶紅實底「我在現場」
- Modal 表單：
  - 座位（三壘／一壘／本後／左外野／右外野／包廂／其他，chip 多選）
  - 同行者（文字，可空）
  - 5 星評分
  - 心得（200 字，含計字）
  - 照片 placeholder（未實作）
  - 儲存／取消／刪除打卡（confirm）
- 已打卡卡片右下角：半透明赤陶紅 `bb-checkin` SVG 蓋章（opacity 0.30、rotate 8°）
- 篩選區「只看已打卡」checkbox

### 篩選記憶
- 所有篩選條件（隊伍／球場／月份／週末／假日／只看收藏／只看已打卡／狀態）寫入 `userState.lastFilter`
- 下次進站自動套回上次篩選
- 重設按鈕清除記憶

### 球隊色修正（對齊 CPBL 官方）
| 隊 | 原值 | 新值 | 修正原因 |
|-----|------|------|---------|
| 中信兄弟 | `#b7950b` 暗金 | `#FACD01` 官方鮮黃 | 原色太暗 |
| 樂天桃猿 | `#b91c1c` 亮紅 | `#7B1A1A` 酒紅 | 原本跟味全紅撞色 |
| 味全龍 | `#7c3aed` 紫 | `#D8252D` 亮櫻桃紅 | 原本誤配紫色 |

### 卡片 footer 精簡
- 移除冗餘 badge：今日／週六／週日／已結束／未來（日期 header + card-top 色已足夠）
- 保留：假日名稱、延賽（有額外資訊）
- 賽事記錄 pill 搬到左下，與 tags 同區

## 個人化功能（Phase 2-B · 我的看球故事）

Nav 新增「我的」tab 切換進入「我的看球故事」頁面。只計主隊出賽且有打卡的場次計算戰績。分支 `feat/phase2-stats-streak`，已 merge `7ddca8d`。

### Tab 切換
- Nav「我的」加 `bb-favorite` 小圖示（14×14 sprite，`currentColor` 跟隨文字色）
- 點擊後隱藏賽程區塊（standings / filters / stats / games），顯示「我的看球故事」
- URL hash `#my` 可書籤、可分享；hashchange listener 處理前進/後退

### 現場戰績 E2 大卡（720px 寬整合卡）

Header：主隊 logo + 名稱 + streak pill（條件 count ≥ 2 才顯示）

左欄：
- 勝率大數字（赤陶紅 `#C2573A`，Inter 800 / 56px）
- 勝率算法 `wins / (wins + losses)`，和場不計入分母；分母 0 顯示 `--`
- W（赤陶紅）/ L（綠）/ T（灰）三欄

右欄：
- 主隊賽季近 10 場 dot（赤陶紅勝 / 綠敗 / 灰和 / 虛線空位）— 不限打卡
- 下一場主隊比賽（日期、球場、對戰）— 排除已完賽與延賽

底部 field note：「你現場見證最近 N 場：W L W · 日期範圍」
- 最多顯示最近 5 筆打卡
- 跟主隊賽季 dot 並存，兩個 signal 互補（主隊近況 / 你現場近況）

### Streak pill
- 只計主隊出賽 + 有打卡 + 非延賽場次，依日期+時間排序
- 從最後一筆往前算 current 連勝/連敗，遇到不同結果或和局即中斷
- 連勝用 🔥、連敗用 ☁️
- `count < 2` 或最後一筆是和局不顯示

### Empty state
- 未設主隊 → 「先選一隊作為你的主隊」+ 設定主隊按鈕（整頁）
- 有主隊、這一季還沒打卡 → 不再是整頁空白：分頁照常出現，統計分頁放「本季卡」（2026-12 改，見「我的：球季切換與往年球季」）
- 打卡但主隊沒出賽過 → 「主隊還沒出現在你的現場」

### 顏色語意（對調原綠勝紅敗慣例）
| 結果 | 顏色 | 原 → 新 |
|------|------|---------|
| 勝 / 勝率 | 赤陶紅 `#C2573A` | `#1A6B3A` → `#C2573A`（台灣傳統紅=吉祥，跟站內主色呼應） |
| 敗 | 深綠 `#1A6B3A` | `#B52828` → `#1A6B3A` |
| 和 | 灰 `#9B8E7E` | 不變 |

## 個人化功能（Phase 2-A · 球場巡禮徽章 + 個人中心殼）

分支 `feat/phase2a-venue-badges`。在 Phase 2-B 的「我的」tab 內再擴充：

### 個人中心殼（sub-tabs 架構）

原本「我的」tab 是單卡直接顯示，這次改成 4 個 sub-tab 框架（對齊 `design/phase1-2-preview.html` 的 Phase 1-D 設計）：

- **統計** — Phase 2-B 戰績大卡（預設 active）
- **徽章** — Phase 2-A 球場巡禮（新）
- **打卡紀錄** — Phase 1-D 打卡列表（已實作）
- **收藏** — Phase 1-D 收藏列表（已實作）

Tab 切換純 CSS（`.active` class toggle），無 re-render。URL hash 仍走 `#my`，sub-tab 狀態不持久（每次進入預設 `stats`）。

### 全站 hero 招呼語

`.hero-greet` 在全站頂部 hero 的「中華職棒一軍例行賽 · 2026」上方顯示「哈囉，XX 迷 👋」。
- 只有設定主隊時才顯示，未設定自動隱藏
- 主隊暱稱 map（`TEAM_FAN_NICKNAME`）：兄弟迷 / 獅迷 / 猿迷 / 悍將迷 / 龍迷 / 雄鷹迷
- 全站可見（非限定「我的」tab），避免跟 `.my-view` 內容的主隊資訊重複

### 球場巡禮徽章（`.vp-card`）

4 欄 × 3 列網格填滿 `.my-view` 1200px 容器內側（11 球場 + 1 bonus 格）。

**2026-12 起是生涯累計、不分球季**（使用者定案）：不管「我的」切到哪一季，這張卡都是同一份。標題旁有「生涯累計 · 不分球季」標籤；去過的格子左上角標第一次去的球季（「2026 解鎖」），最近一次的日期帶年份（`最近 2026/09/26`）。

- **球場清單**（`SEASON_VENUES`，分季記錄；生涯清單 `careerVenueList()` = 各季的聯集，最新一季排前面）：2026 是大巨蛋、天母、新莊、樂天桃園、洲際、斗六、嘉義市、亞太主、澄清湖、花蓮、台東。球季回顧的「X / N 座」用那一季自己的清單（`seasonVenues(season)`）
- **主場主隊 map**（`VENUE_HOME_TEAM`）— 只有主場占比 ≥ 95% 的 6 座列入：
  - 天母 → 味全龍 / 新莊 → 富邦悍將 / 樂天桃園 → 樂天桃猿 / 洲際 → 中信兄弟 / 亞太主 → 統一 7-ELEVEn 獅 / 澄清湖 → 台鋼雄鷹
  - 大巨蛋（6 隊共用 28/19/17/14/12/10%）+ 4 座副主場（嘉義市、斗六、花蓮、台東）→ 無隊徽顯示

### Cell 狀態

**visited**：
- 背景暖色漸層（`#FFF5DC` → `#FFFBEE` → `#FFFEFA`）
- 2px 實線赤陶橙 `#E2A36C` 邊框
- 柔光 shadow `0 3px 14px rgba(226, 163, 108, 0.22)`
- **右下角球場印章**（bottom-right 72px `bb-checkin` sprite，opacity 0.28，rotate 8°，與 `.checkin-stamp` 同風格）
- cell 內容：球場 icon（68px flaticon PNG）+ 主隊 logo + 球場名 + 去過次數 + 最近日期 / 主隊現場戰績

**locked**：
- 背景 `#F2EBDA`，1.5px 虛線 `#CBB999`，無 shadow
- icon grayscale 0.45，球場名灰化
- 底部「還沒去」，`margin-top: auto` 推到卡底

**bonus 格**：
- 漸層暖底，進度環 SVG（r=28px，6px stroke，赤陶紅弧 / 淡金底）
- 中心顯示 `N/11`
- 下方文字「集滿 11 座 · 球場大滿貫」

### Field note

`.vp-card` header 下方 pill：「你最常去 XX，累計 N 次」
- 從生涯全部打卡統計球場次數取最高者
- 與主隊無關（不管主隊是誰）
- 往年場次還沒讀到（讀取中／失敗）時，這裡改成說明「YYYY 球季的紀錄讀取中…／沒讀到，下面先不含那一季」＋重試，免得看起來像紀錄不見

### 資料邏輯

- `careerCheckinGames()`：把每一筆打卡依 key 的球季，到那一季的場次裡找比賽（`withSeason`），回傳 `[{ season, sno, g }]`；往年場次還沒讀到的先略過
- `calcVenueStats(venue, games)`：回傳 { count, lastDate, firstSeason, wins, losses }；W-L 只計算主隊出賽且已完賽的場次
- `findTopCheckinVenue()`：生涯跨球場統計，回傳最多次數的球場
- 所有 render 即時 `document.querySelectorAll` 不做快取（`userState` 變動時 `renderMyView()` 重新渲染）

### Production 注意

- 球場 icon 用 `icon-preview/icons/stadium-flaticon-484466.png`（Flaticon Free 授權，footer 需 attribution）
- `bb-checkin` sprite 已在主程式（line ~485），印章直接 `<use href="#bb-checkin"/>`
- 主隊 logo 用 `TEAM_LOGO[team]` — 遠端 `cpbl.com.tw` 圖片
- cpbl-planner.html 必須跟 index.html 保持同步

## 個人化功能（Phase 1-D 收藏 tab · 篩選 segment 重構）

分支 `feat/phase1d-favorites-tab`。補上原 Phase 1-D 設計的「收藏」sub-tab 內容 + 篩選區 UX 改進。

### 我的 → 收藏 sub-tab

原本是 placeholder，這次填入實際列表。

- **資料來源**：`userState.favorites` 陣列 → 對應 `allGames` 撈出完整場次
- **分組**：「即將到來」（未來 + 非延賽，依日期 asc）/「已過」（已完賽或延賽，依日期 desc）
- **Row layout**：`grid-template-columns: 72px 1fr 40px` — 日期 block | 對戰 + 場地時間 | 取消收藏 ★
  - 日期 block：`月/日` 赤陶紅 Inter 粗體 + `週X` 小灰字
  - 對戰：已完賽顯示比分（W 赤陶紅 / L 綠 / T 灰，沿用 Phase 2-B 配色），未完賽顯示 `VS`
  - 延賽場次：場地後加「延賽」小 pill
- **互動**：點 `.card-fav-btn`（★）→ `toggleFavorite()` → row 立即移除 + list 重新渲染
- **`toggleFavorite()` 擴充**：同時 call `render()`（主賽程）+ `renderMyView()`（收藏 tab），兩邊保持同步
- **空 state**：沒收藏過 → 提示「去賽程頁面點卡片右上角的 ⭐ 收藏」

### 篩選區「收藏／打卡」從 checkbox 改 segment

原本篩選區有 2 個獨立 checkbox `f-favorites-only` 與 `f-checkins-only`（可同時勾，但實際組合少用），改為一個互斥 segment control。

- **UI**：3-段 `.toggle-group`（`全部 | ⭐ 只看收藏 | ◉ 只看已打卡`），跟既有「場次狀態」segment 同 CSS class + 同樣式
- **Icon**：`bb-favorite` 手套 + `bb-checkin` 球場俯瞰圖
- **數字 badge**：旁邊顯示實際收藏 / 打卡數，`ob-count:empty` 時自動隱藏
- **Schema**：`userState.lastFilter` 加 `ownership: 'all' | 'favorites' | 'checkins'`；`applyFilterToUI` 自動從舊 `favoritesOnly` / `checkinsOnly` 遷移
- **state var**：`ownershipFilter` 取代原 2 個 checkbox query
- **Reset 按鈕**：同步重設成「全部」

### 篩選區排版壓縮

讓 5 個條件（隊伍 / 球場 / 月份 / 場次狀態 / 日期 / 收藏·打卡）+ 重設按鈕排成一列：

- `.filter-card-row` gap 16 → 10/12
- `.filter-row` gap 14 → 10
- `.cb-row` gap 14 → 10
- `.filter-group` label→content gap 7 → 5
- label 字 12 → 11，select padding 10/16 → 8/14、min-width 140 → 120
- `.toggle-btn` padding 8/20 → 6/12、font 13 → 12.5
- `.btn-reset` padding 10/22 → 8/16

總寬從 ~1084px 壓到 ~930px，1200px 容器內可平鋪成一列。

## 個人化功能（Phase 1-D 打卡紀錄 tab）

分支 `feat/phase1d-checkins-tab`，merge `88bea42`。把「我的 → 打卡紀錄」sub-tab 從 placeholder 換成正式列表，Phase 1-D 至此完整收尾。

### 我的 → 打卡紀錄 sub-tab

- **資料來源**：`userState.checkins` 物件 keys → 對應 `allGames` 撈出完整場次（缺資料的 sno 會跳過）
- **排序**：依 `g.date` desc（最近打卡的場次在最上面），同日不再二次排
- **摘要 pill**（`.ck-summary`）：「已打卡 N 場 · 最常去 XX（M 次）· 平均 ★ X.X」
  - 「最常去」只在最高頻球場 ≥ 2 次才顯示，避免單筆打卡時冗詞
  - 平均星評只在至少 1 筆有評分時顯示，`toFixed(1)`
- **Row layout**：`grid-template-columns: 72px 1fr` — 日期 block | 對戰 + meta + 同行者 + 心得
  - 日期 block：沿用收藏 tab 的 `月/日` 赤陶紅 + `週X` 灰字
  - 對戰：所有打卡場次都已完賽，用 Phase 2-B 配色顯示比分（W 赤陶紅 / L 綠 / T 灰）；防延賽 fallback 顯示 `VS`
  - meta 行：`球場 · ★★★★☆ · 座位 chips`，`<span class="dot">·</span>` 分隔
  - 星評：`.ck-stars` 5 顆 ★，未達等級的用 `.off` 灰
  - 座位：`.ck-seat` 小奶油 chip（多選）
  - 同行者：`同行 XX`，僅 `companions` 非空時出現
  - 心得：`.ck-note` 奶油底 + 赤陶橙左 border，`white-space: pre-wrap` 保留換行
- **互動**：點 `.ck-row`（或 keyboard Enter / Space）→ `openCheckinModal(sno, 正在看的球季)` 進既有編輯 modal；存檔/刪除後 `render()`，「我的」開著時再 `renderMyView()`，列表才會更新（2026-12 以前少了後面這步，改完要離開再進來才看得到）
- **空 state**：`bb-checkin` sprite icon 圓章 +「YYYY 還沒有打卡紀錄」+ 引導文案；往年有紀錄時多一條「YYYY 球季有 N 筆紀錄 · 切到 YYYY」，點了直接到那一季的打卡紀錄（`renderCheckinsEmpty(past)`）

### XSS 防護

打卡欄位（`note` / `companions` / `seat`）是使用者自由輸入文字，這次第一次以 HTML innerHTML 渲染這些值。新增 `escapeHtml()` helper（`& < > " '` 五字符），所有渲染入口統一通過。`g.field` / `g.dayName` 雖來源是後端 API，仍走同一條路徑保險。

### 廢棄 helper

舊 `renderMyPlaceholder(kind)` 只剩 `timeline` 一個呼叫點，這次換掉後直接刪除整個函式（`favorites` 早已用 `renderFavoritesEmpty`）。

## 個人化功能（Phase 2-C · 球季回顧）

2026-11 上線，視覺稿 `design/season-recap-preview.html`（使用者選入口 A：「我的」裡的分頁）。程式在 `renderSeasonRecap()` / `buildRecapData()`。

- **分頁位置**：分頁叫「球季回顧」，不寫年份。休賽期（`recapIsOffseason()` = 例行賽打完、沒有未打的季後賽）排第一個，第一次進「我的」預設打開，並顯示 NEW（看過就記在 localStorage `cpbl_recap_seen` = 球季年份，不進 userState、不同步）。開季後移到最後，封面標「球季進行中」。
- **資料**：只看本季 `seasonCheckins()`，用 `gameBySno` 找完賽那筆，沒完賽的打卡不算。比分、勝敗、球場、MVP 全來自 RAW_DATA；全季戰績用 `computeRecords(regularGames())`，季後賽用 `seriesRowsByNo` / `seriesInfo`。
- **卡片**：封面（場數、日期範圍、球場數、親眼看到主隊封王才加一句）→ 現場時的主隊戰績 vs 例行賽全季（主隊沒上場就不出這張，球場卡改滿版）→ 球場巡禮 X/11 → 評分最高的一場（都沒評分改「最後一次進場」；封王那場加「封王戰」標籤）→ 每月進場、現場的人（MVP 看到 2 次以上才列、同行者以頓號／逗號／空白切）→ 季後賽（每個有到場的系列一段；主隊有打用主隊勝敗，沒打用中立比分）→ 小統計 → 分享圖。打卡少於 5 場時隱藏每月、現場的人、小統計。
- **分享圖**：canvas 直接畫 1080×1350（4:5），只放數字，不含心得和同行者。頁面上的預覽就是同一張 PNG。CPBL 隊徽圖檔沒有 CORS 標頭，畫進 canvas 會無法匯出，所以分享圖用隊色圓章＋隊名第一個字代替隊徽。手機有系統分享就叫出分享面板，否則直接下載。
- **年份切換**：2026-12 做了，用「我的」分頁那一排右邊的球季切換（手機在分頁上方，見下一段）。回顧文字一律寫「這一季你進場 N 次」；看往年的回顧時拿掉「明年換你帶運氣來」「等你明年去」這類說法，NEW 標記也只給網站這一季。

## 我的：球季切換與往年球季（2026-12）

視覺稿 `design/season-2027-preview.html` 第 3、4 節（使用者 2026-12-23 定案）。網站切到新球季後，往年的打卡紀錄從這裡看。

### 兩個「球季」

- `siteSeason()`：網站現在顯示的球季（`RAW_DATA` 第一場的年份）。賽程頁、戰績表、Hero、Box 頁永遠是這一季。
- `currentSeason()`：現在在算哪一季。平常等於 `siteSeason()`；只有 `withSeason(年, fn)` 執行期間是指定的那一季。
- `withSeason(season, fn)`：把 `allGames` 和 `currentSeason()` 暫時換成那一季、跑完換回來。「我的」的統計、回顧、打卡紀錄原本就只讀 `allGames`／`seasonCheckins()`，所以看往年不用另外寫一套。`fn` 必須同步，裡面不要呼叫 `render()`。那一季的場次還沒讀到時用空陣列（找不到場次，也不會拿別季同編號的場次來用）。
- 往年場次：`data/seasons/<年>/games.json`，只在使用者有那一季的打卡紀錄時才讀（`ensurePastSeasonsLoaded()`，載入時、進「我的」、開打卡視窗時呼叫），用 `buildGames()` 整理成和 `allGames` 一樣的物件，放 `seasonGamesCache`。沒有往年紀錄的人不會多任何連線。

### 畫面

- **球季切換**（`.my-seasonrow`）：只有往年有打卡紀錄的人看得到，預設停在網站這一季，旁邊標各季場數。選擇只留在這次瀏覽（`mySeasonSel`），不存。往年的打卡刪光，那一季就從切換列消失。
  - **位置**（2026-12-28 使用者從三個排法選定）：放得下就併在分頁那一排的右邊（電腦）；放不下就自己一排、靠右、排在分頁上面（手機，或之後球季多到一排放不下）。`renderMyHead()` 把切換和 `<nav class="my-tabs">` 包進 `.my-head`，用 `flex-flow: row-reverse wrap` 自動決定，沒有寫死寬度。沒有往年紀錄的人不包這一層，仍是單獨一個 `.my-tabs`。
  - 按鈕只有 24px 高，觸控裝置（`pointer: coarse`）用 `::before` 把可點範圍加大到 40px 高，外觀不變。球季多到切換自己都放不下時，按鈕在框裡換行。
- **換球季後的預設分頁**：往年、休賽期 → 球季回顧；球季進行中 → 統計。
- **這一季還沒打卡**：統計分頁放「本季卡」（說明跟著進度：開幕前「開幕後到球場打第一張卡…」／進行中／打完了「這一季沒有進場紀錄」；有收藏未來場次就列「已收藏 N 場 · 最近一場」；按鈕「看 YYYY 賽程」回主畫面捲到賽程總覽）＋最近一個有紀錄的往年卡（進場次數、日期範圍、球場數、現場戰績，「打開這一季」）。沒有往年紀錄的人只有本季卡。這一季打了第一張卡之後，統計換回現場戰績大卡。
- **往年資料讀不到**：切到那一季時顯示讀取中／讀取失敗＋重試；往年卡和球場巡禮也會說明。
- **收藏、打卡**：「我的」裡的操作都帶著正在看的球季（`toggleFavorite(sno, season)`、`openCheckinModal(sno, season)`）；賽程頁的操作永遠是網站這一季。

### 進場里程碑（每季重算）

- 徽章分頁最上面一張「本季進場里程碑」（`renderSeasonMilestones`）：第一場／5 場／10 場三個節點，達成的標日期（那一季依比賽日期排的第 n 場），沒達成的標「還差 N 場」。看往年時是那一季的里程碑。
- `CHECKIN_THRESHOLDS = [1, 5, 10]`，每季從 0 開始。跳窗 id `checkin-<球季>-<n>`；1 是「本季第一場」。只在「存檔前不到 n 場、存檔後達到 n 場」那一刻觸發，所以已經超過的人不會補跳。
- 球場的跳窗（`venue-<球場>`、`venue-all`）改看生涯：往年去過的球場，新球季再去不會跳「第一次去」。往年場次還沒讀到時不判斷球場里程碑（寧可少跳一次）。
- 刪除打卡的倒退照舊（狀態反映）：場數低於門檻就清掉那一季的 id；球場生涯變 0 次才清掉球場的 id。

### 還沒做

- 往年的戰績表、季後賽對戰樹、完整賽程沒有畫面（網站一次只顯示一季）。
- Box 頁的網址 `#box=NNN` 沒帶球季，切換後一律指新球季的場次；「我的」目前也沒有連到 Box 頁的入口。

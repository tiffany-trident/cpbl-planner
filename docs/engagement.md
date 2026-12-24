# 使用者黏著度規劃 Roadmap

目標：讓 CPBL Planner 從「路人查賽程」進化到「球迷不可或缺的個人化工具」。

## 實作狀態

- **Phase 1 ✅ 已實作 + merge**（2026-04-22，merge `4e7c11a`）
  - 主隊設定、場次收藏、觀戰打卡、篩選記憶、Schema v1 localStorage
- **Phase 2-B ✅ 已實作 + merge**（2026-04-22，merge `7ddca8d`）
  - 我的 tab + Streak + 主隊現場戰績卡（E2 大卡整合版）
  - 主隊賽季近 10 場 dot + 下一場 + 現場見證 field note
- **Phase 2-A ✅ 已實作**（2026-04-23）
  - 球場巡禮徽章 4 欄網格（11 球場 + 1 bonus 進度環）
  - visited 右下角半透明球場印章（`bb-checkin` sprite）+ 主隊 logo 識別 + 每座戰績
  - 同步把「我的」tab 從單頁 stack 升級為 sub-tabs 個人中心殼（統計 / 徽章 / 打卡紀錄 / 收藏 4 tab）
  - 全站 hero 加「哈囉，XX 迷 👋」招呼語
- **Phase 1-D 收藏 tab ✅ 已實作**（2026-04-23 下午）
  - 我的 → 收藏 sub-tab 列表（即將到來 / 已過分組，row 格式：日期 + 對戰 + 場地 + ★）
  - 篩選區「收藏／打卡」從 2 checkbox 改為 3-段 segment（全部/只看收藏/只看已打卡，互斥）
  - lastFilter schema 加 ownership 欄位，自動遷移舊 favoritesOnly/checkinsOnly
- **Phase 1-D 打卡紀錄 tab ✅ 已實作**（2026-04-27）
  - 我的 → 打卡紀錄 sub-tab 列表，依日期由近到遠排序
  - 摘要 pill：已打卡場數 · 最常去球場（≥2 次才顯示）· 平均星評
  - 每列：日期方塊 + 比分對戰 + meta 行（球場 · ★ · 座位 chips）+ 同行者 + 心得
  - 點 row（或 Enter / Space）開啟既有打卡 modal 編輯／刪除
  - 空狀態使用 `bb-checkin` sprite，與打卡功能 icon 一致
- **Phase 2-D ✅ 設計探索 + 主程式（分批）**
  - 設計探索（2026-04-27，分支 `feat/phase2d-confetti-preview`，merged `4b54f86`）— confetti / toast 佈局 / 三類 inline icon / 動畫節奏 / 防重播全部收斂
  - 主程式（2026-04-28，分支 `feat/phase2d-milestone-toast`，4 commits）— schema v1→v2、`shownMilestones` 防重播、`detectMilestonesAfterCheckin()` 偵測 + 排隊 toast；接到 `saveCheckinForm` / 刪除倒退
  - 場數門檻 `CHECKIN_THRESHOLDS = [5, 10]`（將來只往上加）；動畫選 ③ 派對狂歡；刪除語意採狀態反映而非永久解鎖
  - 2026-12 改版（使用者定案，換季用）：場數里程碑**每季重算**並加「本季第一場」→ `[1, 5, 10]`、id `checkin-<球季>-<n>`；球場巡禮改**生涯累計**。細節見 [features.md](features.md)「我的：球季切換與往年球季」
  - **③ 主隊晉級擱置**：CPBL 上下半季規則尚未在 code 建模，且 2026 賽季 4 月才開季，最早 6 月底才會觸發
- **Phase 2-C** — 尚未開始（年度回顧頁）
- **Phase 4 ✅ 4-B 已上線**（2026-05-08，分支 `feat/phase4-cf-worker-auth`，9 commits 累積）
  - Cloudflare Worker (`cpbl-planner-api.tiffany-434.workers.dev`) + KV + Google OAuth
  - 走 Google OAuth Authorization Code flow（非原計畫的 Magic Link，pivot 理由見 [phase4-sync-plan.md](phase4-sync-plan.md)）
  - 白名單透過 Google OAuth Testing 模式 test users 管理（非 Worker hard-code）
  - Slice #8（衝突保護）延後，個人使用機率極低
- **Phase 3, 5-6** — 尚未開始

實作細節見 [features.md 個人化功能章節](features.md)，UI 紀錄與教訓見 [uidesign-changelog.md](uidesign-changelog.md)。

## 視覺素材原則（IP 風險）

- **不使用 Snoopy 或任何受版權保護的角色 IP**
- 「Snoopy Museum 風格」僅作為**調性參考**（卡通活潑、暖色、圓潤），不直接使用其角色
- Phase 1–2 優先用**無 IP 風險的素材**：emoji、原創 SVG、幾何裝飾、棒球物件（球、手套、球棒）
- 若需角色化 mascot，應**另行委託原創設計**，建立可長期使用的品牌資產
- 所有使用到的球隊 logo 僅用於賽事資訊展示（與現行使用方式一致），非個人化功能的裝飾素材

## 核心設計原則

黏著度的三個支柱：

1. **有理由回來**（主動提醒、個人化內容）
2. **累積感讓人捨不得離開**（打卡紀錄、徽章、年度回顧）
3. **能跟人分享**（社交功能、公開頁、預測互動）

以此為基礎分六階段推進，每階段都建立在前一階段的資料基礎上，Phase 1 的 schema 設計將決定後續所有階段的擴充彈性。

---

## Phase 1 — 個人化基礎（建立身份）

**目標**：讓使用者從「路人查賽程」變成「這個網站認得我」。

### 功能

- **主隊設定**：首次進站選擇，整站預設用該隊視角（戰績高亮、對戰卡排序、預設篩選）
- **場次收藏 ⭐**：未來場次加星號，可獨立檢視「我的收藏」頁籤
- **觀戰打卡 📍**：已結束場次可打卡，欄位含：
  - 座位區（內野／外野／全壘打牆等，可選）
  - 同行者（純文字，非帳號）
  - 5 星評分
  - 心得文字（支援 200 字）
  - 照片（初期存 base64，或先不支援上傳）
- **篩選記憶**：下次進站記得上次篩選條件

### 技術

- 儲存：localStorage
- Schema 必須預先帶版本號，供 Phase 4 同步時遷移：

```js
{
  version: 1,
  profile: { mainTeam: "中信兄弟" },
  favorites: ["001", "045", "112"],
  checkins: {
    "001": { seat, companions, rating, note, photo, createdAt }
  },
  lastFilter: { teams: [...], venues: [...], ... }
}
```

---

## Phase 2 — 成就與情感連結（給回訪理由）

**目標**：把「資料」變成「我的故事」。這階段最重要，多數規劃器死在沒做這層。

### 功能

- ✅ **球場巡禮徽章**（Phase 2-A）：11 座球場收集進度 4 欄網格（大巨蛋、天母、新莊、樂天桃園、洲際、斗六、嘉義市、亞太主、澄清湖、花蓮、台東 + 1 bonus 進度環）。已打卡 visited = 暖色漸層底 + 赤陶橙 2px 邊框 + 右下角半透明球場印章（`bb-checkin` sprite，與打卡功能同 icon）；未去 locked = 奶茶灰虛線。有明確主場主隊的 6 座於球場名前顯示隊徽（味全 / 富邦 / 樂天 / 兄弟 / 統一 / 台鋼），共用場館（大巨蛋）+ 4 座副主場（嘉義市、斗六、花蓮、台東）不顯示隊徽。visited 卡顯示「最近打卡日期 · 主隊戰績」；bonus 格顯示收集進度環 X/11。搭配 `.my-view` 頂端 `field-note` 顯示「你最常去 XX，N 次」
- ✅ **現場戰績卡**（Phase 2-B，整合進 E2 大卡）：「你在現場時，味全龍的戰績 .625（5 勝 3 敗 0 和）」+ 主隊賽季近 10 場 dot + 下一場 + 現場見證 field note
- ✅ **Streak 指標**（Phase 2-B，整合為 E2 大卡 header pill）：主隊出賽 + 有打卡場次的 current 連勝/連敗（count ≥ 2 才顯示）
- ⬜ **我的 2026 球季回顧頁**（Phase 2-C，獨立 URL `/me/2026`）：
  - 卡通活潑風格插畫（原創，非 Snoopy IP）+ 關鍵數字
  - 去過幾場、最常去哪座球場、現場見證的最大逆轉
  - 可截圖分享（html2canvas 或動態 og:image）
  - 年底 12 月彈出「你的年度回顧已生成」toast
- ✅ **里程碑動畫**（Phase 2-D，2026-04-28 主程式上線）：
  - ✅ 第一次去新球場（`venue-{name}` toast）
  - ✅ 累積打卡 5 / 10 場（`checkin-{N}` toast，閾值將來只往上加）→ 2026-12 起每季重算、加「本季第一場」（`checkin-{球季}-{N}`）
  - ✅ 11 座球場全達標（`venue-all`）
  - ⬜ 支持球隊晉級（待 CPBL 上下半季規則 / 季後賽資格在 code 建模後再做）

### 技術

- 純前端 canvas / SVG 渲染，不需後端
- 視覺風格沿用現有暖色調（赤陶紅 + 奶茶底），保持卡通活潑調性但不使用 Snoopy IP

---

## Phase 3 — 主動提醒（被動回流）

**目標**：使用者不需要主動想到網站，網站會提醒他。

### 功能

- **單場 + 批次 .ics 下載**：收藏清單一鍵匯出到 Google Calendar / iOS 行事曆
- **PWA 安裝**：加到手機主畫面，有 icon 有啟動畫面（原創棒球主題 splash）
- **本機通知（Notification API）**：
  - 比賽當天 10:00 推播「今晚有你收藏的場次」
  - 天氣警報：降雨率 > 60% 提前 3 小時提醒（整合現有 Open-Meteo）
- **售票開賣追蹤**：各隊主場售票時間不同，用前端排程在日期到前提醒

### 技術

- PWA manifest + Service Worker
- Notification API（需使用者授權）
- 延伸現有天氣 API

---

## Phase 4 — 跨裝置同步（黏著度瓶頸突破）

**目標**：解決「手機打卡，電腦看不到」的痛點，這是 Phase 1-3 規模化的前提。

### 功能

- **過渡方案**：匯出 / 匯入 JSON 按鈕（先解決部分痛點）
- **正式版**：Cloudflare Workers + KV（或 D1），免費額度足夠
- **登入方式**：
  - 優先 Magic Link（email 一次性登入連結，用 Resend／Postmark 免費額度）
  - 次選 GitHub OAuth（技術簡單，但目標受眾不一定有 GH 帳號）
- **隱私**：
  - 所有資料加密存
  - 使用者可一鍵刪除全部資料
  - 明確告知資料使用範圍

### 技術

- 唯一需要認真寫後端的階段，預估 1–2 週
- Cloudflare Workers 與現有架構（GitHub Pages）相容

---

## Phase 5 — 社交互動（帶來新用戶）

**目標**：讓現有用戶變成拉新引擎。

### 功能

- **分享篩選 URL**：篩選狀態寫入 query string，「中信兄弟 × 洲際 × 週末」一鍵複製
- **公開個人頁**：`/u/tiffany` 顯示打卡足跡（使用者可選公開／私人）
- **每日猜勝負**：
  - 當天場次開賽前可預測
  - 累積預測準確率
  - 衍生：全站預測排行榜、單場社群預測比例
- **揪團場次**：收藏場次下方「1 個朋友也收藏了這場」（需 Phase 4 登入）
- **球季挑戰**：
  - 「3 個月走訪 5 座球場」
  - 「週末戰士」
  - 公開挑戰可追蹤進度、完成徽章

---

## Phase 6 — 內容深度（留住硬核粉）

**目標**：到這階段已是 CPBL 球迷的主力工具，深度內容鞏固地位。

### 功能

- **球員追蹤**：關注的球員今日出賽、近況、里程碑倒數
- **對戰歷史戰績**：每張卡展開「兩隊近 10 次對戰 6-4」+ 主場優勢
- **球場深度頁**：
  - 交通（延伸現有高鐵資訊）
  - 停車、場內美食、觀戰座位建議
  - 使用者評分彙整
- **賽事記錄升級**（延伸現有功能）：結合個人打卡資料「你現場見證了這場逆轉」
- **賠率 / 進階數據**（選配）：三振率、OPS 等

---

## 技術架構演進

| 階段 | 儲存 | 後端 | 關鍵依賴 |
|------|------|------|---------|
| Phase 1–3 | localStorage | 無 | 現有靜態架構 |
| Phase 4 | Cloudflare KV | Workers | 登入服務（Magic Link / OAuth） |
| Phase 5–6 | KV + D1 | Workers | 關聯查詢、排行榜彙整 |

### 關鍵決策點

- **Phase 1 的資料 schema 必須預先設計好**，避免 Phase 4 遷移時阻塞
- **Phase 4 是架構轉折點**：決定是否走後端路線，以及選擇哪種登入方式
- **Phase 5–6 順序可彈性調整**：依實際使用者回饋排序

---

## 建議執行節奏

| 里程碑 | 涵蓋範圍 | 預估時程 | 效益 |
|--------|---------|----------|------|
| 最小可用 | Phase 1 + 2 | 3–4 週 | 顯著黏著度提升 |
| 產品感完整 | Phase 1–3 | 5–6 週 | 具備 PWA + 日曆匯出 |
| 規模化轉折 | Phase 4 | +1–2 週 | 跨裝置同步，可做社群功能 |
| 社群規模 | Phase 5 | +2–3 週 | 帶來新用戶 |
| 深度專業 | Phase 6 | 持續迭代 | 鞏固硬核粉市場 |

### 優先執行建議

1. 先完成 Phase 1 + Phase 2，這兩階段成本低、效益高，且不需任何後端
2. 觀察 Phase 2 的使用者回訪率，決定是否推進 Phase 3
3. Phase 4 前建議先做 JSON 匯出 / 匯入，作為過渡方案驗證需求
4. Phase 5 與 6 根據使用者實際行為資料決定順序

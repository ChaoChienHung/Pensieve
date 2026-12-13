# Pensieve 效能契約（Performance Contract）

Pensieve 是常駐動畫頁面。之後加入更多建築與角色時，每幀成本只能跟「畫面上看得到的東西」成正比，不能跟世界總量成正比。本文件從 Ludwigia 的 Realm 規格（2026-12 搬出前的 `docs/specs/realm-spec.md` §6）移入。

## 規則

- **深度排序不得退化為 O(n²)**：`sortIsometricEntities()`（`js/engine.js`）只在「螢幕 x 欄位重疊」的實體之間建立遮擋邊。等軸測投影的螢幕 x 為 `(gx - gy) · TW/2`，與高度無關；兩個 footprint 的 `[xMin − yMax, xMax − yMin]` 區間不相交時，畫面上不可能重疊，也就不需要排序邊。實作採「依左界排序＋掃描線」，ready queue 使用以 `(baseDepth, idx)` 為鍵的 binary heap。`isBehind()` 的家具／角色層級、高度判斷、前後景因果規則，以及以 `baseDepth` 打破閉環的回復策略都維持不變（無閉環拓撲深度排序契約）。`SORT_COLUMN_PAD`（1.5 tile）保留給屋簷、招牌、名牌等水平外溢的繪製。
- **靜態地形只分類一次**：`buildTerrainTable()` 在第一次繪製時，把每格的顏色、所屬室內區（供 cutaway 淡化）與裝飾旗標寫入 typed array。之後每幀只走訪視口反投影出的格子範圍，並依「透明度群組 × 顏色」合併成少量 path 一次 fill，不再每格 `save / fill / restore`。新增地形種類時，改 `classifyTerrainTile()` 即可，不要回到每幀逐格判斷。
- **一律做視口裁剪**：主迴圈每幀算一次 `world.viewRect`（縮放前的螢幕座標），地形、地面貼花（TikTok 標誌、心靈星球、籃球場線）、浮島崖壁與雲海、靜態實體、粒子都用它裁剪。靜態實體以 footprint 的投影外框判斷可見，不再用中點判斷，避免長牆端點在畫面內卻整面消失。新增大型貼花或沿地圖周邊繪製的效果時，必須先檢查 `isGroundRectVisible()` 或 `viewRect`。
- **每幀不得無條件寫 DOM**：HUD 文字一律經 `setTextIfChanged()` / `setHtmlIfChanged()` 寫入；CSS 變數（例如 abyss halo）只在數值改變時才寫。每幀 `innerHTML` 或 `style.setProperty` 會讓瀏覽器每幀重算樣式與版面。
- **Backing-store DPR 上限**：桌面最多 2×，觸控裝置最多 1.75×。手機回報的 3× DPR 會讓每次 fill 多處理 2.25 倍像素，但這種插畫風格看不出差別。所有座標仍以 CSS px 計算，點擊逆投影不受影響。
- **被遮住時降頻**：通關密語遮罩或 modal 的全螢幕模糊背景蓋住 canvas 時，主迴圈降到約 20 fps（每 250 ms 檢查一次遮罩狀態）。
- **`prefers-reduced-motion`**：不繪製純裝飾的漂浮花瓣粒子與深淵飄雪。
- **觸控裝置不在 HUD 上做即時 backdrop blur**：在 `@media (pointer: coarse)` 下，玻璃面板改用 `--space-surface-solid` 的實色表面。底色仍來自 theme / palette token，不另外維護色碼（色盤聯動契約不變）。


## 量測方式

效能修改要附上前後數據。用 headless Chrome（CDP）在桌面（1440×900、DPR 2）與手機（390×844、DPR 3、CPU 降速 4×）兩種環境量測：注入計時器包住 `loop` / `update` / `drawTerrain`，把玩家傳送到 8 個固定地點，各取樣 2.5 秒，並記錄 `Performance.getMetrics`（主執行緒 script / style / layout 佔比）。

headless Chrome 的合成器不是手機 GPU，rAF 幾乎都能維持 60 fps，所以主執行緒佔比與每幀 JS 時間才是主要指標。

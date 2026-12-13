# AGENTS — Pensieve

Pensieve（儲思盆）是一座 2.5D 等軸測互動記憶空間，純前端（原生 JavaScript + Canvas 2D），沒有建置步驟，直接以 GitHub Pages 從 `main` 分支根目錄發布。它原本是 Ludwigia 站內的 Realm（`portals/realms/pensieve/`），2026-12 搬成獨立 repo；Ludwigia 的 Portals 大廳以外部傳送門連到這裡。

## 常用指令

```bash
python3 tools/build_pensieve_data.py           # 從 data/characters/ 與 data/interactions/ 重新編譯 data/characters.json
python3 tools/build_pensieve_data.py --check   # 檢查快取是否同步
python3 -m unittest discover -s tests          # 資料、連結與色盤契約測試
python3 -m http.server 8000                    # 本機預覽 http://localhost:8000/
```

## 邊界

- **自包含**：`index.html` 裡的相對連結只能指向本 repo 內的檔案（`tests/test_pensieve_data.py` 守門），不得再引用 `../../../` 之類的 Ludwigia 路徑。
- **生成物**：`data/characters.json` 是編譯快取但必須 commit（Pages 直接讀它），不得手改。
- **色盤副本**：`assets/site/palette-tokens.css` 是 Ludwigia `assets/css/site/palette-tokens.css` 的副本；Ludwigia 新增或修改色盤時要同步複製過來。
- **偏好共用同一網域**：Pensieve（`chaochienhung.github.io/Pensieve/`）與 Ludwigia（`chaochienhung.github.io/Ludwigia/`）都在 GitHub Pages 的同一個網域，主題、色盤與語言的 `localStorage` 兩邊共用；左上角返回鍵固定連回 Ludwigia 的 Portals。
- **沒有密語鎖**：要不要讓人看到 Pensieve 由 Ludwigia 決定（密語模式開啟後 Portals 才顯示入口）；這裡進來後只請訪客取名。
- **規格文件**：引擎與幾何見 `docs/isometric-world-spec.md`，地圖分區見 `docs/world-map-spec.md`，效能見 `docs/performance-spec.md`。

## 不可退化契約

1. **資料與執行期嚴格解耦（SSOT）**
   - 所有人物角色（家人、室友、AI 夥伴、國高中同學、抖音實習同事）之性別、外觀配色、初始坐標、出沒區域、多語系稱謂（`role`）與對話集，皆以 `data/characters/<id>/character.json` 與 `data/interactions/*.json` 為創作真相來源（SSOT），由 `tools/build_pensieve_data.py`再現性編譯為執行期快取 `data/characters.json`。
   - 單人對話須區分 `dialogues.user`（玩家主動交談）與 `dialogues.self`（環境獨白），角色互聊只維護在 `interactions/` 的 `npcDialogues`，後兩者可隨機觸發。
   - 前端執行期（`characters.js`）只負責載入解析與動態語言切換，嚴禁在 HTML 或 JS 中手動維護第二份人物名冊或對話資料。

2. **鏡頭縮放以視口中心／玩家為軸心（Centered Viewport Zoom Focus）**
   - 鏡頭 `zoom` 縮放與點擊尋路逆投影必須永遠以視口幾何中心（即焦點玩家所在之屏幕中心）為錨定軸心，不得退化為以世界原點 `(ox, oy)` 為縮放中心，確保玩家走入任何遠端分區建築（如三民高中、抖音研發中心）時皆能精準聚焦於室內與角色，杜絕畫面失焦偏移。

3. **等軸測牆面剪切與幾何斜度對齊契約（Isometric Wall Projection Contract）**
   - 建築牆面上的黑板、掛鐘、門樑招牌等平面裝飾，必須與所依附的牆面軸向傾角精確匹配：
     - 北向與南向橫牆（沿 X 軸）必須使用 `(1, 0.5, 0, 1, 0, 0)` 剪切矩陣。
     - 東向與西向縱牆（沿 Y 軸）必須使用 `(1, -0.5, 0, 1, 0, 0)` 剪切矩陣。
   - 文字、算式與圖表嚴禁水平裸繪。

4. **拓撲深度排序無閉環契約（Cycle-Free Topological Depth Sorting）**
   - 立體建築牆體、門樑、大型家具（如圖書館大型落地書櫃、教室課桌椅群）之包圍盒邊界（Bounding Box）必須嚴格維持前／後景拓撲因果分層（例如後牆 `yMax` 嚴格小於或等於家具 `yMin`）。
   - 嚴禁在家具背後疊加重疊包圍盒之裝飾，杜絕人物走動時觸發深度閉環而產生模型閃爍（Flickering / Glitch）或破面消失。

5. **全站 Design System 繼承與實時色盤聯動契約（Theme & Palette Contract）**
   - HUD 玻璃擬態面板、狀態徽章、互動提示、高亮焦點外框必須從 `assets/site/palette-tokens.css`（Ludwigia 全站 11 套色盤的副本）取色，再投影為 Pensieve 的 `--space-accent` / `--space-accent-glow`。
   - 不得在 `world.css` 平行維護第二份 palette 色碼，並須實時監聽 `ludwig-palette-changed` 與 `ludwig-theme-changed` 事件，確保跨頁面偏好變更時即時無感重繪。


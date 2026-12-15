# TODO

## Task rules

- Write one task per checkbox with a clear outcome and acceptance criteria.
- Record scope and dependencies only when they affect implementation.
- Keep long-term ideas here until they are accepted, rejected, or completed.
- A task may be a broad direction with optional sub-items nested two spaces under it (`  - [ ]`). Put acceptance on the parent when the sub-items are steps toward it, or on each sub-item when they ship separately.
- Check a parent only after every sub-item is checked or removed; `python3 tools/check_docs.py` flags a checked item with an unchecked sub-item.

## Task classification

- `P0..P4` describe importance and impact, not implementation cost.
- `Agent-friendly`: clear rules and acceptance; can be delegated with little confirmation.
- `Author-driven`: depends on the owner's judgment, taste, naming, direction, or writing intent.
- Quick test: if the core is "build it", it leans Agent-friendly; if the core is "decide what it should be or say", it leans Author-driven. High priority does not imply Author-driven.

## Agent-friendly

- [ ] [P3] 檢查並清理 `docs/` 內殘留的舊站名稱與相對路徑
  - **Context:** Pensieve 已從 Ludwigia 獨立成單獨 repo，但部分規格書（如 `docs/world-map-spec.md`）仍保留「Ludwigia World」等舊稱。
  - **Scope:** `docs/isometric-world-spec.md`、`docs/world-map-spec.md`、`docs/performance-spec.md`
  - **Acceptance:** 規格書內不再指向已移除的 `portals/realms/pensieve/` 舊路徑，名詞與 `README.md` / `AGENTS.md` 一致，且 `python3 -m unittest discover -s tests` 全數通過。

- [ ] [P3] 驗證 GitHub Pages 線上部署與跨頁偏好同步
  - **Context:** Pensieve（`chaochienhung.github.io/Pensieve/`）與 Ludwigia 共用同網域 `localStorage`，需確認從 Portals 傳送後色盤、主題、語言與返回鍵皆正常。
  - **Scope:** GitHub Pages 線上頁面、`index.html`、`assets/site/palette-tokens.css`
  - **Acceptance:** 從 Ludwigia Portals 進入 Pensieve 後，主題、色盤與語系自動繼承，且左上角返回鍵可正常回到 Portals。

## Author-driven

- [ ] [P2] 將右上／角落指南針升級為互動式小地圖（Minimap）
  - **Context:** 地圖已擴展至 `70 × 112`（西翼、東翼一至三期與南境三大島嶼），僅靠指南針方向較難一眼掌握全圖分區與角色位置。
  - **Decision needed:** 決定小地圖形態（常駐角落縮圖 vs. 點擊展開全圖視窗）、是否顯示各分區名稱與 NPC 位置點，以及點擊地圖分區要「自動尋路走過去」還是「直接傳送」。
  - **Acceptance:** 以 Canvas 或 SVG 實作符合玻璃擬態與 `--space-accent` 色盤契約之互動地圖，支援中英單語切換並通過 `node --check` 與 `unittest`。

- [ ] [P2] 深化中央大學教室（`university_classroom`）的逼真度與細節設計
  - **Context:** 目前已完成白色地磚、多扇鋁框窗戶與捲簾、投影幕及課桌椅的基礎版本，但整體氛圍與真實中央大學教室仍有差距。
  - **Decision needed:** 確認欲還原的具體系館／教室記憶細節（例如講台配置、課桌椅樣式、天花板日光燈／投影機、電腦教室或一般講堂風格、海報或公佈欄等裝飾）。
  - **Acceptance:** 依據確認後的參考樣式更新 `js/world.js`（及視需要 `js/models.js`）與 `docs/world-map-spec.md`，維持等軸測牆面剪切與無閉環深度排序契約，並通過 `node --check` 與 `unittest`。

- [ ] [P2] 設計卡啦 OK 專屬群體互動 Event
  - **Context:** 卡啦 OK（`karaoke`）為公共區域，目前 `chenxin`、`weihao`、`baisen`、`yifan`、`ludwig` 已設定會逛到該區。
  - **Decision needed:** 設計他們在星光 KTV 唱歌、點歌、搶麥克風的群體互動台詞與觸發組合（`requiredZone: "karaoke"`）。
  - **Acceptance:** 新增對應中英雙語對話至 `data/interactions/`，經 `python3 tools/build_pensieve_data.py` 重新編譯並通過 `unittest`。

- [ ] [P2] 設計拉麵店專屬互動 Event
  - **Context:** 深夜日式拉麵屋（`ramen_shop`）為公共區域，目前 `ruby`、`clark` 與 `ludwig` 已設定會前往吃麵。
  - **Decision needed:** 設計兩組拉麵店專屬雙語互動台詞（`requiredZone: "ramen_shop"`）：一組為 Ruby 與 Ludwig，另一組為 Clark 與 Ludwig。
  - **Acceptance:** 新增對應中英雙語對話至 `data/interactions/`，經 `python3 tools/build_pensieve_data.py` 重新編譯並通過 `unittest`。

- [ ] [P2] 補寫字節跳動研發中心同事互動對話
  - **Context:** `data/interactions/douyin.json` 目前為空陣列（0 筆），該分區角色尚未有互聊內容。
  - **Decision needed:** 決定要收錄哪些實習時期的真實互動片段、參與角色與語氣。
  - **Acceptance:** `data/interactions/douyin.json` 新增中英雙語對話，經 `python3 tools/build_pensieve_data.py` 重新編譯 `data/characters.json` 並通過全部測試。

- [ ] [P3] 補齊部分角色的單人對話與分區互聊
  - **Context:** 目前 `baisen`（`user: 0, self: 0`）、`chenxin`（`self: 0`）與部分同學（`benny`、`jerry`、`weihao`）的對話池較少；`school.json`（1 筆）與 `basketball.json`（2 筆）互動也偏少。
  - **Decision needed:** 決定要補哪些角色的真實對話／獨白，以及是否將媽媽新通話中的鼓勵金句同步節錄至 `data/characters/yully/character.json` 的 `dialogues.user`。
  - **Acceptance:** 對應 `data/characters/*/character.json` 與 `data/interactions/*.json` 完成中英雙語更新，重新編譯 `data/characters.json` 並通過 `unittest`。

## Discussion

- 多通跨時段對話（如一日三通關心電話）是否維持目前的隨機觸發＋時間標記（`〔09:00 來電〕`），還是未來要依系統時間段篩選觸發？

# TODO

## Task rules

- Write one task per checkbox with a clear outcome and acceptance criteria.
- Record scope and dependencies only when they affect implementation.
- Keep long-term ideas here until they are accepted, rejected, or completed.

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

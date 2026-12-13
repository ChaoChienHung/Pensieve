# REVIEW

## Awaiting review

- [ ] 確認戶外腳踏車切換鍵（`B` 鍵／HUD 鈕，2 倍移動速度）
  - **Delivered:** 在 `index.html`、`js/world.js` 與 `js/characters.js` 實作戶外限定腳踏車（`B` 鍵或右上按鈕切換、2 倍移動速度＋兩段碰撞細分、進入室內自動下車、純 Canvas 2D 雙輪旋轉腳踏車與騎姿渲染）。
  - **Evidence:** `node --check js/world.js && node --check js/characters.js` 與 `python3 -m unittest discover -s tests`（5/5 通過）。
  - **Review focus:** 實機試騎手感、進出室內自動下車體驗、車身大小與配色。

- [ ] 確認媽媽（`yully`）與 Ludwig 一日三通關心電話互動對話
  - **Delivered:** 在 `data/interactions/family.json` 新增 3 段 `yully` ↔ `ludwig` 中英雙語互動（`〔09:00 來電〕` 5 句、`〔17:00 來電〕` 8 句、`〔21:00 來電〕` 11 句，並修正原文兩處錯字「看起→看你」、「知道媽→知道嗎」），已編譯至 `data/characters.json`。
  - **Evidence:** `python3 tools/build_pensieve_data.py --check` 與 `python3 -m unittest discover -s tests`（5/5 通過）。
  - **Review focus:** 確認三段對話的中文語氣、英文翻譯與時間標記格式（`〔09:00 來電〕` / `[9:00 AM call]`）是否符合期待。

- [ ] 確認東翼三期「深夜日式拉麵屋」與「星光包廂卡啦 OK」視覺與動線
  - **Delivered:** 地圖向東擴寬至 `MAP_W = 70`（`js/engine.js`、`js/world.js`、`js/prefabs.js`、`js/characters.js`、`docs/world-map-spec.md`、`README.md`），新增 `ramen_shop`（`X: 55..64, Y: 15..23`）與 `karaoke`（`X: 55..65, Y: 33..42`）兩棟建築、連通道與可互動座位（`ramen_stool`、`karaoke_sofa`）。
  - **Evidence:** `node --check`、NavGrid + A* 尋路檢查與 `unittest` 5/5 通過。
  - **Review focus:** 實機瀏覽兩棟建築的外觀配色、招牌擺放、開關門與室內入座體驗。

- [ ] 確認四位新角色設定並補齊對話內容
  - **Delivered:** 新增 `yifan`（向奕帆）、`michael`（陳熙昊）、`bozhang`（張博）於 `douyin_office`，以及 `ruby`（盧佳萱）於 `ramen_shop`，並編譯至 `data/characters.json`。
  - **Evidence:** `python3 tools/build_pensieve_data.py --check` 與 `unittest` 5/5 通過。
  - **Review focus:** 確認四位角色的英文譯名、稱謂（`role`）、外觀配色與出生／出沒區域，並決定後續要補寫的個人與互動對話。

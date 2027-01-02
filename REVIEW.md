# REVIEW

## Awaiting review

- [ ] 確認四位新角色設定並補齊對話內容
  - **Delivered:** 新增 `yifan`（向奕帆）、`michael`（陳熙昊）、`bozhang`（張博）於 `douyin_office`，以及 `ruby`（盧佳萱）於 `ramen_shop`，並編譯至 `data/characters.json`。
  - **Evidence:** `python3 tools/build_pensieve_data.py --check` 與 `unittest` 5/5 通過。
  - **Review focus:** 確認四位角色的英文譯名、稱謂（`role`）、外觀配色與出生／出沒區域，並決定後續要補寫的個人與互動對話。

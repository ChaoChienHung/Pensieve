# Pensieve（儲思盆）

> **儲思盆 · 記憶與生活片段** / **Pensieve · Living Memory Sanctuary**

## About

**Pensieve（儲思盆）** 是一座 2.5D 等軸測互動記憶空間，從 [Ludwigia](https://github.com/ChaoChienHung/Ludwigia) 的 Portals 大廳可以傳送過來。它以純前端原生 JavaScript + Canvas 2D 打造，沒有後端也沒有建置步驟，直接以 GitHub Pages 發布，並沿用 Ludwigia 的主題色盤（Palette Tokens）。

走進這裡，你可以自由漫步、推開自動感應門、切換晨昏與銀河光影、聆聽程式即時合成的自然白噪音，並與居住其中的角色交談或旁聽他們之間的日常互動。這座空間把不同人生階段的記憶場域折疊在同一張地圖上：

- **西翼（私人與學業記憶）**：Ludwig 家宅與橘貓餅餅、花園露台、男十一舍 211 寢室、三民高中紀念教室
- **中軸（中央廣場）**：石磚林蔭大道與雙層噴泉中庭
- **東翼（研究、職場與生活）**：AI 研究工作室、總圖書館、字節跳動研發中心、獨立咖啡廳、心靈小屋「你今天過得好嗎」、校園籃球場、中央宵夜街、大學專題教室、深夜日式拉麵屋與星光卡啦 OK
- **南境（冥域與遊戲記憶）**：電競網咖與咆哮深淵（Howling Abyss）長橋

## 為什麼取名 Pensieve（典故與設計意涵）

**Pensieve**（繁體中文譯作「儲思盆」，簡體中文譯作「冥想盆」）源自 J.K. Rowling《哈利波特》（*Harry Potter*）中的魔法器物，是英文 **pensive**（沉思的、陷入思索的）與 **sieve**（篩子）的混成雙關詞。在原著中，當腦海裡的思緒與記憶太過滿溢時，巫師會將珍貴的記憶抽出、注入盆中妥善保存，日後只要俯身其中，便能隨時重訪當時的場景與對話。

相較於泛稱的「World（世界）」，**Pensieve** 更精準地表達了這個空間的本質：

1. **解釋了時空的折疊**：高中教室、大學宿舍、實習辦公室、家裡與 AI 工作室在現實中不可能物理相鄰；在儲思盆裡，不同時期的人與地方並置於同一座平面上，正因為這裡收容的是**記憶與生活切片**。
2. **與全站隱喻形成完整三角**：
   - **Digital Garden（數位花園）**：向外生長、公開整理的知識筆記與文章
   - **Toolkit / Grimoire（魔導書）**：可反覆召喚的工具、提示詞與工作流
   - **Pensieve（儲思盆）**：向內沉澱、藏著重要的人與生活片段的私密記憶空間
3. **保有私密與儀式感**：入口藏在 Ludwigia 的 Portals 裡，只有開啟密語模式的人才看得到，正如儲思盆只向熟知其主人的人敞開。

## 資料與維護

- **角色與對話單一真相來源（SSOT）**：
  - 角色設定：`data/characters/<id>/character.json`（區分玩家主動對話 `dialogues.user` 與環境獨白 `dialogues.self`）
  - 角色互聊：`data/interactions/*.json`
  - 執行期快取：`data/characters.json`（**勿手改**，由工具編譯生成並納入版控）
- **常用指令**（於 repo 根目錄執行）：

```bash
# 重新編譯角色與互動資料快取
python3 tools/build_pensieve_data.py

# 檢查 characters.json 是否與 source 同步
python3 tools/build_pensieve_data.py --check

# 執行資料、連結與色盤契約測試
python3 -m unittest discover -s tests

# 本機預覽（開啟 http://localhost:8000/）
python3 -m http.server 8000
```

- **相關規格與設計文件**：
  - Agent 與維護契約：[AGENTS.md](./AGENTS.md)
  - 引擎與幾何規格：[docs/isometric-world-spec.md](./docs/isometric-world-spec.md)
  - 地圖分區與座標藍圖：[docs/world-map-spec.md](./docs/world-map-spec.md)
  - 效能契約：[docs/performance-spec.md](./docs/performance-spec.md)

## 部署（GitHub Pages）

在 GitHub repo 的 **Settings → Pages** 選 **Deploy from a branch**，分支選 `main`、資料夾選 `/ (root)`。發布後網址是 `https://chaochienhung.github.io/Pensieve/`。repo 根目錄的 `.nojekyll` 讓 Pages 原樣提供檔案，不經過 Jekyll。

# 遊戲規格書

「麥鬧啊！拯救麥田大作戰」的遊戲規格，內容對應目前的網頁版（2026-12-13）。

- **`遊戲規格書.pdf`**：給評審與老師看的版本，有專案概要、故事與角色、遊戲流程、畫面一覽，以及每個功能的詳細規格。
- `specs/`：用 [OpenSpec](https://github.com/Fission-AI/openspec) 寫的原始規格，共 11 份、73 條需求，PDF 第 5 章就是由這裡產生的。
  - `story-popup-book` 開場與立體書對話、`world-map` 關卡地圖
  - `level1-farming` 第一關農事、`level1-crisis-battle` 危機 PK、`level1-crisis-match` 危機消消樂
  - `level2-flour-factory` 第二關麵粉工廠、`level3-food-lab` 第三關麥食實驗所
  - `level-quiz` 關卡結尾問答、`value-stamps` 苗育秀理念字章
  - `save-system` 存檔、`app-shell` 遊戲外框（主畫面、設定、聲音、畫面縮放）
- `changes/archive/`：已完成並併進 `specs/` 的修改紀錄
  - `2026-12-13-taiwan-wheat-calendar`：第一關改成台灣小麥時程（秋、冬、早春、晚春），晚春改雨災
  - `2026-12-13-level-quiz-stamps`：三關結尾問答、勤慎／誠／樸字章、苗育秀白板與節氣
  - `2026-12-13-mockup-ui-refresh`：依設計稿換新介面與美術、紙藝立體書、加工廠正式美術與控制面板、場景配樂、戰鬥血量依稀有度區分
- `config.yaml`：OpenSpec 設定

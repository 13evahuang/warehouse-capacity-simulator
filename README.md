# 倉庫人力配置模擬器

可直接透過瀏覽器使用的靜態模擬工具。所有運算均在使用者瀏覽器中執行，無後端服務、API Key 或外部依賴。

`index.html` 保留原始介面、互動與計算邏輯。

## 部署

GitHub Repository 的 Settings → Pages → Source 選擇 GitHub Actions。每次推送至 `main` 後，Pages workflow 會自動部署。

## Notion 嵌入

在 Notion 輸入 `/embed`，貼上部署完成的 GitHub Pages 公開網址。建議嵌入高度至少 850 px，可依頁面寬度調整。

## 模型範圍

每件 40 秒、每班有效工時 8 小時；未逐小時模擬休息及待處理包裹量。介面提供分區段總產能初步驗算，並非實際營運預測。

公開網站：https://13evahuang.github.io/warehouse-capacity-simulator/

# AI 養成工坊

親手訓練一個 AI 的教學遊戲:定義問題 → 蒐集資料 → 清洗標註 → 選模型 → 訓練 → 評估 → 世界發布 → 維運迭代。

- 純前端單檔 `index.html`,零依賴、可離線、無後端。
- 神經網路為手寫的小型 MLP,真的在瀏覽器裡以反向傳播訓練。
- 進度存在瀏覽器 localStorage。

## 部署到 GitHub Pages
1. 建立新存放庫,把 `index.html` 放在根目錄並 push。
2. Settings → Pages → Source 選 `Deploy from a branch`,Branch 選 `main` / `(root)`。
3. 約 1 分鐘後即可用 `https://<帳號>.github.io/<存放庫>/` 分享給學生。

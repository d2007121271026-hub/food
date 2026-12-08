# 好食光｜線上美食商城

一個以 HTML、CSS、JavaScript 製作的響應式美食購物網站範例。

## 專案檔案

- `index.html`：網站畫面、商品搜尋/分類、購物車與訂單表單。
- `data.json`：商店資訊、商品分類與商品資料。
- `database.sql`：MySQL 8.0 資料庫與資料表結構。
- `README.md`：本說明文件。

## 如何啟動

建議使用 Visual Studio Code 的 Live Server，或在專案資料夾開啟終端機執行：

```bash
python -m http.server 8000
```

再用瀏覽器開啟 `http://localhost:8000`。

請不要直接雙擊 `index.html`，因為瀏覽器可能會限制讀取 `data.json`。若 JSON 載入失敗，網站仍會使用內建商品資料顯示。

## 網站功能

1. 瀏覽主餐、甜點、飲料。
2. 依商品名稱、描述搜尋。
3. 加入購物車、調整數量、移除商品。
4. 自動計算購物車總額。
5. 填寫姓名、電話、取餐方式與備註，建立示範訂單。
6. 訂單資料暫存在瀏覽器 `localStorage`。

## 資料庫

使用 MySQL 8.0。可透過 MySQL Workbench 匯入 `database.sql`，建立 `food_market` 資料庫與分類、商品、訂單及訂單明細資料表。

## 重要限制

目前是可在瀏覽器操作的前端展示版本，**尚未連接後端 API、MySQL、線上付款或真實配送**。結帳只會把示範訂單存到目前瀏覽器的 localStorage，不會真的送出訂單。若要正式營運，需另外開發後端服務、資料庫連線、訂單管理、付款與個資保護機制。

## 修改商品

編輯 `data.json` 的 `products` 陣列即可調整商品名稱、分類、價格、描述及圖片網址。商品 `id` 請保持唯一。

# Firebase 遷移指南（小學生版）

你的舊系統像這樣：

1. `index.html` 問 Apps Script：「菜單有什麼？」
2. 客人送出訂單，Apps Script 寫進 Google Sheet 的 `Orders`
3. Apps Script 扣 Google Sheet 的 `Inventory` 庫存
4. `admin.html` 問 Apps Script：「現在有哪些訂單？」

新的 Firebase 版本像這樣：

1. `index.html` 直接讀 Firestore 的 `menu`
2. 客人送出訂單時，用 Firestore transaction 同時做四件事：產生訂單號、寫入 `orders`、扣 `menu.stock`、更新餐券累計號
3. `admin.html` 用 Firebase Auth 登入
4. 管理員讀 `orders`，並可把訂單改成 `已付款`、`已取餐`、`不成立`

## 你會用到的 Firebase 服務

- Cloud Firestore：放菜單、訂單、每日流水號、餐券累計數
- Authentication：保護 `admin.html`
- Spark plan：免費方案即可先開始

## 第 1 步：建立 Firebase 專案

1. 打開 https://console.firebase.google.com/
2. 點 `Add project` / `新增專案`
3. 專案名稱可填 `online-order-system`
4. Google Analytics 可以先選 `Disable` / `停用`
5. 點 `Create project`

可能錯誤：

- 不要選錯 Google 帳號，之後 Firestore 和 Auth 都會掛在這個專案。
- 專案名稱不是網站網址，填好記得自己認得就可以。

## 第 2 步：建立 Web App 並填入設定

1. 進入 Firebase 專案
2. 點左上齒輪 `Project settings`
3. 在 `General` 頁面往下找 `Your apps`
4. 點 `</>` Web 圖示
5. App nickname 填 `Online Order Web`
6. 不需要勾 Firebase Hosting，因為你已經用 GitHub Pages
7. 點 `Register app`
8. Firebase 會給你一段 `firebaseConfig`
9. 打開本專案的 `firebase-config.js`
10. 把 `apiKey`、`authDomain`、`projectId`、`storageBucket`、`messagingSenderId`、`appId` 貼進去

可能錯誤：

- `firebaseConfig` 不是密碼，可以放在 GitHub Pages。
- 但是管理員密碼絕對不要寫進 HTML 或 JS。
- 如果 `projectId` 貼錯，畫面會一直讀不到資料。

## 第 3 步：開啟 Firestore

1. Firebase Console 左側點 `Build`
2. 點 `Firestore Database`
3. 點 `Create database`
4. 模式先選 `Production mode`
5. 地區選離你近的，例如 `asia-east1` 或 Firebase 提供的亞洲區
6. 點 `Enable`

可能錯誤：

- 不要選 Test mode 長期使用，Test mode 像大門打開。
- 地區建立後通常不能隨便改，先選亞洲區比較適合台灣/馬來西亞使用者。

## 第 4 步：貼上 Firestore Rules

1. Firestore Database 頁面上方點 `Rules`
2. 打開本專案的 `firestore.rules`
3. 把 `your-admin-email@example.com` 改成你的管理員 Email
4. 把整份內容貼到 Firebase Console 的 Rules 編輯器
5. 點 `Publish`

可能錯誤：

- `firebase-config.js` 的 `window.firebaseAdminEmail` 要和 `firestore.rules` 裡的 Email 一模一樣。
- Email 大小寫盡量都用小寫。
- 貼完 rules 後若忘記按 `Publish`，規則不會生效。

重要警告：

- 因為你使用 GitHub Pages + Spark plan，客人送單是前端直接寫 Firestore。
- 這種做法適合小型內部/校園/低風險點餐。
- 如果未來有人惡意亂扣庫存或洗單，真正完整防護需要 Cloud Functions，但 Cloud Functions 通常需要 Blaze 方案。

## 第 5 步：開啟 Authentication 管理員登入

1. Firebase Console 左側點 `Build`
2. 點 `Authentication`
3. 點 `Get started`
4. 點 `Sign-in method`
5. 選 `Email/Password`
6. 打開第一個 `Email/Password`
7. 點 `Save`
8. 到 `Users` 分頁
9. 點 `Add user`
10. Email 填你在 rules 裡設定的管理員 Email
11. Password 設一組強密碼
12. 點 `Add user`

可能錯誤：

- `admin.html` 現在不是輸入舊的 Token，而是輸入 Firebase Auth Email 和密碼。
- 如果 Email 和 rules 裡不同，登入成功也會被拒絕看訂單。

## 第 6 步：把 Excel Inventory 搬到 Firestore 的 menu

你原本 Apps Script 的 `Inventory` 欄位是：

- A：id
- B：name
- C：price
- D：stock
- E：category
- F：image
- G：description

Firestore 建法：

1. Firestore Database 點 `Data`
2. 點 `Start collection`
3. Collection ID 填 `menu`
4. 第一筆 Document ID 填餐點 id，例如 `1`
5. 新增欄位：
   - `id`：string，例如 `1`
   - `name`：string
   - `price`：number
   - `stock`：number
   - `category`：string
   - `image`：string
   - `description`：string
   - `sortOrder`：number
6. 點 `Save`
7. 每一個餐點都照這樣新增一份 document

可能錯誤：

- `price` 和 `stock` 一定要選 `number`，不要選 `string`。
- Document ID 建議跟 `id` 一樣，例如 doc ID 是 `3`，欄位 `id` 也填 `3`。
- `category` 要和 `index.html` 分類按鈕文字一致，不然餐點會讀到但不出現在目前分類。
- `image` 如果是外部網址，請用 `https://`；如果是本機圖片，就填像 `myimage.jpg` 這種相對路徑。

## 第 7 步：部署到 GitHub Pages

1. 確認已修改：
   - `firebase-config.js`
   - `firestore.rules` 已貼到 Firebase Console 並 Publish
   - Firestore `menu` 已有資料
2. 把檔案 push 到 GitHub
3. 等 GitHub Pages 部署完成
4. 打開：
   - 客人頁：`https://coolslayerxd.github.io/Online_Order_System/`
   - 管理頁：`https://coolslayerxd.github.io/Online_Order_System/admin.html`

可能錯誤：

- 客人頁一直停在載入：通常是 `firebase-config.js` 沒填好，或 Firestore `menu` 沒資料。
- 送單失敗 `Missing or insufficient permissions`：通常是 Rules 沒貼、沒 Publish、或欄位型別錯。
- 管理頁登入失敗：檢查 Authentication 是否已開 Email/Password，以及使用者是否真的建立。
- 管理頁登入成功但看不到訂單：檢查 rules 和 `firebase-config.js` 的管理員 Email 是否完全一致。

## Firestore collection 結構

`menu/{itemId}`

```json
{
  "id": "1",
  "name": "Nasi Lemak",
  "price": 12,
  "stock": 50,
  "category": "馬來西亞",
  "image": "myimage.jpg",
  "description": "餐點描述",
  "sortOrder": 1
}
```

`orders/{orderId}` 會由系統自動建立。

`counters/{yyyyMMdd}` 會由系統自動建立。

`ticketCounts/{itemId}` 會由系統自動建立。

## 免費額度提醒

以 500 單/天粗估通常可以先用 Spark：

- 客人讀菜單會產生 reads
- 送單 transaction 會讀寫菜單、counter、ticketCounts、orders
- 管理頁會用 Firestore realtime listener 監聽最新訂單，第一次會讀一批資料，之後主要讀新增或變更的訂單

如果訂單變多，第一個要改的是 `admin.html` 的 `limit(MAX_DISPLAY_PER_COL * 4)`：數字越大，看得到的歷史訂單越多，但 reads 也越高。

# D2R 非天梯拍賣市集

架在 GitHub Pages 上的 D2R 非天梯物品拍賣頁面（戒指、護身符、頭環、咒符，以及自訂類別）。

- 前台：`https://<你的帳號>.github.io/<repo 名稱>/`
- 管理後台：網址後面加上 `#admin`

## 檔案

| 檔案 | 用途 |
| --- | --- |
| `index.html` | 整個網站（前台 + 截圖上架 + 管理後台） |
| `data/listings.json` | 所有刊登資料與網站設定，由管理後台自動更新 |
| `images/` | 上傳的物品截圖與自訂樣式圖片，由管理後台自動建立 |

## 更新網站（已經架好的人）

只要把 repo 裡的 `index.html` 換成新版就好。**不要**覆蓋 `data/listings.json` 和 `images/`，那是你的刊登資料。舊的刊登資料不用轉換，新版可以直接讀。

## 第一次設定

1. 建立一個 **Public** repository，把 `index.html`、`data/listings.json`、`README.md` 上傳上去。
2. Settings → Pages → Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)` → Save。
3. 建立權杖：GitHub 右上角頭像 → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token
   - Repository access：**Only select repositories** → 選這個 repo
   - Permissions → Add permissions → **Contents** → 權限選 **Read and write**
   - 產生後複製 `github_pat_...` 開頭的權杖
4. 開啟 `https://<你的帳號>.github.io/<repo 名稱>/#admin`，填入帳號、repo 名稱、權杖，按「連線並登入」。

## 截圖上架（登入後上方的「截圖上架」）

1. 先填「上架預設值」：模式、平台、區域、聯絡方式（全部刊登都是非天梯）。
2. 用電腦版 Chrome 或 Edge，遊戲設為「視窗化」或「無邊框視窗」，按「選取遊戲視窗」選 D2R，再按「開啟置頂視窗」。**置頂視窗開著時才會自動擷取。**
3. 把滑鼠移到裝備上，素質方塊停住一下就會擷取（等待秒數在 管理後台 → 設定 → 截圖等待秒數）。
4. 在確認視窗：
   - 名稱欄打字會列出資料庫的暗金、套裝、符文之語和魔法咒符，選了之後屬性會變成表單，只有會變動的數值要填。
   - 「＋ 新增詞條」可以手動加屬性；方塊沒截完整可以按「重新框選」在整個畫面上重框。
   - 戒指、咒符可以選樣式（不選也可以）；在「價格」分頁設定符文或以物易物。
5. 按「儲存並上架」直接發佈；或按「儲存」先存到擷取區，之後再上架。
6. 同樣的物品有好幾件時，在「價格」分頁填「庫存數量」，並選「一件一件賣」（價格是每件）或「整批賣」（價格是全部）。賣出時按「標記已售出」，一件一件賣會自動減少庫存，賣完才變成已售出。

管理後台的「⬇ 匯出上架清單」可以把販售中的裝備存成文字檔。

## 管理後台 → 設定

- **符文價值**：以 #31 喬 = 1 設定各符文的比值，拍賣所的價格排序、售價旁的數字、「💎 符文價值參考」都依這個比值。
- **網站說明**：拍賣所上方「ℹ 網站說明」的內容（上線時間、交易說明等）。
- **截圖等待秒數**：素質方塊停住多久才擷取（存在這台電腦的瀏覽器）。
- **戒指 / 咒符樣式圖片**：可以換成自己截的高畫質圖。
- **買家聊天（tawk.to）**：貼上 tawk.to 的 Direct Chat Link，拍賣所右下角就會出現聊天視窗，物品頁多一個「💬 詢問這件」：買家先填名稱、希望交易時間，確認物品訊息後，整段訊息會帶進聊天室，買家按 Enter 送出。用 tawk.to 的手機 app 回覆。
- **買家聊天室（Firebase）**：設定後會取代 tawk.to。買家每詢問一件物品就開一個獨立聊天室，你在上方「💬 聊天」回覆。設定方式見下方。
- 文字辨識引擎、預設聯絡方式。

## 買家聊天室（Firebase）設定

免費方案（Spark）就夠用，不用綁信用卡。全部用電腦瀏覽器操作，大約 10～15 分鐘。

1. 到 https://console.firebase.google.com 用你的 Google 帳號登入 →「建立專案」，名稱隨意（例如 d2r-market）。Google Analytics 可以關掉。
2. 左側「建構」→ **Authentication** →「開始使用」→「登入方式」分頁，啟用兩個：
   - **匿名**（買家用，不用註冊帳號）
   - **Google**（你自己登入用）
3. 同一頁的「設定」分頁 →「已授權網域」→「新增網域」，填你的網站網域，例如 `你的帳號.github.io`（不用 https 和路徑）。
4. 左側「建構」→ **Firestore Database** →「建立資料庫」→ 位置選 `asia-east1（台灣）` → 選「正式版模式」→ 建立。
5. 左上齒輪 →「專案設定」→「一般」最下面「你的應用程式」→ 點網頁圖示 `</>` → 取個暱稱 → 註冊（不用勾 Hosting）→ 複製畫面上 `const firebaseConfig = { ... };` 那一整段。
6. 到你網站的「管理後台 → 設定 → 買家聊天室（Firebase）」：
   1. 把 firebaseConfig 整段貼上，下面填**你的 Google 信箱**（第 2 步登入用的那個），按「儲存」。網站只會存信箱加密後的代碼，別人看不到你的信箱。
   2. 按「產生安全規則」，規則會自動複製。
   3. 回到 Firebase →「Firestore Database」→「規則」分頁 → 全部刪掉、貼上 →「發布」。
7. 重新整理網站 → 上方「💬 聊天」→「用 Google 帳號登入」。看到聊天室列表就完成了。

說明：
- firebaseConfig 裡的 apiKey 本來就是公開的，真正擋住別人的是第 6 步的安全規則：買家只看得到自己的聊天室，所有聊天室只有你的 Google 帳號看得到。
- 要關掉網站聊天室：把設定欄位清空後儲存，就會回到 tawk.to（如果有設定）。
- 買家的聊天室記在他的瀏覽器裡，換電腦或清除瀏覽資料就看不到舊聊天室（你這邊還是看得到）。
- 你沒開著網站時不會有手機推播；開著「💬 聊天」頁時，有新訊息會有提示音，也可以開桌面通知。


### 聊天室連結、站長收購（需要更新安全規則）

- **聊天室連結**：買家在聊天室上方按「🔗 聊天室連結」，存起來後，換手機或電腦打開連結就能回到同一個聊天室。拿到連結的人都能看到那個聊天室，所以請買家不要公開貼出。
- **站長收購**：上方「📥 站長收購」。你在這裡列出想收的物品、收購價、數量和條件（登入後按「＋ 新增收購」），資料存在 listings.json。訪客按「💬 我有這件」會開一個和你的聊天室。
- **更新網站後，請到「管理後台 → 設定 → 買家聊天室」重新按「產生安全規則」，貼到 Firebase → Firestore → 規則 → 發布。** 沒更新規則的話，新聊天室（包含「詢問這件」和「我有這件」）和聊天室連結都會失敗。

### 分享圖卡、物品連結

物品頁的「🖼 分享圖卡」會產生一張有物品屬性和價格的圖片，可以下載、複製或直接分享到其他 app。圖卡下方的「物品連結」（網址結尾是 `#item-物品編號`），打開就會直接顯示那件物品。

## 注意

- 權杖只存在你登入那台裝置的瀏覽器裡。不要把權杖貼到任何其他地方，也不要寫進 repo 的檔案。
- 別人也能打開 `#admin`，但沒有權杖就無法讀寫任何東西。
- 每次上架或修改都會在 repo 產生一筆 commit；GitHub Pages 約 1 分鐘後更新，其他人才會看到。
- 刊登資料都在 git 歷史裡，改錯了可以從 commit 紀錄還原。

## 資料來源

- 暗金、套裝、符文之語、魔法咒符詞綴的屬性與數值範圍：[blizzhackers/d2data](https://github.com/blizzhackers/d2data)（MIT License, Copyright (c) 2020 blizzhackers）。
- 獄火重生繁體中文物品名稱、詞綴名稱：[yatyricky/d2r-loot-filter](https://github.com/yatyricky/d2r-loot-filter) 收錄的遊戲字串（item-names、item-nameaffixes）。
- 繁體中文屬性文字、符文之語名稱：[elmagnificogi/diablo2_resurrected_filter](https://github.com/elmagnificogi/diablo2_resurrected_filter) 收錄的遊戲字串（item-modifiers、item-runes）。
- 2.6 / 3.0 新符文之語的中文名稱：[D2R World 新舊翻譯對照](https://d2r.world/zh-TW/info/misc/translates/runewords)。
- 技能的官方繁體中文名稱：[波波攻略島 新舊譯名對照](https://bobogameguides.com/diablo2/misc/translations.html)。
- 戒指、咒符樣式預設圖：直接連結 Blizzard 官方 classic.battle.net 的物品圖片，沒有存放在本網站。
- Diablo II: Resurrected 與相關名稱、圖片為 Blizzard Entertainment 所有；本網站為玩家自製，與 Blizzard 無關。

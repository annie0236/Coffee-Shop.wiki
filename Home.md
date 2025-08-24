🛒 Shopping System (hw5)
📌 專案介紹

本專案是一個使用 Java + MySQL 開發的購物系統，搭配 Eclipse + Maven 架構，並採用 MVC 與 DAO Pattern 設計。
主要功能包含會員登入、會員管理、訂單管理，以及將資料匯出成 Excel 報表。

此專案的目標是模擬一個小型電商後台，讓開發者熟悉 Java 與資料庫整合、物件導向設計、以及檔案處理 (Apache POI)。

⚙️ 使用技術

程式語言：Java (JDK 17+)

框架/工具：

Maven (管理相依套件)

Apache POI (Excel 匯出)

WindowBuilder (Swing UI 設計)

資料庫：MySQL 8.x

架構模式：MVC + DAO

📂 專案結構
hw5/
 ├─ src/
 │   ├─ controller/    → 控制器 (會員登入、訂單操作)
 │   ├─ model/         → 資料模型 (Member, Porder)
 │   ├─ service/       → 服務層 (商業邏輯)
 │   ├─ util/          → 工具類別 (Tool, CreateExcel)
 │   └─ view/          → Swing 介面
 ├─ resources/
 │   └─ db.properties  → 資料庫設定
 ├─ pom.xml            → Maven 設定檔
 └─ README.md          → 專案說明 (本檔案)

🚀 功能特色

會員系統

會員註冊、登入、修改資料、刪除帳號

訂單管理

新增、查詢、修改、刪除訂單

Excel 匯出

匯出會員清單與訂單資訊至 .xlsx

圖形介面

透過 Swing / WindowBuilder 建立簡單的 GUI

🗄️ 資料庫設計

資料庫名稱：shopping

主要資料表：

member (會員資料)

porder (訂單資料)

📌 匯入方式：
使用 MySQL Workbench → 匯入 shopping.sql (schema + 初始資料)。

▶️ 執行方式

Clone 專案：

git clone https://github.com/yourusername/hw5.git


匯入 MySQL 資料庫 (執行 shopping.sql)

在 resources/db.properties 中修改你的 MySQL 帳號/密碼

使用 Eclipse 開啟專案並透過 Maven 下載依賴

執行 Login3.java 進入登入介面

📊 範例畫面

（可在此放專案執行截圖，如登入畫面 / Excel 匯出結果）

📌 未來計畫

新增購物車功能

支援 RESTful API

優化 UI/UX

增加會員權限控管
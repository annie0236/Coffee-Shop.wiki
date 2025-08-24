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

要不要我幫你直接 把這個 README.md 檔案寫進你的 hw5 專案裡（生成好 .md 檔案）？這樣你解壓縮後就能直接放到 GitHub。

你說：
用git hub 的wiki
ChatGPT 說：

了解 👍
如果你想要像 GitHub Wiki 那樣的介紹，我可以幫你把 hw5 專案的文件拆成多頁 Wiki（像手冊一樣），而不是單純一個 README.md。

Wiki 一般常見的結構如下：

📝 Wiki 目錄建議

Home

專案簡介

使用技術

主要功能

Installation (安裝教學)

環境需求 (JDK, MySQL, Maven, Eclipse)

專案下載與設定

資料庫匯入步驟

Project Structure (專案架構)

MVC + DAO 說明

資料夾結構圖

每個資料夾的用途

Database (資料庫設計)

Schema 圖

member 表格設計

porder 表格設計

Features (功能說明)

會員系統 CRUD

訂單管理

Excel 匯出功能 (Apache POI)

Swing UI 頁面

How to Run (執行方式)

Eclipse 執行流程

登入介面截圖

匯出 Excel 示範

Future Plans (未來計畫)

新功能展望

改進方向

📌 範例內容（像 Wiki 風格）

Home

Shopping System (hw5)

這是一個使用 Java + MySQL 開發的購物系統，並採用 MVC + DAO 設計模式。
功能包含會員登入、訂單管理、Excel 匯出，並搭配 Swing UI 操作介面。

Installation

安裝需求

JDK 17+

MySQL 8.x

Eclipse + Maven

Apache POI

設定步驟

Clone 專案

匯入 MySQL 資料庫 (shopping.sql)

修改 db.properties

Eclipse 執行 Login3.java

Database

資料表

member

id (PK)

username

password

email

porder

id (PK)

member_id (FK)

product_name

quantity

price

我可以幫你直接 產生好一份 Wiki 的 Markdown 檔案集合 (像 Home.md、Installation.md、Database.md 等)，你只要上傳到 GitHub Wiki 就能用了。

要不要我幫你把這份專案轉成 Wiki 目錄 + 多個 .md 檔案，打包給你上傳？
# 🏥 醫療好評網：遊戲化的醫療評價網站

> 用任務與點數把就醫評價、衛教與討論帶進日常，讓民眾平時就重視健康。

![我的任務頁：完成任務累積點數](docs/readme/medical-review-tasks.jpg)

| 類型 | 期間 | 線上原型 |
|---|---|---|
| 跨領域團隊，以 Scrum 協作 | 2022 年 9–12 月 | [GitHub Pages](https://medical-services-team.github.io/BoostrapTest/home.html) |

## 🎯 這是什麼

醫療評價與衛教社群網站的介面原型。民眾可以評價醫師與醫院、在疾病討論區交流，並透過任務累積點數。

## 💡 為什麼做

多數人只在生病時才想到醫療。我們希望把衛教、例行檢測與疾病預防帶進日常，用遊戲化提高民眾參與的動機。

## 🕹️ 怎麼用

1. 首頁依疾病分類瀏覽討論區，例如心臟。
2. 使用搜尋與比較功能，閱讀文章與常見問題。
3. 在「我的任務」完成任務，例如連續登入、為醫師或醫院留下評論、在討論區發文，即可領取點數。
4. 用點數開通討論區或文章，在「我的作品」頁查看自己的成果。

## 🛠️ 怎麼實作

| 功能 | 技術 |
|---|---|
| 各頁面版型與元件 | HTML、CSS、Bootstrap |
| 頁首、側欄、頁尾拆成共用檔案，各頁載入 | JavaScript include |
| 貼文內容從 JSON 讀取後顯示 | JavaScript `fetch`、JSON |
| 上線展示 | GitHub Pages |

本機瀏覽：用任一靜態伺服器開啟專案根目錄（例如 VS Code 的 Live Server），再打開 `home.html`。

## 🙋 我負責的部分（胡芸毓）

- 以 PO 身分統籌進度、訂定開會規範，並規劃與帶組員學寫程式（練習場見 [ReactTeamTest](https://github.com/Medical-Services-Team/ReactTeamTest)）。
- 接洽醫療人員，了解專業知識與真實需求。
- 前端開發：「我的任務」、討論區、「我的作品」，以及共用的頁首和側欄。

## 📍 完成到哪

- ✅ 介面原型可在 GitHub Pages 瀏覽。
- ℹ️ 這是純前端的原型，沒有後端或資料庫：貼文從 `js/info.json` 讀取，任務進度是示範資料。

## 🔗 去哪看成果

- [線上原型](https://medical-services-team.github.io/BoostrapTest/home.html)
- [作品集專案頁](https://yunyu-web-digital-profile.vercel.app/projects/medical-review-platform)

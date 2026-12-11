# English in Motion

**A little closer to your future.**
每天一點英文，離嚮往的未來更近一點。

English in Motion 是一個以手機為主的 IELTS 英文自主學習網站。它把單字、聽力、閱讀與口說拆成 3–15 分鐘的小練習，讓忙碌的上班族與在職進修者，能在通勤、午休、等車這些零碎時間，打開就學。

> 本專案為課程作業，依照「Goal → Persona → User Story → Eval → User Test」五步流程製作。

---

## 產品理念

- **陪伴，而不是考試**：介面不製造壓力。不使用連續學習天數、徽章或排行榜，完成時只呈現真實的學習成果。
- **打開就能開始**：首頁直接給出「今日推薦」，不需要註冊、登入或閱讀操作說明。
- **先猜，再揭曉**：每一題都先讓使用者思考，再立即回饋正誤、原因與下一步。
- **隨時中斷，隨時繼續**：做到一半離開，下次回來會從同一個地方接著練。

## 功能

| 模組 | 內容 | 互動方式 |
|---|---|---|
| **單字** | 8 個主題 × 6 字，共 48 字（日常生活、教育、科技、環境、文化、媒體、社會議題、學術研究） | 一組 6 個字：先從四個選項猜意思，再揭曉詞性、音標、例句、搭配詞與近義詞比較；答錯的字自動進入「待複習」，連續答對 2 次後移除；可收藏 |
| **聽讀** | 4 篇原創短文（基礎／中階／進階），每篇 4 題 | ①只聽不看先作答 → ②對答案 → ③打開原文，跟著逐句高亮重聽；可調整語速、點任一句重聽，並標出每題答案的依據句 |
| **口說** | 3 題（IELTS Speaking Part 1／2／3） | 五個步驟：組句 → 跟讀 → 關鍵字挖空 → 只剩關鍵字 → 獨立口說；每一步都可以錄下自己的回答並回放 |
| **今天** | 首頁 | 今日推薦、三個學習模組、累積成果、8 個主題的掌握度 |

## 怎麼使用

1. 用手機瀏覽器開啟網站（建議使用最新版 Safari 或 Chrome）。
2. 在首頁按「今日推薦」的開始按鈕，或從下方選擇單字、聽讀、口說。
3. 依畫面底部的主要按鈕往下一步走：「下一個字」、「對答案」、「下一步：跟讀」等。
4. 第一次使用口說錄音時，瀏覽器會詢問麥克風權限，請選擇「允許」。
5. 想停下來時直接關掉頁面即可，下次打開會從上次的位置繼續。

## 檔案結構

```
english-in-motion/
├── index.html          網站本體（v2，單一 HTML 檔，不需安裝或建置）
├── README.md           本說明
├── SPEC.md             產品規格卡：Goal、Persona、User Story、驗收條件
├── DESIGN_LOG.md       v1 → v2 的設計迭代紀錄與測試結果
└── versions/v1/        第一版網站與規格卡的備份（可由 /versions/v1/ 開啟）
```

## 教材來源

- **原創教材**：所有單字例句、中文解說、近義詞比較、聽讀短文與題目、口說示範答案，都是為本專案撰寫的原創教學內容，沒有複製 IELTS 官方或其他出版社的題目。短文中的公司、調查與人物情境是教學用的虛構內容。
- **題型參考**（外部資料，僅參考題型與考試架構）：
  - [IELTS 官方網站](https://ielts.org/)
  - [IELTS 官方備考資源](https://ielts.org/take-a-test/preparation-resources)
  - [IELTS Academic 考試架構](https://ielts.org/take-a-test/test-types/ielts-academic-test)
  - [IELTS Academic 聽力題型](https://ielts.org/take-a-test/test-types/ielts-academic-test/ielts-academic-format-listening)
  - [IELTS Academic 閱讀題型](https://ielts.org/take-a-test/test-types/ielts-academic-test/ielts-academic-format-reading)
  - [IELTS Academic 口說題型](https://ielts.org/take-a-test/test-types/ielts-academic-test/ielts-academic-format-speaking)
  - [British Council LearnEnglish](https://learnenglish.britishcouncil.org/)
- 音標採英式發音標記（IPA），拼字採英式拼法。
- 示範語音由使用者瀏覽器內建的語音合成朗讀，不是真人錄音。

## 使用限制

- **學習紀錄只存在這台裝置的瀏覽器**（localStorage）：不會上傳。清除瀏覽器資料、使用無痕模式或換裝置，紀錄都不會保留，也無法跨裝置同步。
- **語音朗讀依賴瀏覽器**：聲音與口音因裝置而不同；部分瀏覽器不支援時，網站會顯示提示，仍可閱讀文字作答。
- **錄音需要 HTTPS 與麥克風權限**：錄音只暫存在這次瀏覽中，不會上傳或儲存，離開口說頁面就會清除。直接用電腦打開本機的 index.html 檔案時，部分瀏覽器會禁止錄音。
- **口說沒有 AI 評分**：使用者需自行回放錄音、對照示範答案。
- **教材範圍有限**：目前有 48 個單字、4 篇短文、3 題口說，不包含寫作與完整模擬考。
- 這是課程作業原型，不是 IELTS 官方產品，也不保證考試成績。

## 測試狀態

| 項目 | 狀態 |
|---|---|
| 自動化測試（無頭瀏覽器，375／390／768／1280px，每種寬度 151 項） | ✅ 全部通過（詳見 DESIGN_LOG.md 第 8 節） |
| iPhone Safari、Android Chrome 實機操作 | ⬜ 尚未進行 |
| 實機語音朗讀與逐句高亮同步 | ⬜ 尚未進行 |
| 實機麥克風錄音與回放 | ⬜ 尚未進行 |
| 符合 Persona 的真人使用者測試（User Test） | ⬜ 尚未進行 |

> 自動化測試中，語音與麥克風使用模擬版本，因此不代表實機上的語音與錄音已經驗證。

## 隱私

本網站不需要帳號，不收集、不上傳任何個人資料，也沒有使用分析工具或第三方追蹤程式。

# 每日日文＋英文新聞學習版

網站：https://ksw2000.github.io/daily-news-study/

這個 repo 收錄每天的日文與英文新聞學習版，由かしわ的個人 AI 助理「むぎ」整理，每天早上 **07:30（Asia/Taipei）** 自動更新，新增一份以日期命名的 markdown 檔（例如 `2026-12-23.md`），並透過 GitHub Actions 轉成 HTML 部署到上面的網站。

## 內容與程度

每天固定 6 則新聞：

- **日本日文新聞 3 則**：平日以經濟、科技、社會、生活為主；週末改為文化、動畫／音樂、旅遊、美食、科學等非商業話題。程度以 JLPT N2 左右為基準，N3 以內的單字不標注，N2、N1 或更難的單字附平假名讀音與中文意思，每則最多 5 個。
- **美國英文新聞 3 則**：平日以商業、科技、半導體、AI、就業、利率為主；週末改為美國文化、生活、科學、太空、運動、娛樂等非商業話題。程度以台灣高中一年級為基準，較難的單字附 KK 音標與中文解釋，每則最多 5 個。

每則包含標題、2〜3 句摘要、單字標註與來源連結（以新聞標題作為連結文字）。選題會避開與前兩天重複的同一事件。

## 如何復現

1. 每天 07:30，由 AI 助理查證當日或前一日的新聞，依上面的程度規則寫成一份 markdown，檔名為日期（`YYYY-MM-DD.md`），推送到這個 repo 的 `main` 分支。
2. Push 觸發 `.github/workflows/pages.yml`：GitHub Actions 從 npm 安裝 [hackmd-to-html-cli](https://www.npmjs.com/package/hackmd-to-html-cli)（`npm install -g hackmd-to-html-cli`），用 `hmd2html` 把所有日期 md 轉成 HTML，並產生索引頁。
3. 轉換結果透過 GitHub Pages 部署，網站即自動更新。

本機也可以手動轉換：

```bash
npm install -g hackmd-to-html-cli
hmd2html -i 2026-12-23.md -d ./_site
```

## 說明

新聞摘要由 AI 整理，內容以來源連結的原文為準。學習版的程度設定是為了配合一位準備前往日本、目標進入在日美國公司工作的工程師的日文與英文學習。

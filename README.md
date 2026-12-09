# HW5 Part B：AI 設計審查（group-waterfall）報告投影片

用 [Slidev](https://sli.dev) 做的投影片，push 到 main 後由 GitHub Actions 自動發布到 GitHub Pages。

- 內容來源：group-waterfall SDS 附錄 A（設計審查紀錄）、附錄 B（prompt 與 AI 輸出）
- 實作與 CI：ntust-swe-project/group-waterfall PR #10

## 結構

- `slides.md`：封面，並依序載入 `pages/` 下的每一頁
- `pages/`：一頁一個 Markdown 檔，要改哪頁就改哪個檔
- `global-bottom.vue`：背景
- `style.css`：共用樣式

共編：改完 push 到 main，GitHub Actions 會自動重新部署。

## 本機預覽

```bash
npm ci
npx slidev        # 開發模式
npx slidev build  # 輸出到 dist/
```

版面與轉場樣式參考 [BaizeAI/talks](https://github.com/BaizeAI/talks)（Apache-2.0）。

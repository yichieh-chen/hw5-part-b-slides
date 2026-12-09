---
class: py-10
---

# 我們交給 AI 什麼

<span>設計來源、審查面向、以及我們刻意不給的東西</span>

<div mt-6 />

<div grid grid-cols-3 gap-3 h-78>

<v-clicks>

<div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm h-full>
  <div flex items-center bg="white/10" px-3 py-2 rounded-md>
    <div i-carbon:document text-blue-300 text-sm mr-2 />
    <div font-semibold>設計來源</div>
  </div>
  <div px-4 py-3 flex flex-col gap-3>
    <div><div text-sm font-medium>第 2 章 元件表</div><div text-xs opacity-70>模組清單</div></div>
    <div><div text-sm font-medium>第 3 章 D1～D4</div><div text-xs opacity-70>已做過的設計決定</div></div>
    <div><div text-sm font-medium>4.2 Station、4.3 危機與時間</div><div text-xs opacity-70>Component 2、3 的類別</div></div>
    <div><div text-sm font-medium>兩張類別圖</div><div text-xs opacity-70>class-station-crisis（PR #9）、class-colonist-control</div></div>
  </div>
</div>

<div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm h-full>
  <div flex items-center bg="white/10" px-3 py-2 rounded-md>
    <div i-carbon:search text-amber-300 text-sm mr-2 />
    <div font-semibold>審查方式</div>
  </div>
  <div px-4 py-3 flex flex-col gap-3>
    <div><div text-sm font-medium>獨立的 AI agent</div><div text-xs opacity-70>Claude Opus 5.5，只看得到 prompt</div></div>
    <div><div text-sm font-medium>耦合・內聚・資訊隱藏・SOLID</div><div text-xs opacity-70>四個審查面向</div></div>
    <div><div text-sm font-medium>每條建議五個欄位</div><div text-xs opacity-70>元素、原則、為什麼重要、具體改法、回歸測試</div></div>
  </div>
</div>

<div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm h-full>
  <div flex items-center bg="white/10" px-3 py-2 rounded-md>
    <div i-carbon:locked text-green-300 text-sm mr-2 />
    <div font-semibold>沒有給的</div>
  </div>
  <div px-4 py-3 flex flex-col gap-3>
    <div><div text-sm font-medium>密碼、API key</div><div text-xs opacity-70>prompt 裡完全沒有</div></div>
    <div><div text-sm font-medium>個人資料</div><div text-xs opacity-70>組員姓名改成「組員 A／B」</div></div>
    <div><div text-sm font-medium>決定權</div><div text-xs opacity-70>收或不收由我們決定</div></div>
  </div>
</div>

</v-clicks>

</div>

<div v-click mt-5 flex justify-center>
  <div border="2 solid white/5" bg="white/5" backdrop-blur-sm rounded-lg px-6 py-3 flex items-center gap-3>
    <div i-carbon:document-attachment text-yellow-300 text-2xl />
    <span>完整 prompt 與 AI 輸出原文：SDS 附錄 B、repo <code>docs/hw5/part-b/</code></span>
  </div>
</div>

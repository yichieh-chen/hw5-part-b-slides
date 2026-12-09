---
class: py-10
---

# 心得

<span>AI 找問題，人做決定</span>

<div mt-6 grid grid-cols-2 gap-6>
  <div v-click border="2 solid white/5" bg="white/5" rounded-lg overflow-hidden>
    <div bg="white/10" px-4 py-2 flex items-center>
      <div i-carbon:thumbs-up text-green-300 text-xl mr-2 />
      <span font-bold>AI 做得好的</span>
    </div>
    <div px-4 py-3 flex flex-col gap-3 text-sm>
      <div>抓到跨章節的不一致<div text-xs opacity-60>4.2 與 IF-03 兩條 consume 路徑</div></div>
      <div>找出類別圖沒畫的循環依賴<div text-xs opacity-60>#10 GameClock ↔ Wave</div></div>
      <div>每條都附上可以直接寫的回歸測試</div>
    </div>
  </div>
  <div v-click border="2 solid white/5" bg="white/5" rounded-lg overflow-hidden>
    <div bg="white/10" px-4 py-2 flex items-center>
      <div i-carbon:user-admin text-amber-300 text-xl mr-2 />
      <span font-bold>我們要把關的</span>
    </div>
    <div px-4 py-3 flex flex-col gap-3 text-sm>
      <div>AI 不知道 D1 是刻意的取捨<div text-xs opacity-60>會一直建議拆 Station</div></div>
      <div>遊戲手感的決定不交給 AI<div text-xs opacity-60>D4 即使 AI 說得有理也一樣</div></div>
      <div>先讓測試在舊設計上失敗，才相信它</div>
    </div>
  </div>
</div>

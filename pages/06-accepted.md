---
class: py-10
---

# 為什麼接受

<span>三個代表性的例子</span>

<div mt-6 grid grid-cols-3 gap-4>

<v-clicks>

<div border="2 solid green-800" bg="green-800/15" rounded-lg overflow-hidden h-full>
  <div bg="green-800/40" px-4 py-2 flex items-center>
    <div i-carbon:checkmark-outline text-green-300 text-xl mr-2 />
    <span font-bold>#1 預留只結算一次</span>
  </div>
  <div px-4 py-3 text-sm flex flex-col gap-3>
    <div>4.2 的 <code>completeBuild()</code> 會 consume，IF-03 又讓 TaskDispatcher 呼叫 <code>consumeSupply()</code>。</div>
    <div>兩條路都走時，第二次 consume <span text-amber-300>會吃掉別人的進食預留</span>。</div>
    <div text-xs opacity-70>補強 D1，不是推翻 D1</div>
  </div>
</div>

<div border="2 solid green-800" bg="green-800/15" rounded-lg overflow-hidden h-full>
  <div bg="green-800/40" px-4 py-2 flex items-center>
    <div i-carbon:arrow-right text-green-300 text-xl mr-2 />
    <span font-bold>#2 單向依賴</span>
  </div>
  <div px-4 py-3 text-sm flex flex-col gap-3>
    <div>4.2 自己就把 Station ↔ TaskDispatcher 列為已知耦合點。</div>
    <div>改成 signal 後，Station 可以<span text-amber-300>不靠 TaskDispatcher 單獨測</span>，開局也不會有一邊是 null。</div>
  </div>
</div>

<div border="2 solid amber-800" bg="amber-800/15" rounded-lg overflow-hidden h-full>
  <div bg="amber-800/40" px-4 py-2 flex items-center>
    <div i-carbon:split text-amber-300 text-xl mr-2 />
    <span font-bold>#11 只收 FailureRules</span>
  </div>
  <div px-4 py-3 text-sm flex flex-col gap-3>
    <div>25% 剛好不觸發、119 秒不觸發是 FR-CORE-08～10 的驗收重點，<span text-amber-300>純函式才好測</span>。</div>
    <div text-xs opacity-70>不收 GameSession：單一場景的小遊戲，多一個組裝類別換不到新的可測性</div>
  </div>
</div>

</v-clicks>

</div>

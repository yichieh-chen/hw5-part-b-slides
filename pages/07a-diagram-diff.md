---
class: py-6
---

# 設計圖前後對比

<span>類別圖 Station 物資與維修這一塊，接受 #1～#3 之後（waterfall PR #13）<span text-xs opacity-60 ml-2>其餘接受項（#5、#6、#9、#10）待畫進圖</span></span>

<div mt-3 flex flex-col gap-2>

<div class="diagram-row" border="2 solid white/5" bg="white/5" rounded-lg px-3 py-1 flex items-center gap-3>
<div text-sm font-bold text-red-300 w-10 shrink-0>原本</div>
<div flex-1 min-w-0 style="max-width: 360px; margin: 0 auto">

```mermaid
classDiagram
  direction LR
  class Station {
    +requestBuild(spec, position)
    +reserveSupply(amount) bool
    +releaseSupply(amount)
    +consumeSupply(amount)
    +onFacilityDamaged(facility)
  }
  class SupplyStock {
    -int total
    -int reserved
    +reserve(amount) bool
    +release(amount)
    +consume(amount)
  }
  class TaskDispatcher
  Station "1" *-- "1" SupplyStock
  Station ..> TaskDispatcher : 建造、維修工作
  TaskDispatcher ..> Station : 物資請求、完成回報
```

</div>
</div>

<div class="diagram-row" border="2 solid white/5" bg="white/5" rounded-lg px-3 py-1 flex items-center gap-3>
<div text-sm font-bold text-green-300 w-10 shrink-0>現在</div>
<div flex-1 min-w-0>

```mermaid
classDiagram
  direction LR
  class Station {
    +requestBuild(spec, position) Facility
    +reserveSupply(amount) SupplyReservation
    +releaseSupply(reservation) bool
    +consumeSupply(reservation) bool
    +onFacilityDamaged(facility)
    +signal repair_needed(facility)
  }
  class SupplyStock {
    -int total
    -int reserved
    +reserve(amount) SupplyReservation
    +release(reservation) bool
    +consume(reservation) bool
  }
  class SupplyReservation {
    -int amount
    -bool settled
    +isSettled() bool
  }
  class TaskDispatcher
  Station "1" *-- "1" SupplyStock
  SupplyStock ..> SupplyReservation : 每筆只結算一次
  TaskDispatcher ..> Station : 請求與回報；接收維修訊號
```

</div>
</div>

</div>

<div mt-2 grid grid-cols-3 gap-3 text-xs>
  <div border="1 white/10" rounded px-3 py-2><span font-bold>#1</span> 用預留物件結算，不能再用數量扣別人的預留（已實作，PR #10）</div>
  <div border="1 white/10" rounded px-3 py-2><span font-bold>#2</span> Station 改發 signal，拿掉 Station → TaskDispatcher 的依賴</div>
  <div border="1 white/10" rounded px-3 py-2><span font-bold>#3</span> 維修去重移到 TaskDispatcher.requestRepair()</div>
</div>

<style>
.diagram-row .mermaid { display: flex; justify-content: center; }
</style>

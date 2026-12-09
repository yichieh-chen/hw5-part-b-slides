---
class: py-10
---

# 實作 #1：SupplyReservation

<span>「只結算一次」的檢查收進 SupplyStock，不變量只在一處維護</span>

<div mt-5 bg="white/5" backdrop-blur-sm border="1 white/10" rounded-lg>

```gdscript
# Station 對外的介面（D1：仍是唯一入口）
func reserveSupply(amount: int) -> SupplyReservation   # 不夠時回傳 null
func consumeSupply(res: SupplyReservation) -> bool     # 已結算過 → false
func releaseSupply(res: SupplyReservation) -> bool     # 已結算過 → false
func getSupply() -> Dictionary                         # {total, reserved, available}
```

</div>

<div mt-5 grid grid-cols-3 gap-3 text-sm>
  <div v-click border="2 solid white/5" bg="white/5" rounded-lg px-4 py-3 flex items-start gap-2>
    <div i-carbon:tag text-blue-300 text-lg mt-0.5 />
    <div><div font-medium>SupplyReservation</div><div text-xs opacity-70>記住自己是否已結算</div></div>
  </div>
  <div v-click border="2 solid white/5" bg="white/5" rounded-lg px-4 py-3 flex items-start gap-2>
    <div i-carbon:data-base text-blue-300 text-lg mt-0.5 />
    <div><div font-medium>SupplyStock</div><div text-xs opacity-70>拒絕 null 與已結算的預留</div></div>
  </div>
  <div v-click border="2 solid white/5" bg="white/5" rounded-lg px-4 py-3 flex items-start gap-2>
    <div i-carbon:security text-blue-300 text-lg mt-0.5 />
    <div><div font-medium>呼叫端</div><div text-xs opacity-70>不能再用數量去扣別人的預留</div></div>
  </div>
</div>

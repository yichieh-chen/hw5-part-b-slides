---
class: py-10
---

# 建議一覽（1/2）

<span>耦合與資訊隱藏，集中在 Station 與 Facility</span>

<div mt-5 />

| # | 建議 | 原則 | 決定 |
| --- | --- | --- | --- |
| 1 | 預留物資改用 `SupplyReservation` 物件，每筆只結算一次 | 資訊隱藏、耦合 | <span text-green-300>接受・已實作</span> |
| 2 | Station ↔ TaskDispatcher 雙向依賴 → Station 發 `repair_needed` signal | 耦合、DIP | <span text-green-300>接受</span> |
| 3 | 維修去重需要 Task 狀態 → 移到 `TaskDispatcher.requestRepair()` | 資訊隱藏、內聚 | <span text-green-300>接受</span> |
| 4 | Station 20 個方法 → 拆成 4 個窄介面 | ISP、SRP | <span text-red-300>拒絕</span> |
| 5 | `produce()`／`isAssignable()` 移到 Facility 基底，給預設值 | LSP、OCP | <span text-green-300>接受</span> |
| 6 | `Facility.neighbors()` 需要地圖 → `Station.getNeighbors()` | 耦合、LoD | <span text-green-300>接受</span> |
| 7 | 查詢回傳可改的 Facility → 改回傳唯讀 view | 資訊隱藏 | <span text-red-300>拒絕</span> |

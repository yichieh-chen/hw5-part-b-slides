---
class: py-10
---

# 接受了哪些

<span>AI 提出 14 條：9 條接受、1 條部分接受、4 條拒絕</span>

<div mt-3 text-sm class="compact-table">

| # | 建議 | 問題類型 | 接受的理由 |
| --- | --- | --- | --- |
| 1 | 預留改用 `SupplyReservation`，只能結算一次 | 資訊隱藏、耦合 | 兩條扣物資的路徑會吃掉別人的預留；補強 D1（**已實作**） |
| 2 | Station 改發 `repair_needed` signal | 耦合、DIP | 拿掉和 TaskDispatcher 的雙向依賴，Station 可以單獨測 |
| 3 | 維修去重移到 TaskDispatcher | 資訊隱藏、內聚 | 「未完成」是 Task 的狀態，Station 自己記旗標會漏清 |
| 5 | `produce()`／`isAssignable()` 放到 Facility 基底 | LSP、OCP | 呼叫端不用再判斷子類別，符合 D2 自己寫的 LSP |
| 6 | 鄰接查詢改由 `Station.getNeighbors()` 提供 | 耦合、LoD | 地圖只在 Station，Facility 不必反過來依賴 Station |
| 9 | `Crisis.apply(ctx) -> bool` | DIP、耦合 | 「沒有目標就改抽」和固定亂數種子才有地方實作（**已實作**） |
| 10 | Wave 用 callback 回報，不直接呼叫 GameClock | 耦合、DIP | 拿掉 GameClock → CrisisManager → Wave 的循環依賴 |
| 11 | 只收 `FailureRules` 純函式 | SRP、內聚 | 25%、119 秒這類邊界好測；GameSession 不收 |
| 13 | Colonist 欄位改私有、存活人數只算一處 | 資訊隱藏、內聚 | 失敗判定和發展評估才不會算出不同結果（待 4.1 確認） |
| 14 | Task 自己管合法的狀態轉換 | 內聚、資訊隱藏 | 取消後又回報完成的情況才擋得住（待 4.1 確認） |

</div>

<style>
.compact-table td, .compact-table th { padding-top: 0.3rem; padding-bottom: 0.3rem; }
</style>

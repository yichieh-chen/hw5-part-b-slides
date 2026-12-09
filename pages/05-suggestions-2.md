---
class: py-10
---

# 建議一覽（2/2）

<span>危機、時間與殖民者</span>

<div mt-5 />

| # | 建議 | 原則 | 決定 |
| --- | --- | --- | --- |
| 8 | FR-STN-18 單次上限要用 k → 由 Station 統一削減 | 資訊隱藏、內聚 | <span text-red-300>拒絕・交組內與客戶</span> |
| 9 | `Crisis.apply()` → `apply(ctx) -> bool` | DIP、耦合 | <span text-green-300>接受・已實作</span> |
| 10 | GameClock → CrisisManager → Wave → GameClock 循環 → 傳 callback | 耦合、DIP | <span text-green-300>接受</span> |
| 11 | GameClock 職責太多 → 抽 `FailureRules`、`GameSession` | SRP、內聚 | <span text-amber-300>部分接受</span> |
| 12 | CrisisManager 拆 `CoefficientPolicy`、`DebugLogSink` | SRP、DIP | <span text-red-300>拒絕・實作時再評估</span> |
| 13 | Colonist 欄位公開、存活人數算三次 → 私有 + `aliveCount()` | 資訊隱藏、內聚 | <span text-green-300>接受・待確認</span> |
| 14 | Task 狀態轉換沒人負責 → Task 持有轉換表 | 內聚、資訊隱藏 | <span text-green-300>接受・待確認</span> |

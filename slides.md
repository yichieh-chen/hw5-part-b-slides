---
theme: default
layout: center
colorSchema: dark
transition: fade-out
title: HW5 Part B — AI 設計審查（group-waterfall）
info: |
  group-waterfall · Waterfall + AI 組
  HW5 Part B：讓 AI agent 審查 SDS 的設計
fonts:
  sans: DM Sans, Noto Sans TC
  mono: Fira Code
drawings:
  persist: false
mdc: true
routerMode: hash
---

# HW5 Part B：AI 設計審查

group-waterfall（Waterfall + AI 組）

---

# 審查範圍與做法

**給 AI 看的設計**

- 第 2 章元件表、第 3 章設計決定 D1～D4
- 4.2 Station、4.3 危機與時間（Component 2、3）
- 兩張類別圖：class-station-crisis（PR #9）、class-colonist-control

**怎麼審**

- 另開一個 AI agent（Claude Opus 5.5），它只看得到我們給的 prompt
- 面向：耦合、內聚、資訊隱藏、SOLID
- 每條建議要寫出：哪個元素、違反哪個原則、為什麼重要、怎麼改、回歸測試

**沒有給的**：密碼與 API key、組員姓名（改成組員 A／B）。收不收建議由我們決定。

完整 prompt 和 AI 輸出放在 SDS 附錄 B 與 repo 的 `docs/hw5/part-b/`。

---

# 結果：14 條建議

<div text-2xl leading-loose my-6>
接受 9 條　·　部分接受 1 條　·　拒絕 4 條
</div>

作業要求是至少 8 條、2 條接受、2 條拒絕、1 條實作並跑測試，四項都有做到。

接受或拒絕的理由都對照第 3 章的 D1～D4。目前是草案，組內確認後定稿。

---

# 建議一覽（1/2）：Station 與 Facility

| # | 建議 | 原則 | 決定 |
| --- | --- | --- | --- |
| 1 | 預留物資改用 `SupplyReservation` 物件，每筆只結算一次 | 資訊隱藏、耦合 | 接受，已實作 |
| 2 | Station ↔ TaskDispatcher 雙向依賴，改成 Station 發 `repair_needed` signal | 耦合、DIP | 接受 |
| 3 | 維修去重需要 Task 狀態，移到 `TaskDispatcher.requestRepair()` | 資訊隱藏、內聚 | 接受 |
| 4 | Station 有 20 個方法，拆成 4 個窄介面 | ISP、SRP | 拒絕 |
| 5 | `produce()`、`isAssignable()` 移到 Facility 基底並給預設值 | LSP、OCP | 接受 |
| 6 | `Facility.neighbors()` 需要地圖，改由 `Station.getNeighbors()` 提供 | 耦合、LoD | 接受 |
| 7 | 查詢回傳可修改的 Facility，改回傳唯讀 view | 資訊隱藏 | 拒絕 |

---

# 建議一覽（2/2）：危機、時間、殖民者

| # | 建議 | 原則 | 決定 |
| --- | --- | --- | --- |
| 8 | FR-STN-18 的單次上限要用到 k，由 Station 統一削減 | 資訊隱藏、內聚 | 拒絕，交組內與客戶討論 |
| 9 | `Crisis.apply()` 改成 `apply(ctx) -> bool` | DIP、耦合 | 接受 |
| 10 | GameClock → CrisisManager → Wave → GameClock 有循環，改傳 callback | 耦合、DIP | 接受 |
| 11 | GameClock 職責太多，抽出 `FailureRules`、`GameSession` | SRP、內聚 | 部分接受 |
| 12 | CrisisManager 拆出 `CoefficientPolicy`、`DebugLogSink` | SRP、DIP | 拒絕，實作時再評估 |
| 13 | Colonist 欄位公開、存活人數算了三次，改私有並加 `aliveCount()` | 資訊隱藏、內聚 | 接受，待負責人確認 |
| 14 | Task 狀態轉換沒有人負責，由 Task 持有轉換表 | 內聚、資訊隱藏 | 接受，待負責人確認 |

---

# 接受的例子

### #1 預留只結算一次

4.2 的 `completeBuild()` 會 consume，IF-03 又讓 TaskDispatcher 呼叫 `consumeSupply()`。兩邊都執行的話，第二次 consume 會扣到別人的進食預留。這是補強 D1，不是推翻它。

### #2 改成單向依賴

4.2 本來就把 Station ↔ TaskDispatcher 列為已知的耦合點。改用 signal 之後，Station 可以單獨測試，開局時也不會有一邊還是 null。

### #11 只收 FailureRules

FR-CORE-08～10 驗收時要測「25% 剛好不觸發」「119 秒不觸發」這類邊界，寫成純函式比較好測。
`GameSession` 沒有收：這是單一場景的小遊戲，多一個組裝類別對測試沒有幫助。

---

# 拒絕的例子

### #4、#7：和 D1 衝突

Station 方法很多，確實有 god class 的風險，但這是 D1 當初就接受的取捨，換來物資和損壞只有一個入口。兩個人的課程專案多 4 個 view 類別不划算，我們改用 4.2 的介面表和 code review 控管。

### #8：依 D4 由人決定

超過單次上限時要平均分攤、先削相鄰設施，還是讓危機不要抽到這麼大，會影響遊戲手感，依第 3 章不交給 AI 決定。不過 AI 指出「k 改了，上限也要跟著改」是對的，已列為待討論事項。

### #12：現在還太早

4.3 已經決定 rawTarget 公式要等實作時依試玩結果再定（NFR-10），公式還沒定就先設計介面太早，之後公式變複雜再拆。

---

# 實作 #1：SupplyReservation

```gdscript
# Station 對外的介面（依 D1，Station 仍是唯一入口）
func reserveSupply(amount: int) -> SupplyReservation   # 不夠時回傳 null
func consumeSupply(res: SupplyReservation) -> bool     # 已結算過則回傳 false
func releaseSupply(res: SupplyReservation) -> bool     # 已結算過則回傳 false
func getSupply() -> Dictionary                         # {total, reserved, available}
```

- `SupplyReservation` 記錄自己是否已經結算
- `SupplyStock` 拒絕 null 和已結算的預留，「只結算一次」只在這裡檢查
- 呼叫端拿不到數量去扣別人的預留

---

# CI 測試

每次 push 或對 main 開 PR，GitHub Actions 會用 Godot 4.7.2 headless 跑 gdUnit4 6.2.2 的單元測試（`.github/workflows/tests.yml`）。

目前的測試：

- `test_reservation_cannot_be_settled_twice`
- `test_released_reservation_cannot_be_consumed`
- `test_reserve_more_than_available_returns_null`
- `test_consume_lowers_total_and_reserved`

為了確認測試真的有用，我們把「只結算一次」的檢查拿掉再跑一次，結果有 2 個測試失敗（Expecting 'false' but is 'true'），加回去後全部通過。

---

# SDS 需要更新的地方

| 章節 | 要改什麼 |
| --- | --- |
| 第 3 章 D1 | `reserveSupply()` 改回傳 SupplyReservation（#1）、改發 `repair_needed`（#2）；決定本身不變 |
| 第 3 章 D2 | 取捨欄寫的「只在部分子類別」在 #5 之後不成立，要改寫 |
| 4.2、4.3 與類別圖 | #1、#2、#3、#5、#6、#9、#10 會改到方法簽名和關聯 |
| 4.1 Component 1 | #13、#14 等負責人確認後一起寫入 |
| 第 5 章 SOUP | 新增 gdUnit4 6.2.2（MikeSchulze/gdUnit4，MIT） |

---

# 心得

**AI 幫上忙的地方**

- 找到跨章節的不一致：4.2 和 IF-03 有兩條 consume 路徑
- 找到類別圖沒畫出來的循環依賴：#10 GameClock 和 Wave
- 每條建議都附了回歸測試，可以直接拿來寫

**還是要我們自己判斷的地方**

- AI 不知道 D1 是刻意的取捨，所以一直建議拆 Station
- 影響遊戲手感的決定（D4），就算 AI 講得有道理也由我們決定
- 測試要先在舊設計上失敗過，才能確定它有效

---
layout: center
---

# 謝謝

審查紀錄在 SDS 附錄 A，prompt 與 AI 輸出在附錄 B。

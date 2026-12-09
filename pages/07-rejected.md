---
class: py-10
---

# 為什麼拒絕

<span>理由對齊第 3 章已做過的設計決定</span>

<div mt-6 grid grid-cols-3 gap-4>

<v-clicks>

<div border="2 solid red-800" bg="red-800/15" rounded-lg overflow-hidden h-full>
  <div bg="red-800/40" px-4 py-2 flex items-center>
    <div i-carbon:close-outline text-red-300 text-xl mr-2 />
    <span font-bold>#4、#7 → D1</span><span text-xs opacity-70 ml-auto>#4 ISP、SRP / #7 資訊隱藏</span>
  </div>
  <div px-4 py-3 text-sm flex flex-col gap-3>
    <div text-xs opacity-80><span font-bold>建議：</span>#4 把 Station 拆成 StationStatus、SupplyPort 等 4 個窄介面；#7 查詢改回傳唯讀的 FacilityView</div>
    <div>Station 方法多、有 god class 風險，是 D1 <span text-amber-300>已經接受的取捨</span>：換到物資與損壞只有一個入口。</div>
    <div text-xs opacity-70>兩人的課程專案多 4 個轉手 view 類別，成本大於好處；改由 4.2 介面表與 code review 把關</div>
  </div>
</div>

<div border="2 solid red-800" bg="red-800/15" rounded-lg overflow-hidden h-full>
  <div bg="red-800/40" px-4 py-2 flex items-center>
    <div i-carbon:user text-red-300 text-xl mr-2 />
    <span font-bold>#8 → D4 由人決定</span><span text-xs opacity-70 ml-auto>#8 資訊隱藏、內聚</span>
  </div>
  <div px-4 py-3 text-sm flex flex-col gap-3>
    <div text-xs opacity-80><span font-bold>建議：</span>#8 單次損壞上限改由 Station.damageFacilities() 自動削減</div>
    <div>超過單次上限要平均分攤、先削相鄰設施、還是不讓危機抽到這麼大，<span text-amber-300>會改變危機的手感</span>。</div>
    <div text-xs opacity-70>依第 3 章不交給 AI。「k 改了上限要跟著改」這點正確，記為待組內與客戶討論</div>
  </div>
</div>

<div border="2 solid red-800" bg="red-800/15" rounded-lg overflow-hidden h-full>
  <div bg="red-800/40" px-4 py-2 flex items-center>
    <div i-carbon:time text-red-300 text-xl mr-2 />
    <span font-bold>#12 → YAGNI</span><span text-xs opacity-70 ml-auto>#12 SRP、DIP</span>
  </div>
  <div px-4 py-3 text-sm flex flex-col gap-3>
    <div text-xs opacity-80><span font-bold>建議：</span>#12 從 CrisisManager 抽出 CoefficientPolicy 與 DebugLogSink</div>
    <div>4.3 已決定 rawTarget 公式<span text-amber-300>留到實作時依試玩決定</span>（NFR-10）。</div>
    <div text-xs opacity-70>現在替還沒定的公式設計介面太早；公式變複雜時再拆</div>
  </div>
</div>

</v-clicks>

</div>

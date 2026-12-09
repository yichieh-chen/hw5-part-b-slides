---
class: py-8
---

# 14 條建議落在類別圖的哪裡

<span>原本的類別圖（簡化，箭頭＝依賴）　<span text-green-300>綠＝接受</span>　<span text-red-300>紅＝拒絕</span>　<span text-amber-300>黃＝部分接受</span></span>

<div mt-4 px-4>
<svg viewBox="0 0 1000 395" width="100%" xmlns="http://www.w3.org/2000/svg" font-family="inherit">
<defs><marker id="an" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#9ca3af"/></marker><marker id="ag" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#4ade80"/></marker><marker id="ar" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#f87171"/></marker></defs>
<rect x="20" y="10" width="170" height="56" rx="6" fill="rgba(20,83,45,.35)" stroke="#4ade80" stroke-width="1.5"/>
<text x="105.0" y="34" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#fff">Colonist</text>
<text x="105.0" y="55" text-anchor="middle" style="font-size:14.5px;fill:#e5e7eb">#13 欄位改私有</text>
<rect x="280" y="10" width="170" height="56" rx="6" fill="rgba(20,83,45,.35)" stroke="#4ade80" stroke-width="1.5"/>
<text x="365.0" y="34" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#fff">Task</text>
<text x="365.0" y="55" text-anchor="middle" style="font-size:14.5px;fill:#e5e7eb">#14 狀態轉換</text>
<rect x="540" y="10" width="170" height="56" rx="6" fill="rgba(20,83,45,.35)" stroke="#4ade80" stroke-width="1.5"/>
<text x="625.0" y="34" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#fff">TaskDispatcher</text>
<text x="625.0" y="55" text-anchor="middle" style="font-size:14.5px;fill:#e5e7eb">#3 維修去重移過來</text>
<rect x="280" y="150" width="170" height="56" rx="6" fill="rgba(20,83,45,.35)" stroke="#4ade80" stroke-width="1.5"/>
<text x="365.0" y="174" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#fff">SupplyStock</text>
<text x="365.0" y="195" text-anchor="middle" style="font-size:14.5px;fill:#e5e7eb">#1 預留只結算一次</text>
<rect x="540" y="150" width="170" height="56" rx="6" fill="rgba(127,29,29,.35)" stroke="#f87171" stroke-width="1.5"/>
<text x="625.0" y="174" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#fff">Station</text>
<text x="625.0" y="195" text-anchor="middle" style="font-size:14.5px;fill:#e5e7eb">#4 方法太多，拆介面</text>
<rect x="800" y="150" width="180" height="56" rx="6" fill="rgba(20,83,45,.35)" stroke="#4ade80" stroke-width="1.5"/>
<text x="890.0" y="174" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#fff">Facility 與三個子類別</text>
<text x="890.0" y="195" text-anchor="middle" style="font-size:14.5px;fill:#e5e7eb">#5 共同方法放基底</text>
<rect x="20" y="290" width="150" height="56" rx="6" fill="rgba(120,53,15,.35)" stroke="#fbbf24" stroke-width="1.5"/>
<text x="95.0" y="314" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#fff">GameClock</text>
<text x="95.0" y="335" text-anchor="middle" style="font-size:14.5px;fill:#e5e7eb">#11 抽出 FailureRules</text>
<rect x="210" y="290" width="150" height="56" rx="6" fill="rgba(127,29,29,.35)" stroke="#f87171" stroke-width="1.5"/>
<text x="285.0" y="314" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#fff">CrisisManager</text>
<text x="285.0" y="335" text-anchor="middle" style="font-size:14.5px;fill:#e5e7eb">#12 拆係數與紀錄</text>
<rect x="400" y="290" width="150" height="56" rx="6" fill="rgba(255,255,255,.05)" stroke="#9ca3af" stroke-width="1.5"/>
<text x="475.0" y="324" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#fff">Wave</text>
<rect x="590" y="290" width="190" height="56" rx="6" fill="rgba(20,83,45,.35)" stroke="#4ade80" stroke-width="1.5"/>
<text x="685.0" y="314" text-anchor="middle" style="font-size:16px;font-weight:700;fill:#fff">Crisis</text>
<text x="685.0" y="335" text-anchor="middle" style="font-size:14.5px;fill:#e5e7eb">#9 apply(ctx) 回傳 bool</text>
<path d="M190,38 H278" fill="none" stroke="#9ca3af" stroke-width="1.3" marker-end="url(#an)"/>
<path d="M540,38 H452" fill="none" stroke="#9ca3af" stroke-width="1.3" marker-end="url(#an)"/>
<path d="M625,66 V148" fill="none" stroke="#4ade80" stroke-width="2" marker-end="url(#ag)" marker-start="url(#ag)"/>
<text x="640" y="112" text-anchor="start" style="font-size:14px;fill:#4ade80">#2 雙向依賴 → 改發 signal</text>
<path d="M540,178 H452" fill="none" stroke="#9ca3af" stroke-width="1.3" marker-end="url(#an)"/>
<path d="M710,166 H798" fill="none" stroke="#f87171" stroke-width="2" marker-end="url(#ar)"/>
<text x="755" y="141" text-anchor="middle" style="font-size:14px;fill:#f87171">#7 回傳可改的 Facility</text>
<path d="M800,192 H712" fill="none" stroke="#4ade80" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#ag)"/>
<text x="755" y="228" text-anchor="middle" style="font-size:14px;fill:#4ade80">#6 neighbors() 要地圖</text>
<path d="M170,318 H208" fill="none" stroke="#9ca3af" stroke-width="1.3" marker-end="url(#an)"/>
<path d="M360,318 H398" fill="none" stroke="#9ca3af" stroke-width="1.3" marker-end="url(#an)"/>
<path d="M550,318 H588" fill="none" stroke="#9ca3af" stroke-width="1.3" marker-end="url(#an)"/>
<path d="M475,346 V383 H95 V348" fill="none" stroke="#4ade80" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#ag)"/>
<text x="285" y="377" text-anchor="middle" style="font-size:14px;fill:#4ade80">#10 循環依賴 → 改傳 callback</text>
<path d="M650,290 V208" fill="none" stroke="#f87171" stroke-width="2" marker-end="url(#ar)"/>
<text x="662" y="259" text-anchor="start" style="font-size:14px;fill:#f87171">#8 損壞上限（D4）</text>
</svg>
</div>

<div mt-2 text-sm opacity-70>問題集中在 Station 周圍：耦合、資訊隱藏最多；拒絕的 4 條都碰到第 3 章已做的取捨（D1、D4）或還沒定的公式</div>

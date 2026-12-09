---
class: py-10
---

# 實際給 AI 的 prompt（節錄）

<span>英文原文，完整版在 SDS 附錄 B</span>

<div mt-4 bg="white/5" border="1 white/10" rounded-lg text-xs>

```text
You are a senior software design reviewer. You are a REVIEWER, not the author:
do not redesign the game and do not write the implementation. Our team owns
every design decision; we will accept or reject each of your suggestions ourselves.

Review the design below for these principles only:
coupling, cohesion, information hiding, SOLID (SRP, OCP, LSP, ISP, DIP)

Give 10 to 14 numbered issues, most important first. For EACH issue give:
1. Element  2. Principle  3. Why it matters  4. Concrete change
5. Regression unit test (one GdUnit4 test that would fail if the problem came back)

- Base every issue on the design text and diagrams given here; quote the member
  or sentence you mean. If you are unsure whether something is a problem, say so.
- Chapter 3 lists design decisions the team already made, with their trade-offs.
  If an issue touches them, say which decision (D1–D4) and why the trade-off is wrong.
- Respect the context: a 2-person student project for a small single-player game.
```

</div>

<div mt-3 text-sm opacity-70>後面接著附上 SDS 第 2 章元件表、第 3 章 D1～D4、4.2、4.3 原文與兩張類別圖（約 63 KB）</div>

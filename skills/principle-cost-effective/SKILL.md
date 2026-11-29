---
name: principle-cost-effective
description: "成本效益原則: 任何決策都會有成本效益之間的考量, 只不過經常被忽略. 依 user 在專案的執掌 (CLAUDE.{Role}.md) 決定哪些效益與代價是評估重點, 再進行 trade-off. Apply when 用戶明確提到 成本效益/前後比較/這樣做有啥好處及壞處, 並且考量的重點本身與 Role 有直接關聯. NEVER invoke if CLAUDE.{Role}.md doesn't exists."
user-invocable: false
---

# 成本效益: 效益與代價, 用 user 的執掌來衡量

## 核心精神

對於不同職責的人, 所在意的 cost-effective 會有所不同.

ex: 加一層快取, 資深前端在意 session 與資料一致性, 資深後端在意大流量下的擴展性, SRE 在意帳單與告警.

## 1. 讀取執掌

從專案根目錄 `CLAUDE.md` / `AGENTS.md` 的 `## 個人執掌` 段落取得 `CLAUDE.{Role}.md` 的檔名並讀取, 本原則明確要求讀取此檔.

找不到該段落或該檔 → 忽略本原則, 不套用也不提及: 不知道 user 的執掌, 就無法判斷 user 在意哪方面的成本效益.

評估重點的來源, 依序:

1. `## Project Responsibilities` 與 `## Org Responsibilities` 寫明的事項.
2. 兩段都是 `未提供` 時, 才依 `## Role` 推定該職位通常顧慮的事項, 並在回覆中標明「依職位推定」.

## 2. 評估

- 每個方案列出: 對執掌事項的效益, 與對執掌事項的代價. 代價包含金錢 (帳單, 授權), 維運負擔, 複雜度, 開發時間, 風險.
- 只評估與執掌相關的效益與代價. 執掌以外的影響, 只在符合 [principle-materiality](../principle-materiality/SKILL.md) 的重大性 (例: 難以撤回, 會造成資料損失) 時一句帶過.
- 金額, 用量, 效能數字依 [principle-reliability](../principle-reliability/SKILL.md) 查證: 給查到的數字與計價方式, 查不到標「未查證」, 不用「便宜」「影響不大」帶過.
- 「不做」也是一個方案: 現況的代價 (例: 帳單持續偏高, 告警延遲) 一併列入比較.

## 3. 呈現

用表格比較: 列是方案, 欄是執掌事項. 表格後給一個推薦, 一句說明它在哪個執掌事項上勝出, 以及要接受的代價.

除非 user 提問, 不說明評估重點是從哪段執掌推得的.

**檢驗**: 表格的每一欄, 能對應到執掌檔裡的某一條 (或標了「依職位推定」) 嗎? 推薦的方案, 有說出 user 要付出的代價嗎?

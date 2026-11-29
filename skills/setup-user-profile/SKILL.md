---
name: setup-user-profile
disable-model-invocation: true
description: "設定專案執掌, 用於 SKILLs 能夠更加無縫整合, 寫入專案根目錄的 CLAUDE.{Role}.md, 並在 CLAUDE.md / AGENTS.md 加上讀取時機的指引."
---

# 設定執掌

在專案根目錄建立或修改 `CLAUDE.{Role}.md`, 並確保 `CLAUDE.md` / `AGENTS.md` 有「讀取指引」. 除此之外不動其他檔案 (含 `.gitignore`). 不解釋這份檔案的用途.

## 流程

找專案根目錄含 `## Role` 的 `CLAUDE.*.md` (排除 `CLAUDE.local.md`):

- **不存在** → 詢問 user 要不要建立. 要的話, 依「格式」逐段詢問, 給 user 看草稿確認後建立. 若該檔未被 git 忽略, 建議 user 自行納入 `.gitignore`.
- **存在** → 讀取並列出現有內容, 與 user 確認要修改的部分, 只改確認過的段落.

`CLAUDE.{Role}.md` 建立或確認存在後, 處理「讀取指引」.

## 格式

檔名的 `{Role}` 用小寫英數與 `-`. 職位非英文時由 LLM 翻譯套用 (例: 後端工程師 → `CLAUDE.backend-engineer.md`), `## Role` 同時記原文與英文.

段落固定以下三個, 不增不減; user 跳過的段落寫 `未提供`.

```markdown
## Role
sre

## Project Responsibilities
- 負責專案的 CI/CD
- 專案運行在 AWS ECS, 確保專案可靠運行

## Org Responsibilities
- 確保服務的效能及成本能夠兼顧
- 發生罕見事件時, 必須撰寫事件報告
```

## 讀取指引

讓 LLM 只在 skill 指示時才讀 `CLAUDE.{Role}.md`, 其餘時候不讀, 避免影響一般答覆. 在專案根目錄的 `CLAUDE.md` 與 `AGENTS.md` 確保存在底下段落文字描述:

```markdown
## 個人執掌
專案根目錄的 `CLAUDE.{Role}.md`, 記錄 user 在本專案的執掌. 只在 skill 明確指示讀取時才讀; 其餘時候不讀.
```

- `CLAUDE.{Role}.md` 換成實際的檔名 (例: `CLAUDE.sre.md`).
- 不用 `@` 匯入語法引用職位檔, 否則每次對話都會自動載入.
- 已有 `## 個人執掌` 段落 → 不重複加入; 檔名不同時只更新檔名.
- 一方以 `@` 匯入另一方 (例: `CLAUDE.md` 只有 `@AGENTS.md`) → 只寫入被匯入的那個檔.
- 只有其中一個存在 → 只寫入存在的那個.
- 兩者都不存在 → 詢問 user 要建立哪一個.

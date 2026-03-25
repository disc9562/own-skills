# Own Skills - 深度工作流 Plugin

一個 Claude Code plugin，將 [Boris Tane 的 research-plan-implement 方法論](https://boristane.com/blog/how-i-use-claude-code/) 與 [Superpowers](https://github.com/obra/superpowers) 的 brainstorming 設計流程合併為三個可組合的 skills。

## 安裝

```bash
# 從 GitLab/GitHub repo 安裝
/plugin install <your-repo-url>

# 從本地目錄安裝
/plugin install own_skills/
```

安裝後重啟 Claude Code 或執行 `/clear` 啟用。

## Skills

| Skill | 階段 | 說明 |
|-------|------|------|
| `deep-research` | 1 | 深讀 codebase，產出 `research.md` |
| `deep-plan` | 2 | Brainstorm + 撰寫 `plan.md` + 標註循環 |
| `deep-implement` | 3 | 按計畫機械式執行，追蹤進度 |

## 工作流程

```
deep-research → (你審閱 research.md) → deep-plan → (標註循環) → deep-implement
```

每個階段都有 **hard gate** — Claude 不會自動跳到下一階段，由你決定何時繼續。

### 階段一：Deep Research

Claude 深讀相關程式碼（完整實作，不只看函式簽名），將發現寫入專案根目錄的 `research.md`。

### 階段二：Deep Plan

1. 讀取 `research.md` 作為上下文
2. 一次問一個問題，逐步釐清需求（蘇格拉底式 brainstorming）
3. 提出 2-3 種方案及優缺點比較
4. 撰寫 `plan.md`，包含程式碼片段和 todo list
5. **標註循環** — 你審閱並標註，Claude 更新。兩種方式：
   - 直接編輯 `plan.md`：加入 `<!-- NOTE: 你的意見 -->` 或 `> NOTE: 你的意見`
   - 在對話中口頭告訴 Claude

### 階段三：Deep Implement

按 `plan.md` 的 todo 項目依序執行，完成一項標記一項 ✅。遇到阻礙會停下來詢問。

## 與 Superpowers 共存

此 plugin 與 Superpowers 互補，兩者搭配使用：

| 場景 | 使用 |
|------|------|
| 不熟悉的 codebase 開發新功能 | own-skills (deep-*) |
| 熟悉的區域快速開發 | Superpowers (brainstorming → writing-plans) |
| Bug 調查 | `deep-research` + Superpowers systematic-debugging |
| TDD / Code review | Superpowers |

## 產出檔案

- `research.md` — 專案根目錄
- `plan.md` — 專案根目錄

# Own Skills - 深度工作流 Plugin

一個 Claude Code plugin，將 [Boris Tane 的 research-plan-implement 方法論](https://boristane.com/blog/how-i-use-claude-code/) 與 [Superpowers](https://github.com/obra/superpowers) 的 brainstorming 設計流程合併為三個可組合的 skills。

## 安裝

### 從 GitLab 安裝

```bash
# 1. 加入 marketplace
/plugin marketplace add git@gitlab.jkopay.app:sdet/test-skill.git

# 2. 安裝 plugin
/plugin install own-skills@sdet-test-skill
```

### 從 GitHub 安裝

```bash
# 1. 加入 marketplace
/plugin marketplace add <github-user>/own-skills

# 2. 安裝 plugin
/plugin install own-skills@<marketplace-name>
```

### 本地開發測試

```bash
# 方式 1：直接載入（不需安裝，僅當前 session 有效）
claude --plugin-dir ./own_skills

# 方式 2：本地 marketplace
/plugin marketplace add ./own_skills
/plugin install own-skills@own-skills
```

安裝後重啟 Claude Code 或執行 `/clear` 啟用。

## Skills

| Skill | 階段 | 說明 |
|-------|------|------|
| `deep-research` | 1 | 深讀 codebase，產出 `research.md` |
| `deep-plan` | 2 | Brainstorm + 撰寫 `plan.md` + 標註循環 |
| `deep-implement` | 3 | 按計畫機械式執行，含 code review 和失敗重試 |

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

計畫完成後有兩種執行方式：

| | 推薦：Subagent 並行 | 備選：Sequential |
|---|---|---|
| **指令** | `superpowers:subagent-driven-development` | `deep-implement` |
| **執行方式** | 獨立 task 並行跑 | 按順序逐步執行 |
| **Code review** | 兩階段 review（spec + quality） | 每個 task 完成後 review |
| **適合場景** | task 互相獨立 | task 之間有依賴 |

#### Deep Implement 內建保護機制

**失敗重試：**
- 指令失敗不會停下來問你，自動分析錯誤並換方式修
- 同一招失敗兩次就換完全不同的方向
- 最多重試 5 次，都失敗才上報

**三條紅線（不可違反）：**
1. 完成必須有證據 — test output、build log，不接受「應該可以」
2. 不能隨便怪環境 — 要先實際驗證版本、錯誤訊息
3. 放棄前至少試過 3 種不同方法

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

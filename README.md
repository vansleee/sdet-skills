# sdet-skills

給 Claude Code、Codex 與 ChatGPT 使用的測試工程技能。用來探索 UI 與 API、記錄異常證據、獨立驗證 bug、維護 Playwright 測試，以及排查 GitHub Actions 失敗。需要開 GitHub Issue 或修復問題時，agent 依專案的授權規則處理。

> Reusable SDET skills for exploratory testing, bug triage, Playwright test maintenance, and GitHub Actions. Documentation is in Traditional Chinese.

[安裝](#%E5%AE%89%E8%A3%9D) · [第一步](#%E7%AC%AC%E4%B8%80%E6%AD%A5) · [文件索引](docs/README.md) · [鐵人賽跟做](docs/series-reader-guide.md) · [維護指南](CONTRIBUTING.md)

## 安裝

### Claude Code 外掛

在 Claude Code 對話中執行以下指令。安裝完成後，輸入 `/skills` 確認可選取 `sdet-skills:ask-sdet`。[Claude Code 外掛安裝說明](https://code.claude.com/docs/en/plugins/install)

```text
/plugin marketplace add vansleee/sdet-skills
/plugin install sdet-skills@sdet-skills
```

### 從 clone 開始跟做（Claude Code）

若要跟著文章操作、瀏覽原始檔或修改 skill，可以從本機 checkout 安裝。腳本會在 `~/.claude/skills/` 建立或更新同名連結，執行前先檢查同名的個人 skill。

```bash
git clone https://github.com/vansleee/sdet-skills.git
cd sdet-skills
bash scripts/link-skills.sh
claude
```

在對話中輸入 `/skills`，確認有 `ask-sdet` 和 `setup-sdet`。更新 checkout 後，若 skill 有新增或搬移，再跑一次 `bash scripts/link-skills.sh`。[Day 03 新讀者流程](docs/series-reader-guide.md#day-03-%E6%96%B0%E8%AE%80%E8%80%85%E6%B5%81%E7%A8%8B)

### Codex 與 ChatGPT

從本 repo 載入需要的 skill，保留各自的 `SKILL.md` 和 `agents/openai.yaml`。執行環境須能讀取本 repo 的 `references/`、`docs/` 與 `scripts/`，以及受測專案的設定和產物目錄。[OpenAI skills 文件](https://learn.chatgpt.com/docs/build-skills)

## 第一步

選取 `ask-sdet`，再輸入「我要設定這個專案，之後探索找 bug」。純諮詢可以直接問「我該用哪支 skill？」

| 環境 | 共同入口 |
| --- | --- |
| Claude Code 外掛 | `/sdet-skills:ask-sdet` |
| Claude Code 本機連結 | `/ask-sdet` |
| Codex | `$ask-sdet` |
| ChatGPT | 輸入 `@` 後選取 `ask-sdet` |

`ask-sdet` 會透過 `setup-sdet` 訪談設定，完成後接續原任務。若只想設定，也可以直接選取 `setup-sdet`。

探索需要可用的瀏覽器或 API 工具，執行 repo 的 Playwright 測試需要 Node.js 20 以上，使用 GitHub Issues 流程需要已登入的 `gh`。可用現成的探索章程練習。[SauceDemo](projects/saucedemo/charters/saucedemo-standard-baseline.yaml) · [TodoMVC](projects/todomvc-react/charters/todomvc-react.yaml)

| 想做的事 | 從這裡開始 |
| --- | --- |
| 探索產品行為 | 用 [`exploration-charter`](skills/explore/exploration-charter/SKILL.md) 定義範圍與判準，再請 `ask-sdet` 依章程探索。 |
| 驗證疑似 bug | 交給 [`bug-verifier`](skills/agents/bug-verifier/SKILL.md) 在獨立情境下重現。有證據後再由 `issue-quality-gate` 判斷能否開單。 |
| 把案例寫成測試 | 畫面用 [`test-author`](skills/maintain/test-author/SKILL.md)，端點用 [`api-test-author`](skills/maintain/api-test-author/SKILL.md)。 |
| 排查 CI 失敗 | 指定失敗的 GitHub Actions run。`pipeline-read` 讀取失敗結果，[`pipeline-triage`](skills/infra/pipeline-triage/SKILL.md) 再把整批失敗合併成根因群。 |

開 Issue、開 PR、改測試、重置環境或放行 release 前，依 `projects/governance.yaml` 核對授權並確認。PR 由人合併。獨立驗證需要平台能建立隔離的執行情境。`token-ledger.py` 目前讀取 Claude 的對話紀錄格式，Codex 與 ChatGPT 的 `duty-oncall` 用量尚未接入。[Agent 授權規則](references/agent-governance.md) · [交接契約](references/agent-handoff.md)

## Skill 目錄（依 bucket）

[完整 skill 索引](docs/README.md#%E5%AE%8C%E6%95%B4-skill-%E7%B4%A2%E5%BC%95) 依工作領域列出全部 skill，並連到各領域的設計說明。[外掛清單](.claude-plugin/plugin.json) 記錄 Claude Code 的安裝項目。

## 目錄

設定與產品知識各自放在 `projects/<project>/config/` 和 `projects/<project>/knowledge/`。同一組 skill 可以讀取不同專案的輸入。帳密只記環境變數名稱。解析專案與缺檔處理見 [設定解析契約](references/config-resolution.md)。

| 路徑 | 內容 |
| --- | --- |
| [`skills/`](skills/) | Skill 指令與平台入口設定。 |
| [`projects/`](projects/) | 各產品的探索章程與 [新專案範本](projects/_template/)。實際設定、產品知識與 `projects/governance.yaml` 留在本機。 |
| [`output/`](docs/state-files.md) | 本機執行產物。各產品的單輪結果放在 `output/<project>/sessions/`，證據與跨輪登錄簿也留在同一產品目錄。 |
| [`docs/`](docs/README.md) | 文件索引、架構與 skill 設計說明。 |
| [`references/`](references/) | 判準、交接與資料契約、狀態範本。 |
| [`tests/`](tests/README.md) | Playwright 測試、穩定失敗與 flaky 的教材。 |
| [`scripts/`](scripts/) | 安裝、套件檢查、證據與成本工具。 |

## 狀態

這是我自己在用的套件，skill 的介面與邊界還在調整。遇到判斷不合理的地方，歡迎到 [GitHub Issues](https://github.com/vansleee/sdet-skills/issues) 討論。修改套件前請看 [維護指南](CONTRIBUTING.md)。

MIT License。

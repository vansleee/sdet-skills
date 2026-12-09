# 文件索引

[安裝與設定](../README.md#%E5%AE%89%E8%A3%9D) · [鐵人賽跟做](series-reader-guide.md) · [維護指南](../CONTRIBUTING.md)

## 依工作找設計說明

| 手上的工作 | 閱讀入口 |
| --- | --- |
| 新增受測產品或調整工具 | [設定流程](meta.md#setup-sdet)、[設定解析](../references/config-resolution.md)、[專案範本](../projects/_template/) |
| 規劃探索並判定異常 | [探索章程](explore.md#exploration-charter)、[探索流程](explore.md#explore)、[異常判準](explore.md#test-oracle) |
| 留下畫面或 API 證據 | [畫面留證](observe.md#evidence-package)、[API 留證](observe.md#api-evidence)、[產物契約](../references/artifact-contract.md) |
| 從疑似 bug 走到修復 | [獨立驗證](agents.md#bug-verifier)、[開單閘門](agents.md#issue-quality-gate)、[修復驗證](agents.md#bug-fixer) |
| 撰寫、排查或修復單支測試 | [UI 測試](maintain.md#test-author)、[API 測試](maintain.md#api-test-author)、[失敗分析](maintain.md#failure-analysis)、[測試教材](../tests/README.md) |
| 排查整批 CI 失敗或追蹤趨勢 | [合併根因](infra.md#pipeline-triage)、[管理 flaky](infra.md#flaky-manager)、[量測 CI 健康度](infra.md#pipeline-observability) |
| 規劃、追蹤或簽核測試結果 | [測試規劃](workflow.md#test-planning)、[需求覆蓋](workflow.md#traceability)、[版本簽核](workflow.md#release-signoff) |

## 完整 skill 索引

標示 `*` 的 skill 由使用者明確選取，其他 skill 可由模型依任務呼叫。Skill 名稱連到各自的 `SKILL.md`，設計說明記錄流程分工與判準。

| 目錄與分工 | Skill | 設計說明 |
| --- | --- | --- |
| [`meta/`](../skills/meta/) · 任務入口與設定 | [ask-sdet](../skills/meta/ask-sdet/SKILL.md) \*、[setup-sdet](../skills/meta/setup-sdet/SKILL.md) \* | [入口與設定](meta.md) |
| [`observe/`](../skills/observe/) · 證據與結果 | [evidence-package](../skills/observe/evidence-package/SKILL.md)、[api-evidence](../skills/observe/api-evidence/SKILL.md)、[structured-result](../skills/observe/structured-result/SKILL.md)、[classify-anomaly](../skills/observe/classify-anomaly/SKILL.md) | [觀察與留證](observe.md) |
| [`explore/`](../skills/explore/) · 探索與判定 | [exploration-charter](../skills/explore/exploration-charter/SKILL.md) \*、[explore](../skills/explore/explore/SKILL.md)、[test-oracle](../skills/explore/test-oracle/SKILL.md) | [探索與判準](explore.md) |
| [`agents/`](../skills/agents/) · 找問題到修復 | [bug-hunter](../skills/agents/bug-hunter/SKILL.md)、[bug-verifier](../skills/agents/bug-verifier/SKILL.md)、[issue-quality-gate](../skills/agents/issue-quality-gate/SKILL.md)、[triage](../skills/agents/triage/SKILL.md)、[bug-fixer](../skills/agents/bug-fixer/SKILL.md)、[duty-oncall](../skills/agents/duty-oncall/SKILL.md) \* | [角色交接](agents.md) |
| [`maintain/`](../skills/maintain/) · 單支測試 | [test-author](../skills/maintain/test-author/SKILL.md) \*、[api-test-author](../skills/maintain/api-test-author/SKILL.md) \*、[test-data](../skills/maintain/test-data/SKILL.md)、[failure-analysis](../skills/maintain/failure-analysis/SKILL.md)、[flaky-detect](../skills/maintain/flaky-detect/SKILL.md)、[test-heal](../skills/maintain/test-heal/SKILL.md)、[re-run-gate](../skills/maintain/re-run-gate/SKILL.md)、[test-prune](../skills/maintain/test-prune/SKILL.md) | [測試維護](maintain.md) |
| [`infra/`](../skills/infra/) · 整批 CI | [ci-pipeline](../skills/infra/ci-pipeline/SKILL.md)、[test-parallelize](../skills/infra/test-parallelize/SKILL.md)、[test-env](../skills/infra/test-env/SKILL.md)、[pipeline-read](../skills/infra/pipeline-read/SKILL.md)、[pipeline-triage](../skills/infra/pipeline-triage/SKILL.md)、[flaky-manager](../skills/infra/flaky-manager/SKILL.md)、[quality-gate](../skills/infra/quality-gate/SKILL.md) \*、[pipeline-observability](../skills/infra/pipeline-observability/SKILL.md) | [CI 與測試環境](infra.md) |
| [`economics/`](../skills/economics/) · 風險與成本 | [route-by-risk](../skills/economics/route-by-risk/SKILL.md)、[sdet-economics](../skills/economics/sdet-economics/SKILL.md) | [執行風險與成本](economics.md) |
| [`workflow/`](../skills/workflow/) · 團隊流程 | [test-planning](../skills/workflow/test-planning/SKILL.md)、[api-coverage-matrix](../skills/workflow/api-coverage-matrix/SKILL.md) \*、[traceability](../skills/workflow/traceability/SKILL.md)、[status-report](../skills/workflow/status-report/SKILL.md)、[release-signoff](../skills/workflow/release-signoff/SKILL.md) \* | [規劃、追蹤與簽核](workflow.md) |
| [`writing/`](../skills/writing/) · 文字與技術文件 | [unslop](../skills/writing/unslop/SKILL.md) \*、[technical-writing](../skills/writing/technical-writing/SKILL.md) \* | 見各 skill 的說明。 |

## 架構與共用契約

| 想查什麼 | 文件 |
| --- | --- |
| 能力、產品知識、流程與設定如何分工 | [架構](architecture.md)、[共享詞彙](glossary.md) |
| 怎麼選 UI 或 API 層來驗證 | [介面層的分工](architecture.md#%E4%BB%8B%E9%9D%A2%E5%B1%A4%E7%95%AB%E9%9D%A2%E8%88%87%E7%AB%AF%E9%BB%9E)、[測試設計判準](../references/test-design.md) |
| 怎麼讀取專案設定與核對操作授權 | [設定解析](../references/config-resolution.md)、[Agent 授權](../references/agent-governance.md) |
| 角色之間要交接什麼 | [Agent 交接](../references/agent-handoff.md)、[證據與結果契約](../references/artifact-contract.md) |
| 狀態檔放哪裡、欄位怎麼填 | [狀態檔與資料流](state-files.md)、[狀態檔範本](../references/state/README.md) |

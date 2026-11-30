---
name: li-daxiao-investment
description: |
  用户要求运用李大霄《李大霄投资战略》研究风险适配、公司估值、市场因素、舆论、政策传导和资产比较时调用；使用来源页与当前数据，避免将历史预测当交易信号。
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.li-daxiao-investment
  cangjie.capability-count: 6
  cangjie.entrypoint-count: 1
---
# 李大霄投资战略 — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 保证收益或以历史点位自动买卖

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 先匹配资金与风险
2. 区分事实、作者观点和操作化补充
3. 核对日期及反面情景
4. 缺少关键输入时说明缺口

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 投资条件与风险适配 | references/capabilities/risk-fit.md | — |
| 公司与价格检查 | references/capabilities/company-value.md | — |
| 市场因素与供需观察 | references/capabilities/market-evidence.md | — |
| 舆论与交易冲动检查 | references/capabilities/opinion-review.md | — |
| 事件与行业传导分析 | references/capabilities/event-transmission.md | — |
| 跨资产收益口径比较 | references/capabilities/asset-compare.md | — |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载所需能力卡；跨领域任务按需加载所有相关能力卡。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 关键资金、估值或事实信息缺失

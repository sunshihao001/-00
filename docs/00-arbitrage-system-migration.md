# 套利项目迁移总纲

> 目的：把此前分散在 Blix、Gendan、Hermes、Synapse、OnchainRadar、Genesis Arbitrage 等研究中的套利相关知识，经过否证、去重、归位后，迁移为可用于真实市场判断的套利研究与决策底座。
> 本文不是知识目录，而是新项目的工作边界与判断底座。

## 1. 项目定位
当前项目不直接定义为“套利机器人”。
第一阶段定位：Arbitrage Market Intelligence + Human Decision Support。
核心问题：在真实市场环境中，识别候选套利结构，判断其是否真实可执行，估计净收益、竞争强度与失败风险，并形成可复核的机会对象。
核心链路：Market Topology → Opportunity Discovery → Route Construction → Executability → Competition → Risk → Decision → PnL Verification。
NO TRADE / MONITOR 也是正式结果，不是失败。

## 2. 专业人士与初学者的根本区别
初学者看到 Spread = 1%，直接理解为 Profit = 1%。
专业做法必须拆成：Observed Spread → Executable Quote → Size → Fees → Slippage → Latency → Transfer / Settlement → Capital Allocation → Execution Probability → Competition → Net Expected PnL。
结论：Spread ≠ Profit。

## 3. 统一套利机会对象
- Market / Asset
- Venue A / Venue B / Route
- Direction
- Quote timestamp
- Observed price
- Executable size
- Liquidity / depth
- Fees
- Slippage
- Latency
- Capital requirement
- Settlement / withdrawal constraints
- Hedge requirement
- Competition / searcher density
- Failure modes
- Expected gross PnL
- Expected net PnL
- Confidence
- UNKNOWN
- Final decision

状态：TRADE CANDIDATE / MONITOR / NO TRADE / INSUFFICIENT EVIDENCE。

## 4. 研究领域归位
### A. Direct Arbitrage
- CEX–CEX
- DEX–DEX
- CEX–DEX
- Triangular / multi-hop
- Cross-chain（仅在真实结算条件成立时研究）

### B. Derivatives / Relative Value
- Spot–Perpetual
- Futures basis
- Funding-rate arbitrage
- Cash-and-carry
- Perp–perp relative value

### C. On-chain / MEV
- Atomic arbitrage
- Searcher behavior
- Jito / bundle
- Backrun
- DEX route competition
- Prop AMM
- Pool-level price dislocation

### D. Market Structure
- Order-book depth
- AMM curve
- Liquidity fragmentation
- Price discovery
- Latency
- Venue microstructure
- Market impact

### E. Capital Topology
- Capital fragmentation
- Inventory
- Collateral
- Settlement
- Withdrawal
- Borrowing
- Hedge availability

### F. Failure / Reality Check
- Fee
- Slippage
- Latency
- Withdrawal suspension
- Partial fill
- Failed transaction
- Network delay
- Capital lock
- Exchange counterparty risk
- Quote staleness
- False spread
- Competition / adverse selection

## 5. 专业判断模型
Situation → Mechanism → Candidate Routes → Route Competition → Execution/Risk → Best Route。
如果没有足够证据，输出 UNKNOWN，而不是强行判断。

## 6. Strategy Lifecycle
Discovery → Hypothesis → Historical Check → Read-only Observation → Live Validation → Performance Review → Failure Analysis → Retire / Revise。
每个策略必须保存：首次发现依据、适用市场、必要条件、不适用条件、实际执行记录、PnL、失败案例、后续修正。

## 7. 信息源优先级
1. 可复现代码 / GitHub
2. 链上原始数据
3. 交易所原始行情 / API
4. 实盘案例
5. 专业研究 / 技术报告
6. X / Reddit / Telegram 等实践社区
7. 教程与营销材料
营销页面可以用于发现线索，但不能直接作为盈利结论证据。

## 8. 已知迁移来源
### Genesis Arbitrage
迁移套利结构、实践路线、执行逻辑、失败条件。
### OnchainRadar
迁移市场/仓位/资金流观察方式、链上机会发现思路、数据到判断的映射。
### Synapse methodology
迁移证据链、市场参与者与资金路径分析；不能照搬为僵化框架。
### Hermes / Gendan / Blix
迁移钱包行为、资金路径、事件解析、原始证据、关联关系、机会筛选、UNKNOWN 与事实/推断分离。
这些能力在套利项目中属于证据与市场参与者分析层，不再作为项目最高层目标。

## 9. Solana 当前重点
优先观察：CEX–DEX、DEX–DEX、Atomic arbitrage、Prop AMM、Jito / searcher、DEX liquidity fragmentation、SOL/USDC 等高流动性市场、Perp / spot relative value。
2026 年公开研究已经出现针对 Solana CEX–DEX arbitrage 的测量工具：直接读取 Solana blocks 中多个 venue 的成交，并用 Binance 公开价格估计隐藏 CEX hedge leg。这类研究比单纯查看 scanner spread 更接近本项目需要的证据标准。

## 10. 研究输出不是知识，而是决策材料
每项研究最终必须回答：它是什么？为什么存在？谁在交易？价差来自哪里？能否实际成交？成交规模是多少？成本是多少？竞争者是谁？什么情况下失效？当前是否值得继续研究？如果值得，下一步验证什么？
最终形成：Evidence → Mechanism → Opportunity → Executability → Decision。
而不是：Article → Summary → Folder。

## 11. 当前阶段不要提前做
- 自动交易机器人
- 高频执行系统
- 单纯套利扫描器
- 只看 headline spread 的告警器
- 学术型回测项目
- 知识库堆积项目
当前最大未知不是能不能写 bot，而是哪个套利市场仍存在有价值、可重复、可验证的机会，以及项目能在哪一层形成优势。

## 12. 下一阶段研究入口
建立套利市场地图，再决定代码路线：CEX–CEX、CEX–DEX、DEX–DEX、Atomic / Solana MEV、Spot–Perp / Funding、Basis / Relative Value、Cross-chain、Liquidation / Backrun 等。
统一比较：Opportunity Frequency × Net Edge × Capital Requirement × Execution Difficulty × Competition × Data Availability × Failure Rate。
最后只保留真正值得建设的路线。
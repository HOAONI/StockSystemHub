# AI 驱动的股票智能分析与模拟交易平台

## 主文档

- 完整安装与联调文档：[INSTALL_FULL_STACK_FROM_SCRATCH.md](INSTALL_FULL_STACK_FROM_SCRATCH.md)

## 仓库入口

- Frontend: [https://github.com/HOAONI/Frontend_stock](https://github.com/HOAONI/Frontend_stock)
- Backend: [https://github.com/HOAONI/Backend_stock](https://github.com/HOAONI/Backend_stock)
- Agent: [https://github.com/HOAONI/Agent_stock](https://github.com/HOAONI/Agent_stock)

## 项目简介

这是一个面向股票分析与模拟交易场景的全栈项目入口仓库，用于统一介绍整套系统的组成、能力边界和仓库分工。

整套系统由三个独立维护、独立提交的 Git 仓库协同组成：

- `Frontend_stock`：前端管理台，承载分析中心、调度中心、回测统计、账户管理和后台管理等页面能力。
- `Backend_stock`：业务后端与调度中心，负责认证鉴权、RBAC、分析任务编排、系统配置、交易账户与回测聚合等核心服务。
- `Agent_stock`：Python Agent 服务，负责股票分析、信号生成、风控执行、回测计算和模拟交易运行时能力。

本仓库本身不承载业务代码，也不会替代以上三个独立仓库；它更像是一个总目录和项目首页，方便在 GitHub 上统一展示和导航。

## 系统架构

整体运行链路如下：

1. 用户通过 `Frontend_stock` 提交分析、回测或交易相关操作。
2. `Backend_stock` 负责接收请求、执行权限校验、落库存档并将任务分发到异步链路。
3. `Agent_stock` 执行数据获取、信号分析、风控校验、回测计算和模拟交易等核心逻辑。
4. `Backend_stock` 将任务结果、状态和统计信息回传给前端展示。

三个仓库各自独立维护，但在业务上共同组成一套完整的“AI 分析 + 调度 + 回测 + 模拟交易”系统。

## 核心能力

- AI 股票分析与任务编排
- 异步任务调度、轮询与状态追踪
- 策略回测与收益统计
- 模拟交易、订单执行与账户快照管理
- RBAC 后台管理与审计日志
- 运行态可视化与系统配置管理
- 多数据源接入与多模型分析能力集成

## 技术栈

- 前端：`Vue 3`、`TypeScript`、`Vite`、`Pinia`、`Naive UI`、`ECharts`
- 后端：`NestJS`、`Prisma`、`PostgreSQL`、`pnpm`
- Agent：`Python`、`FastAPI`、`SQLAlchemy`、`Backtrader`
- AI / 数据能力：`OpenAI`、`Gemini`、`Anthropic`、`AkShare`、`Tushare`、`Baostock`、`Pytdx`、`YFinance`

## 仓库分工

### Frontend_stock

前端管理台，负责承载用户可见的业务界面，包括 AI 分析中心、调度中心、行情展示、回测结果展示、交易账户中心和后台管理。

### Backend_stock

核心业务后端，负责认证鉴权、RBAC、分析历史、系统配置、回测聚合、交易账户管理，以及面向前端的 API 和面向 Agent 的编排调度。

### Agent_stock

独立的 Python 分析与执行服务，负责多数据源接入、多 Agent 分析链路、风险控制、回测服务和本地模拟交易能力。

## 快速开始

如果你希望了解或运行完整项目，建议按下面顺序开始：

1. 进入上面的三个独立仓库地址，分别阅读各自的 `README.md`。
2. 如果你的目标是在一台空白机器上把 3 个仓库完整跑起来，优先查看上面的主安装文档 `INSTALL_FULL_STACK_FROM_SCRATCH.md`。
3. 优先准备 `Backend_stock` 和 `Agent_stock` 的运行环境与环境变量。
4. 完成后再启动 `Frontend_stock`，联调整套系统。
5. 若你本地另有额外的聚合工作区脚本，再参考对应的统一启动说明；只 clone GitHub 仓库时请按上述安装文档手动启动。

## 适用场景

这个总入口仓库适合用于：

- 在 GitHub 上统一展示整套项目
- 向协作者快速说明三个仓库之间的关系
- 作为简历、作品集或项目介绍页的统一入口

## 仓库说明

- 本仓库仅作项目导航与介绍入口使用
- 本仓库不包含业务源码，不使用 submodule 或 subtree 聚合其他仓库
- 业务开发、问题排查和环境配置，请进入对应的独立仓库处理

## License

如需对外发布或补充开源协议，请在本仓库和三个业务仓库中分别按实际情况补充。

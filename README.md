# JobRadar · AI Job Intelligence Platform

**Making fragmented recruitment information searchable, comparable, and actionable.**  
**让分散的招聘信息变成可检索、可比较、可追溯的求职机会。**

Project Lead · Campus practice project / 项目负责人 · 学校实践项目

[Product entry / 产品入口](https://jobradar.rice.vin/)

[![Stars](https://img.shields.io/github/stars/faymjan/job-radar-public?style=for-the-badge)](https://github.com/faymjan/job-radar-public/stargazers) [![Forks](https://img.shields.io/github/forks/faymjan/job-radar-public?style=for-the-badge)](https://github.com/faymjan/job-radar-public/network/members) [![Issues](https://img.shields.io/github/issues/faymjan/job-radar-public?style=for-the-badge)](https://github.com/faymjan/job-radar-public/issues) [![PRs](https://img.shields.io/github/issues-pr/faymjan/job-radar-public?style=for-the-badge)](https://github.com/faymjan/job-radar-public/pulls) ![License: see repo](https://img.shields.io/badge/license-see%20repo-lightgrey?style=for-the-badge)

> **For developers | 面向开发者**：一个可运行的「LLM 辅助数据治理」参考实现——企业主体归一、结构化输出、证据校验与发布门禁、检索匹配串成完整链路，并附带合成数据 Quick Start。
> A runnable reference for LLM-assisted data governance: entity resolution, structured outputs, evidence-backed publication gates, search and matching, with a synthetic-data Quick Start.

## Product overview | 产品概览

JobRadar addresses fragmented campus-recruitment information, duplicate employer entities, and inconsistent job fields. It combines AI-assisted semantic processing, structured data governance, and search and matching workflows to help candidates discover relevant opportunities.

JobRadar 面向校招信息分散、企业主体重复、岗位字段缺失和筛选效率低等问题，将 AI 辅助语义处理、结构化数据治理、检索与画像匹配结合为一个求职信息产品。

### Project scale | 项目规模

| Historical metric / 历史指标 | Count / 数量 |
| --- | ---: |
| Raw job records / 原始岗位记录 | 76,953 |
| Normalized employer entities / 归一化企业主体 | 29,580 |
| Public job records / 公开岗位记录 | 48,447 |

Source: historical project snapshot dated 2026-08-23. These are distinct data categories, not current live counters. / 数据来源：2026-08-23 项目历史统计，三项指标口径不同，非实时数据。

## Core capabilities | 核心能力

- Job and employer catalogs / 岗位库与企业库
- Employer normalization and LLM-assisted semantic processing / 企业主体归一与 LLM 语义处理
- Structured output, source-evidence checks, human review and publication gates / 结构化输出、来源核验、人工复核与发布门禁
- Keyword search, multi-dimensional filters and pagination / 关键词检索、多维筛选与分页
- Profile-based matching / 用户画像匹配

## Workflow | 产品工作流

```mermaid
flowchart TD
    A[Recruitment sources] --> B[Raw job records]
    B --> C[Entity normalization and LLM processing]
    C --> D{Evidence and quality checks}
    D -->|Pass| E[Searchable catalog]
    D -->|Uncertain| F[Review or quarantine]
    F -->|Approved| E
    E --> G[Search and filters]
    E --> H[Profile matching]
```

## My role | 本人贡献

As project lead, I defined product requirements, designed core user workflows and job-employer-evidence relationships, and advanced the semantic processing, quality governance, and search/matching workflows. I used AI coding tools to support implementation, debugging and regression validation.

作为项目负责人，我推进了产品需求拆解、核心交互流程和岗位—企业—来源证据关系设计，探索 LLM 辅助主体识别、结构化输出和质量门禁，并借助 AI 编程工具推进检索匹配、接口联调、排障和功能迭代。

## Engineering & validation | 工程与验证

**Stack:** Python · FastAPI · PostgreSQL · REST API · Docker · LLM structured outputs

Project work includes data-consistency checks, search and pagination validation, large-result-set performance troubleshooting, and automated regression checks. Historical project records document fixes for recommendation and profile-processing memory issues.

项目实践包含数据一致性校验、检索与分页验证、大结果集性能问题定位及自动化回归。历史项目记录包括推荐与画像处理场景的内存问题修复。

Recruitment data coverage varies by source and collection date. The historical figures do not imply a continuously automated refresh pipeline. / 招聘数据覆盖取决于来源和采集时间；历史统计不代表持续自动更新。

## Quick start | 本地启动

```bash
# 1) 安装依赖（Python 3.12+ 推荐）
pip install -r app/requirements.txt

# 2) 注入所需密钥（各 ≥16 位随机值；仓库内无真实密钥）
export SESSION_SECRET=$(openssl rand -hex 16)
export SIGN_SECRET=$(openssl rand -hex 16)
export CSRF_SECRET=$(openssl rand -hex 16)
export SYNC_SECRET=$(openssl rand -hex 16)
export JOBRADAR_DATA_DIR=./.local-data

# 3) 使用合成样例初始化并启动（样例在 examples/，非真实数据）
cp examples/baseline_jobs.sample.json app/baseline_jobs.json
python app/job_radar.py initdb
python app/job_radar.py import-baseline
python app/server.py            # API 服务，默认监听回环地址

# 4) 运行回归测试（main() 风格，直接执行单个文件）
python tests/test_opening_normalization.py
python tests/test_visibility_rules.py   # 见下方"测试边界"说明
```

前端位于 `frontend/`（Vue 3 + Vite，`npm install && npm run dev`）。配置模板见 `.env.example` 与 `deploy/env.template`，均为占位符。

## About this snapshot | 关于本快照

- **Source / 来源**：`faymjan/job-radar-beta` @ `0bab2051`（2026-07-27），独立脱敏源码快照，不含原仓 Git 历史、refs、Actions 或发布资产。原研发仓保持 Private。
- **Removed / 已剔除**：内部审计报告与截图（`reports/`、`artifacts/`）、真实基线岗位池（13,798 条，含真实联系方式）、真实测试 fixture、运维备份/日志/上传目录。上方三项规模数字为注明日期的历史统计，非实时数据。
- **Synthetic / 合成替代**：`examples/` 下的岗位样例明确标注为合成数据，仅用于本地冒烟测试。

## Test status | 测试边界（诚实记录）

在隔离 venv（Python 3.13）中实际执行，非仅语法检查：

| 类别 | 结果 |
|---|---|
| main() 风格回归（归一化、去重、数据融合、权限、安全、同步等） | **30 PASS**（含合成基线下的安全回归、reconcile 幂等） |
| `test_accept.py` / `test_visibility_rules.py` | **SKIP — 数据规模门槛**：依赖被剔除的真实基线（>24 岗位 / 992 行审计 CSV），合成样例不满足其规模断言；不以伪造数据冒充 PASS |
| 浏览器 E2E / PostgreSQL 集成 / 真实同步 / 迁移工具（7 项） | **SKIP — 外部依赖**：需真实浏览器、PostgreSQL、生产服务端点，不属于公开快照可验证范围 |

生产数据、真实 API 与外部服务未在本快照测试中使用。

## Why this project matters / 值得关注的原因

- **Reusable pipeline / 可复用管线**：从多源岗位 → 归一化 → 证据校验 → 人工复核 → 发布门禁 → 检索/匹配的端到端流程，可迁移到招聘聚合、信息去重与内容治理场景。
- **Engineering details / 工程细节**：分页与大结果集性能排查、幂等重算、权限与安全回归测试，均带可执行的 `main()` 风格回归脚本。
- **Honest bounds / 诚实边界**：README 明确区分 30 项通过项、数据规模 SKIP 与外部依赖 SKIP，不把脱敏快照包装成生产系统。

## Screenshots & live demo / 界面与在线演示

> This is a **de-identified source snapshot**. It intentionally contains no screenshots with real business/user data, and none are fabricated here. The architecture is illustrated by the Mermaid diagram above; use the live entry to see the real product UI.
> 本仓库是**脱敏源码快照**，按合规要求不含含真实业务/用户数据的截图，也不在此伪造演示画面。架构见上方 Mermaid 图，真实界面请通过在线入口查看。

- **Live product / 在线产品**: https://jobradar.rice.vin/
- **Run locally / 本地运行**: see *Quick start* above; use only the included synthetic samples / 仅使用内置合成样例。

## Contributing / 贡献指南

Contributions and discussions are welcome:

- **Issues**: report a reproducible bug, ask a question, or propose an improvement. Please do **not** paste real credentials, personal data, or restricted research assets. / 提交可复现的问题、提问或改进建议；请勿粘贴真实凭据、个人信息或受限科研资产。
- **Forks**: fork freely for learning, adaptation, or experiments. This is the most welcome form of reuse. / 欢迎自由 Fork 用于学习、改造与实验。
- **Pull requests**: small, focused fixes to this snapshot are welcome. Keep changes consistent with the de-identified scope. / 欢迎针对本快照的小型、聚焦修复，保持脱敏范围一致。
- Related original research repositories remain **private** with full history; they are not part of this snapshot. / 原始科研仓保持完整历史与私有状态，不在本快照范围内。

## Support this project / 支持项目

If this project helps you, please **⭐ Star** the repo and consider forking it for your own experiments. Stars and issues are the main signal that keeps this project maintained — no fake engagement is used or requested. / 如果本项目对你有帮助，欢迎 **⭐ Star** 并 Fork 用于自己的实践；Star 与 Issue 是维持项目维护的主要信号，本项目不使用也不要求任何虚假互动。

## License / 许可

No open-source license is granted for this snapshot. Source is published as a portfolio showcase; reuse requires the author's permission. See *About this snapshot*.
中文：本快照未授予开源许可证，仅用于作品集展示；再使用需作者许可，第三方/科研成果权属由作者自行确认。

---

*Bilingual README · Maintained by [@faymjan](https://github.com/faymjan) · Star ⭐ if useful*

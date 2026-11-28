# MAAS-001｜建立 MyMaaS 开发基线

目标是以 New API 建立 MaaS 代码基线，建立从任务卡、提交到 PR 评审和验收报告的工作流程。上游 SHA 为 `04dfcbb7128982d78b63a2ecb15f6d20c7305f44`，目标为 [zhawei98213/mymass](https://github.com/zhawei98213/mymass)，工作目录为 `/Users/zha/Documents/CodeSpaces/mymaas`。

| 验收 | 标准 | 状态 |
| --- | --- | --- |
| 1 | 本地源码与固定 Git 树一致，保留许可证和归属声明 | 通过 |
| 2 | 目标仓库 `main` 可用远程 SHA 验证 | 通过 |
| 3 | 功能地图覆盖销售链路，链接可追到源码 | 通过，源码静态核对 |
| 4 | 项目规则、后续卡片、开发流程和报告提交首个 PR | [PR #6](https://github.com/zhawei98213/mymass/pull/6) |
| 5 | 使用已选定五色 Logo 和 `maas` 默认品牌，保留许可证及上游署名 | 见验收报告 |

[功能地图](../docs/mymass/feature-map.md) · [开发流程](../docs/mymass/development.md) · [验收报告](../docs/mymass/reports/MAAS-001.md)

基线提交为 `a841e4010b3a20f14a1521379f155b6f44163423`。评审分支为 `docs/maas-001-bootstrap`，[PR #6](https://github.com/zhawei98213/mymass/pull/6) 的目标分支为 `main`。下一张卡为 [MAAS-002](MAAS-002-baseline.md)，验收模型调用和扣费基线。

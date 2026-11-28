# MAAS-001 初始化报告

日期为 2026-11-28。[任务卡](../../../tasks/MAAS-001-bootstrap.md)

| 检查 | 状态 | 证据 |
| --- | --- | --- |
| GitHub 目标仓库 | 通过 | 仓库公开，账号有写权限。导入前 `git ls-remote` 返回空 refs。 |
| New API 基线 | 通过 | 上游 SHA 为 `04dfcbb7128982d78b63a2ecb15f6d20c7305f44`。Git 传输中断后改用固定提交归档。2,869 个文件的路径、内容哈希和文件模式一致，Git 树 SHA 为 `38cb6ab1d0b025ac4ed4968cee8691787e0c816b`。 |
| 远程 main | 通过 | 推送后 `git ls-remote --exit-code origin refs/heads/main` 返回快照提交 `a841e4010b3a20f14a1521379f155b6f44163423`。 |
| 功能地图 | 通过 | 按固定 SHA 核对管理路由、中继、分发、计费、充值和部署文件，逐条检查文档相对链接。 |
| 应用运行 | 待验证 | `go test ./...` 在解析 `go.mod` 时退出。本机 Go 1.16.1，源码要求 Go 1.26.10，Docker 和 Bun 未检测到。 |
| GitHub PR | 待评审 | [PR #6](https://github.com/zhawei98213/mymass/pull/6) 从 `docs/maas-001-bootstrap` 提交到 `main`。 |

基线提交是与上游 Git 树一致的独立源码快照，提交说明记录上游 SHA。文档 PR 可关闭，合并后可用回退提交撤销。应用运行由 [MAAS-002](../../../tasks/MAAS-002-baseline.md) 验证，支付与售卖由 [MAAS-003](../../../tasks/MAAS-003-sales.md) 验证。

## maas 品牌验收

| 检查 | 状态 | 证据 |
| --- | --- | --- |
| 前端 | 通过 | Bun 1.4.5 锁定依赖安装、`bun run build`、`bun run typecheck`、涉及文件格式检查及 lint 均通过。页脚保留一条既有 HTML 渲染警告。 |
| 品牌设置 | 通过 | `bun run test src/lib/__tests__/status-query.test.tsx` 通过 13 项，包含默认品牌和站点自定义品牌。 |
| 真实 HTTP 入口 | 通过 | Go 1.26.10 构建后以空 SQLite 启动隔离实例。首页标题、`GET /api/status` 和 `--help` 显示 `maas`，HTTP 返回的 `/logo.png` 和 `/favicon.ico` 与定稿资源逐字节一致。 |
| 邮件回归 | 通过 | `go test ./common -run 'Test.*Email' -count=1` 使用本机回环 SMTP 测试通过。 |
| Electron | 部分通过 | 窗口与安装器主图标与网页 PNG 一致。检查了托盘图标尺寸、脚本语法及已有安装的数据目录逻辑。跨平台打包与实际安装升级待验证。 |
| 上游归属 | 通过 | `LICENSE`、`NOTICE`、`THIRD-PARTY-LICENSES.md` 校验无变更，保留页脚署名及上游链接。 |

品牌变更可通过回退该提交撤销。已有实例的自定义站点品牌继续优先。

# MAAS-004 功能地图与协作验证

日期为 2026-11-28。业务基线为 `a841e40`，本地构建 `v1.0.0-rc.52`，Go 1.26.10 darwin/amd64、Bun 1.4.4、隔离 SQLite。不使用真实模型供方、支付账号或预览实例数据。任务入口见 [MAAS-004](../../../tasks/MAAS-004-collaboration.md)。

| 验证项 | 方法与实际结果 | 状态 |
| --- | --- | --- |
| 启动、首页及资产 | 源码构建后经 `GET /`、`/setup`、首页 JS/CSS、`/api/status` 验证，均为 HTTP 200 | 通过 |
| 注册、登录与角色 | 新 SQLite 库通过 `POST /api/setup` 初始化管理员，普通用户注册并登录。普通用户访问 `GET /api/channel/` 被拒绝 | 通过 |
| 渠道、价格与模型 Key | 管理员通过 `POST /api/channel/` 注册回环 HTTP 供应商，普通用户通过 `POST /api/token/` 创建限模型 Key，`GET /v1/models` 成功，`gpt-4o` 请求被拒绝 | 通过 |
| 普通用户调用扣费 | 向隔离账号注入 10,000 测试额度，经 `POST /v1/chat/completions` 调用 `gpt-4o-mini`。本地供应商返回输入 100、输出 20，定价倍率为输入 0.075、输出倍率 4、分组倍率 1，四舍五入得 14。钱包 10,000 → 9,962 → 9,986，日志记 14 | 通过 |
| 非零预扣的失败退款 | 本地供应商返回 503。请求进入供应商时钱包从 9,986 变为 9,948，最终回到 9,986。错误响应和余额分别从 API 读取 | 通过 |
| Go 相关回归 | controller、middleware、model、relay、service 五个包按关键能力过滤均通过。另一个专项批次共 83 个通过事件（含子测试），覆盖定价、Epay 重复入账与验签、订阅与钱包额度 | 通过 |
| 支付、订阅与真实模型 | 源码入口已定位。真实供应商、真金或沙箱支付及订阅购买的整链路尚未验证 | 待验证 |

本地运行证据为 `/tmp/mymass-local/map-verify/checks.log` 与 `/tmp/mymass-local/map-verify/final/checks.log`。第一次退款断言没有观察到非零预扣。延长输入后，在上游回包前读取钱包余额，验证确实发生预扣。后续重跑失败退款时保留这条检查。

## 复验命令

在包含已构建 `web/dist` 的基线源码目录，使用 Go 1.26.10 运行。

```sh
go test ./controller ./middleware ./model ./relay ./service -count=1 -run 'Test.*(Billing|TopUp|Pricing|Subscription|Token|Epay|Quota|Channel)'
go test ./relay/helper ./model ./controller ./service -count=1 -run 'Test(ModelPriceHelper|RechargeEpay|EpayCallbacks|.*Subscription|BillingSessionReserveWallet)'
```

本地运行复验使用独立回环实例和空 SQLite。先初始化、注册普通用户并注入测试额度，再配置单个 OpenAI 兼容回环模拟端点。模拟端点记录收到上游请求时的余额，正常返回固定 usage 100/20，失败返回 503。调用前后读 `/api/user/self`，成功后读 `/api/log/self`。使用足以产生非零预扣的长提示词。无需访问生产服务。

## 首轮复盘

- 失败状态码和最终余额一致只能说明最终未收费。要验证退款，增加上游接收请求时的余额观测，证明已产生非零预扣。
- 会话接续试跑以任务卡和本报告为输入。从同一张卡恢复证据和下一步，记录仍需向上一会话补问的问题。复盘结果由 PR 与版本会话写回本报告或流程。

产品设计与项目资产会话成功从仓库资料恢复 MAAS-003 依赖和下一步，并复述了错投转派规则。功能开发与本地验证会话从源码和报告核对了分支、未提交改动、预扣 38、净扣 14 和 503 全额退回，明确下一步缺真实授权测试渠道、模型和预算。两次演练均只读。

GitHub Projects 连接器未提供创建或更新入口，已尝试浏览器打开 Projects 页面，启动超时。首版看板发布在仓库文档分支。

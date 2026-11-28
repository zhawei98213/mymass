# New API 功能地图

基线为 New API 提交 `04dfcbb7128982d78b63a2ecb15f6d20c7305f44`。以下是源码静态核对结果。部署与交易验证见 [首轮报告](reports/MAAS-001.md)。

| 功能 | 使用入口 | 代码入口 | 迭代验收 |
| --- | --- | --- | --- |
| 初始化与账号 | 初始化、注册、登录、控制台 | [main.go](../../main.go)、[管理路由](../../router/api-router.go)、[鉴权](../../middleware/auth.go) | 初始化管理员，注册普通账号，确认角色权限隔离 |
| API Key | 控制台创建 Key，业务请求携带 Key | 管理路由 `/api/token`、[中继路由](../../router/relay-router.go) 的 `TokenAuth` | Key 生效、停用、额度或模型限制符合设置 |
| 模型目录与定价 | `/api/pricing`、后台模型定价 | 管理路由的 `GetPricing` 与 `/api/option/model_pricing` | 公布的价格与独立复算及实际扣减一致 |
| 渠道管理和中继 | 管理员维护渠道，客户端调用兼容 API | [分发中间件](../../middleware/distributor.go)、[中继控制器](../../controller/relay.go)、[relay](../../relay/) | 确认模型路由、上游报错、重试和流式调用结果 |
| 用量计费 | 中继预扣，按实际消耗结算 | [计费入口](../../service/billing.go)、[计费会话](../../service/billing_session.go) | 比较钱包和订阅的可用额度，验证失败和重试后实际扣减 |
| 钱包充值 | `/api/user/topup/info`、支付回调、管理员补单 | [充值控制器](../../controller/topup.go)、[充值订单模型](../../model/topup.go) | 金额和商户归属匹配，回调重放只入账一次，错误验签不入账 |
| 订阅 | `/api/subscription/plans`、购买和绑定套餐 | 管理路由的用户、管理员订阅组及支付路由、[计费会话](../../service/billing_session.go) | 核对购买、扣减顺序、额度刷新、到期和余额回退 |
| 日志与对账 | `/api/log`、充值记录和用量查询 | 管理路由、[日志模型](../../model/log.go)、[充值订单模型](../../model/topup.go) | 用调用前后余额、用量日志、支付流水和上游账单复算 |
| 控制台与部署 | React 控制台、Go 服务 | [web](../../web/)、[Web 路由](../../router/web-router.go)、[Dockerfile](../../Dockerfile)、[Compose](../../docker-compose.yml) | 用固定基线构建，检查初始化、首页和 API |

## 两条先验证的链路

- **调用扣费**。客户端 → `TokenAuth` → `Distribute` 选渠道 → `Relay` 转发和按策略重试 → 计费会话预扣及结算 → 用量日志。失败路径有退款入口，具体余额变化与失败重试结果待跑测。
- **充值到账**。用户发起充值 → 创建订单 → 支付渠道回调 → 验签与订单匹配 → 更新订单和额度 → 充值记录。以实际采用的支付渠道核验幂等与对账。

首轮迭代的业务依赖是渠道、定价、账号、Key、计费和日志。支付可先用测试环境或测试额度验证调用链，再接入真实收款。

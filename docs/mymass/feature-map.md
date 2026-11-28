# MyMaaS 功能地图

当前地图对应上游 `04dfcbb7128982d78b63a2ecb15f6d20c7305f44` 与本仓库源码基线 `a841e40`，运行构建为 `v1.0.0-rc.52`。范围覆盖从账户到模型售卖及账务的主链路。每行给出改动入口、验收方法及当前证据。[验证报告](reports/MAAS-004.md)

## 账户、配置与调用

产品默认显示为 `maas`。浏览器标题和 favicon 由前端构建产物提供，站点可通过系统信息设置自定义名称和 Logo。默认 Web Logo 位于 [web/public/logo.png](../../web/public/logo.png)，桌面构建使用 [electron/icon.png](../../electron/icon.png)。

| 能力 | UI 与 API | 源码与数据边界 | 已验证及改动后复验 |
| --- | --- | --- | --- |
| 启动与初始化 | [初始化页](../../web/src/routes/setup/index.tsx) · `GET /api/status` · `GET/POST /api/setup` | [启动与嵌入前端](../../main.go) · [Web 路由](../../router/web-router.go) · [初始化控制器](../../controller/setup.go) · [初始化记录](../../model/setup.go) | Intel Mac 源码构建、首页及 JS/CSS 返回 200，SQLite 新库创建管理员。部署、数据库类型或初始化变更后，用空库和有数据的库分别重启。 |
| 注册、登录与权限 | [登录页](../../web/src/routes/(auth)/sign-in.tsx) · `POST /api/user/register` · `POST /api/user/login` · `GET /api/user/self` | [账户控制器](../../controller/user.go) · [Session 与 Token 鉴权](../../middleware/auth.go) · [登录会话](../../service/auth_session.go) · [授权](../../service/authz/) | 隔离实例管理员及普通账户登录成功，普通用户无法访问渠道管理。权限改动复验角色隔离、会话失效及账户边界。 |
| 模型调用 Key | [Keys 页面](../../web/src/features/keys/api.ts) · `POST /api/token/` · `POST /api/token/:id/key` · `GET /v1/models` | [Key 管理](../../controller/token.go) · [Key 数据与额度](../../model/token.go) · [中继 TokenAuth](../../middleware/auth.go) | 普通用户创建限定模型 Key，鉴权列出模型并可调用允许模型，其他模型返回 403。Key 改动覆盖归属、权限、额度、停用和过期。 |
| 渠道与分发 | [渠道页](../../web/src/features/channels/api.ts) · `POST /api/channel/` · `GET /api/channel/` | [管理路由与授权](../../router/channel-router.go) · [渠道写入](../../controller/channel.go) · [渠道分发](../../middleware/distributor.go) · [渠道与候选缓存](../../model/channel_cache.go) | 管理员注册一个 OpenAI 兼容测试渠道，实际命中回环模型。多渠道权重、跨组重试和真实渠道健康待单独验证。 |
| 模型和定价 | [定价页](../../web/src/features/pricing/api.ts) · `GET /api/pricing` · `GET/PATCH /api/option/model_pricing` | [定价配置](../../controller/model_pricing_config.go) · [定价快照](../../model/pricing.go) · [倍率配置](../../setting/ratio_setting/) · [请求计价](../../relay/helper/price.go) | 读取目录里的模型与输出倍率，复算实际钱包扣减。定价改动同时核对目录、预扣、最终结算和日志口径。 |
| 模型中继 | `POST /v1/chat/completions`、`/v1/responses`、`/v1/messages`、Gemini 兼容路由 | [中继路由](../../router/relay-router.go) · [Relay 和重试](../../controller/relay.go) · [供应商适配](../../relay/channel/) · [协议 DTO 与转换](../../relaykit/) | OpenAI 兼容非流式成功与上游 503 已从 HTTP 入口验证。流式、Responses、Claude、Gemini、重试矩阵按具体任务选测。 |
| 钱包扣费与失败退款 | 调用前后 `GET /api/user/self` · 模型调用 · `GET /api/log/self` | [估算与退款入口](../../relay/request_billing.go) · [扣费服务](../../service/billing.go) · [资金来源及结算](../../service/billing_session.go) · [文本用量归一与写账](../../service/text_quota.go) | 普通用户钱包预扣 38，实际扣 14，消费日志 14。上游 503 预扣 38 后退回，余额未减少。改动复验预扣、结算、重复和失败。 |

## 售卖、订阅与账务

| 能力 | UI 与 API | 源码与数据边界 | 改动后复验与当前边界 |
| --- | --- | --- | --- |
| 充值与入账 | [钱包](../../web/src/features/wallet/api.ts) · `GET /api/user/topup/info` · `POST /api/user/pay` · `/api/user/epay/notify` · `/api/stripe/webhook` | [Epay 下单和验签](../../controller/topup.go) · [Stripe 回调](../../controller/topup_stripe.go) · [订单与钱包事务](../../model/topup.go) | 源码核对了签名、商户匹配和入账事务。测试案例覆盖重复入账和错误通道，执行结果见报告。实际商户支付与对账留给 MAAS-003。 |
| 订阅 | 钱包订阅面板 · `/api/subscription/plans` · `/api/subscription/self` · `/api/subscription/admin/plans` | [套餐和绑定控制器](../../controller/subscription.go) · [套餐、订单、使用记录](../../model/subscription.go) · [订阅重置任务](../../service/subscription_reset_task.go) · [资金会话](../../service/billing_session.go) | 变更时复验购买/绑定、扣费优先级、额度刷新、到期和钱包回退。真实套餐购买整链路待验证。 |
| 日志与对账 | [用量日志](../../web/src/features/usage-logs/api.ts) · `GET /api/log/self` · `GET /api/log/` · `GET /api/user/topup/self` | [日志查询](../../controller/log.go) · [消费日志](../../model/log.go) · [充值记录](../../model/topup.go) | 普通用户自己的消费日志与 usage 和钱包变化复算一致。管理端对账、支付流水和上游成本交叉复核留给 MAAS-003。 |
| 部署与回退 | [Dockerfile](../../Dockerfile) · [Compose](../../docker-compose.yml) · [PR 检查](../../.github/workflows/ci.yml) | [数据库连接与启动迁移](../../model/main.go) · [部署说明](../../README.md) | 本地 SQLite 已验证。PostgreSQL、MySQL、Redis、容器及迁移回退按目标环境验证。 |

## 修改链路的核对顺序

- 普通用户发起模型调用时，Key 鉴权与模型限制 → 渠道选择 → 价格与用量估算 → 预扣 → 上游返回 usage → 差额结算 → 写消费日志。最终失败走退款分支。定价口径变化同时核对公开定价与账务。
- 钱包售卖时，报价 → 创建待支付订单 → 渠道回调并验签 → 事务内推进订单及额度 → 充值记录 → 实际调用及对账。支付渠道各有回调，换渠道按该渠道复验订单唯一性、回调重放和错误签名。
- 产品设计和开发先定位受影响行。在任务卡写明 UI/API 入口、涉及的数据和验收方法。入口或行为变化时，同一个 PR 更新本地图、AGENTS.md 能力索引及回归证据。

## 扩展能力索引

以下能力已对照路由与实现定位。具体供应商和运行矩阵按改动范围补验。

| 能力 | 改动入口 | 回归重点 |
| --- | --- | --- |
| Playground 与其他协议 | [Playground](../../web/src/routes/_authenticated/playground/index.tsx) · [中继路由](../../router/relay-router.go) · [协议契约](../../relaykit/) · [用量归一](../../service/text_quota.go) | 按实际接口核对鉴权、流式结束、usage 换算、错误码。以路由实际注册为准，部分兼容路由返回未实现。 |
| 异步任务、任务插件 | [插件管理](../../web/src/routes/_authenticated/task-plugins/index.tsx) · [任务中继](../../relay/relay_task.go) · [轮询](../../service/task_polling.go) · [结算](../../service/task_billing.go) · [插件契约](../../pluginkit/) | 复验提交、轮询中和终态、失败退款、重复终态以及插件协议兼容。 |
| 管理 Token、授权和审计 | [管理 Token 控制器](../../controller/access_token.go) · [会话](../../service/auth_session.go) · [授权](../../service/authz/) · [审计记录](../../model/audit_log.go) | 区分控制台会话、个人管理 Token 和模型调用 Key。复验权限变更后的撤销、归属和审计。 |
| 系统配置与运维 | [系统设置入口](../../web/src/routes/_authenticated/system-settings/index.tsx) · [配置控制器](../../controller/option.go) · [运维任务](../../controller/system_task.go) · [部署控制器](../../controller/deployment.go) | 复验默认值、持久化后重启、多实例同步和失败回退。日志清理及部署操作使用隔离环境。 |

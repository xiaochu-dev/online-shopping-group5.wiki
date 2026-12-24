# Agent+ 智能体架构升级 · 需求澄清记录

- 组别：第 5 组（在线购物-第五组）
- 记录人：周到（产品经理）
- 记录日期：2026-12-13
- 依据文档：课程 Wiki `Agent+智能体架构升级需求.md`、`接入协议.md`（均为 2026-12-11 版本）
- 标注规则：**【文档】** = 协议/需求原文写明；**【我方】** = 文档未规定、由本组决定的口径

---

## 一、需求边界

| 条目 | 结论 | 来源 |
| --- | --- | --- |
| 改动方式 | 原有 Web 商城照常运行，**只在原系统上增量加接口，不要求重构** | 【文档】需求 §2、§八.4 |
| 阶段划分 | 4 个阶段独立验收，顺序「看见 → 加购 → 下单 → 答疑」，完成前一阶段再进入下一阶段 | 【文档】需求 §3 |
| 阶段 1–3 | 只做接口、不碰大模型，是本次骨架 | 【文档】需求 §3 |
| 阶段 4 | **必做**：商家智能体 `/api/agent/chat`；模型**必须国产，特别推荐 DeepSeek**；模型选型、API key 申请与部署由学生自行完成 | 【文档】需求 §五、§八.1 |
| 公网可达 | 平台服务器必须能访问到商城接口 | 【文档】需求 §八.5 |
| 收藏 | ACP 交易协议不含收藏/愿望单，收藏是 Web 端功能，智能体链路不经过，Web 收藏照常保留 | 【文档】需求 §4.3 注、协议 §6 注 |

---

## 二、接口口径（照做，无解释空间）

| 项 | 要求 | 来源 |
| --- | --- | --- |
| 鉴权 | 所有接口 `Authorization: Bearer <key>`，key 由我方生成并在接入页登记 | 【文档】协议 §0 |
| 幂等 | 所有 POST 必带 `Idempotency-Key`（UUID v4，≤255 字符）；重复请求返回缓存响应 + 响应头 `Idempotent-Replayed: true` | 【文档】协议 §0 |
| 金额 | 整数「分」，1 元 = 100 分，禁止浮点；货币 `CNY` | 【文档】协议 §0 |
| 版本 | 请求头 `API-Version: 2026-11-19` | 【文档】协议 §0 |
| 时间 | ISO 8601 UTC | 【文档】协议 §0 |
| 错误 | `{ type, code, message, param }`，不得返回笼统「失败」；错误码见协议 §7（UNAUTHORIZED / INVALID_PARAMS / PRODUCT_NOT_FOUND / STOCK_NOT_ENOUGH / SESSION_NOT_FOUND / CART_NOT_FOUND / ORDER_ALREADY_EXISTS / INTERNAL_ERROR） | 【文档】协议 §0、§7 |
| 发现文档 | `GET /.well-known/acp.json`，声明 name、protocol、capabilities、endpoints | 【文档】协议 §1 |

### 端点清单

| 阶段 | 端点 | 关键约束 |
| --- | --- | --- |
| 1 | `GET /api/agent/feed?page=&size=` | `page` 默认 1，`size` 默认 50、上限 100；必需字段 `id`/`name`/`price`/`stock`；`sku` 可选；`images` 必须顾客浏览器可直接访问的 https 公网地址；变体必须拆独立 `id` |
| 2 | `POST /carts`、`GET /carts/{id}`、`PUT /carts/{id}`、`POST /carts/{id}/cancel` | 不扣库存、不触发支付、无状态机，价格是估算值；`PUT` 为全量替换 `line_items`；取消后该 id 返回 404 |
| 3 | `POST /checkout_sessions`、`POST /checkout_sessions/{id}`、`GET /checkout_sessions/{id}`、`POST /checkout_sessions/{id}/complete`、`POST /checkout_sessions/{id}/cancel` | 每次响应返回权威状态（line_items、totals、messages、links）；创建不强制扣库存，`complete` 时校验并扣减；`complete` 生成订单落在本系统并返回 `order.id` + `permalink_url`；已 completed/canceled 再取消返回 405 |
| 4 | `POST /api/agent/chat` | 入参 `session_id`、`question`、`context{product_id, history}`，出参 `answer`、`products`；超时建议 ≤10 秒 |

---

## 三、需组内拍板的口径（文档没写死，但要先定，不能拖到实现时）

### 3.1 智能体下单的订单归属【我方】

> **12-16 更新：本节方案已被 12-15《补充澄清》覆盖（改为手机号隐形注册，见第七节）。**
> `agent_buyer_binding` 与 `/agent/bind` 仅保留可用，不再是结算前置条件。

协议 `complete` 只传 `buyer: { id, name }`，Cart 创建时才带 `buyer.email`，全程没有 Web 商城登录态；但要求「订单落在你们系统，买家登录 Web 商城支付、跟踪物流」。三个可行方案：

| 方案 | 做法 | 代价 | 风险 |
| --- | --- | --- | --- |
| A. email 匹配已有账号 | 用 Cart 阶段拿到的 email 找 `buyer` 表 | 改动最小 | 顾客没在 Web 注册就找不到归属，订单变孤儿；协议没保证 email 一定传 |
| B. 游客账号 + 认领链接 | 下单即建 guest 买家，订单带一次性口令码，`permalink_url` 里带该码；顾客登录后用码认领到自己账号 | 需加认领入口（迭代1 的口令码机制可直接复用） | 多一条页面流程 |
| C. 平台传可映射 id | 由平台传我们已有账号的 id | 我们无需改动 | 依赖平台侧配合，主动权不在我们 |

**倾向 B**：与迭代1 的 `token_code` 机制一致，不依赖平台，也不要求顾客先注册。需产品侧补一个「认领订单」页面。

### 3.2 feed 的商品范围【我方】

| 商品状态 | 是否进 feed | 理由 |
| --- | --- | --- |
| `on_sale` 且 `stock > 0` | 进 | 正常在售 |
| `on_sale` 且 `stock = 0` | 进（`stock: 0`） | 协议允许 `stock ≥ 0`；智能体可展示但下单时返回 `STOCK_NOT_ENOUGH` |
| `frozen` / `off_shelf` / `delisted` | 不进 | 不在售，展示出去会引导顾客下单失败 |

说明：协议只规定 `stock ≥ 0` 与「信息真实」，**没有明写过滤规则**，上表是本组口径。

### 3.3 幂等缓存的保存时长【我方】

协议只要求「重复请求返回缓存响应」，未规定保留多久。定为 **24 小时**，落一张幂等表（key + 请求指纹 + 响应码 + 响应体），过期由启动时清理。

---

## 四、现有系统与协议之间的差距（改造点）

| 现有情况 | 协议要求 | 差距与做法 |
| --- | --- | --- |
| `product.id` 是自增整数 | `id` 为全局唯一字符串 | 对外输出转字符串即可，不需要改库；一旦登记到平台不可再变 |
| 无 `sku`、无 `attributes` | `sku` 可选、`attributes` 为对象 | 可先留空；但 `attributes` 越完整越容易被检索，建议至少补「颜色/容量」这类描述 |
| 无变体概念，一款商品一行 | 颜色/尺寸必须拆成独立 `id` | 需在商品表加变体分组字段（或按命名约定拆行），否则阶段 3 无法指定规格 |
| `product.image_path` 与 `product_image.file_path` 存相对路径 | `images` 必须是公网 https 绝对地址 | 输出时按配置的站点根地址拼成绝对 URL；不能返回 `localhost` 或相对路径 |
| 两级分类、库存、多图已具备 | feed 需要 `category`、`stock` | 直接取，无需改动 |
| `cart` 表按 (buyer_id, product_id) 存行，**没有购物车头** | `POST /carts` 返回 cart id，`GET/PUT/cancel` 按 id 操作 | 需新增购物车头（id、buyer、状态、expires_at），行挂到头上；纯映射 `buyer_id` 无法表达多个车与取消态 |
| 下单入口依赖 Web 登录会话 | 智能体无登录态 | 需为智能体单开服务层下单入口（见 3.1） |
| 库存已有条件扣减（`WHERE stock >= ?`） | `complete` 校验并扣减、库存不足返回 `STOCK_NOT_ENOUGH` | 直接复用，把影响行数为 0 映射成该错误码 |
| 订单已有 `pending_payment` 与超时取消 | `complete` 只生成订单，支付在 Web 完成 | 智能体订单落 `pending_payment`，后续支付、超时取消链路不改 |
| 无序列表接口 | feed 分页 | 新增只读查询，注意排除非在售状态 |

---

## 五、文档未写死、按自定口径推进的项

| 项 | 处理 |
| --- | --- |
| 四阶段的权重、只完成部分阶段的成绩认定、各阶段截止时间 | 文档未规定，按四阶段顺序全部推进 |
| 阶段 4 验收的「N 类深度咨询问题」 | N 未给数值，自定四类题库：规格参数、定制、售后、物流 |
| 接入页未完成阶段的地址是否必填 | 在接入页点「测试连接」实测校验规则 |
| 公网地址稳定性 | 只能用临时隧道，地址变更后需重新登记；是否影响已通过阶段未确认 |
| Cart 与 Checkout 的关联 | 协议 4.1 创建结算的请求体**无 `cart_id`**，而 3.5 写「agent 从 Cart 读内容再创建结算」，两者无法在协议内对接。当前按 `line_items` 直传，**不支持「人在 Web 建车、智能体接手结算」的混合流程**；要做需自定义扩展字段 |

---

## 六、各阶段自测口径（提交接入前逐条过）

| 阶段 | 自测点 |
| --- | --- |
| 1 | 无 token 返回 401；分页边界（page=1/size=100）；每件商品字段齐全；`images` 在浏览器里能直接打开；变体可区分 |
| 2 | 创建返回 201 与 `expires_at`；`PUT` 全量替换后价格与总数正确重算；取消后再 `GET` 返回 404；重复 POST 同 key 返回缓存 |
| 3 | 创建不扣库存；`complete` 扣库存且订单落库状态为待支付；库存不足返回 409 + `STOCK_NOT_ENOUGH`；重复 `complete` 不产生第二张订单 |
| 4 | 四类问题各答对；超时 ≤10 秒；无 key 返回 401 |

> **12-16 更新**：阶段 4 的「四类」已被补充澄清改为 **3 类（定制、售后、规格细节）**，且必须实际接国产大模型，纯规则不算过。

---

## 七、12-15《Agent+ 需求与协议 · 补充澄清》后的口径修订（12-16 记）

来源：课程 Wiki `Agent+ 需求与协议 · 补充澄清.md`（2026-12-15 版）。原需求与协议保持原样，本页为增量口径，以下只列会改变实现/文档的条目。

### 7.1 买家身份与账号归属（覆盖原 §3.1）

| 项 | 新口径 | 对现有实现的影响 |
| --- | --- | --- |
| `buyer` 字段 | Cart 与 Checkout 统一 `{id, name, email, phone}`，四字段均可选；`buyer` 只是平台顾客标识，**不是**商城账号 | DTO `BuyerRef` 加 `phone`；创建会话不再查绑定表、不再因无买家拒绝 |
| 手机号隐形注册 | `complete` 时按 `buyer.phone` 匹配商城账号：已注册归该账号；未注册自动建号（用户名 = 手机号，随机初始密码）；**订单必须归属注册账号** | 新增 `BuyerIdentityService`：用户名=手机号优先 → 按 `phone` 列取最早注册 → 无则建号（`PasswordHasher` 哈希随机密码）。`agent_buyer_binding` / `/agent/bind` 保留可用但不再是下单前置，**不再返回 `BUYER_NOT_BOUND`** |
| 缺手机号 | 补充澄清未写错误码；【本组】按 400 `INVALID_PARAMS`、param `$.buyer.phone` 处理 | `complete` 缺少/非法手机号 400，不建号不下单，会话保持 `in_progress` 可重试 |
| 手机号唯一性 | 补充澄清把手机号当身份锚，但 `01-buyer.sql` 的 `phone` 不是唯一列（挑战 A 口径「电话可重复填」） | 当前策略：同一手机号命中多个老账号时取最早注册的（日志留痕）；是否加唯一索引/调整挑战 A 口径待与买家模块负责人确认 |

### 7.2 收货地址

- `complete` 新增**可选** `shipping_address {recipient, phone, address}`：传了写进订单 `buyer_name / phone / trade_address` 快照；收货人/电话缺失时回落账号资料。
- 未传 `shipping_address` 也照常生成待支付单；地址回落账号默认交易地点，仍为空则订单地址为空。
- **发货前必须有有效收货地址，否则禁止发货**：已实现为 `OrderStatusService.markShipped` 对空 `trade_address` 抛业务异常（覆盖物流发货与商家发货两条入口，因为都走 `markShipped`）。
- Web 端后续补地址的入口（买家在个人资料改默认交易地点、订单补地址）补充澄清未细化；当前只做了拦截。

### 7.3 订单状态机对接

- `complete` 后 checkout session = `completed`，订单业务状态 = **待支付**（`pending_payment`）；两层状态机分层。现有实现一致，无需改。
- 待支付 24 小时超时取消并回补库存（挑战 C 已有 `PaymentTimeoutJob`），无需改。

### 7.4 协议修正与错误

- 错误表新增 405 `SESSION_NOT_CANCELABLE`：已有，无需改。
- `API-Version` 缺失/不匹配 → 400 `INVALID_PARAMS`，param `$.headers.API-Version`：网关已校验；param 实际写 `API-Version`（补充澄清建议 `$.headers.API-Version`，不影响验收以接口能跑通为准）。
- `/.well-known/acp.json` 定为**阶段 1 必做验收项**：已有。
- 端点路径可自定义（以发现文档 `endpoints` 为准）：我们保持协议示例路径不变。

### 7.5 幂等细节

- 作用域**商户级**（同 key 跨接口不互相干扰）；至少保留到 session 终态：网关 `AgentFilter` + `agent_replay` 表统一做（同 key 同请求回缓存 + `Idempotent-Replayed: true`，同 key 不同路径/内容 409 `IDEMPOTENCY_KEY_REUSED`）；结算模块内 `create_key/complete_key` 保留兜底。网关表目前只增不删，满足下限。
- `ORDER_ALREADY_EXISTS`（409）返回**原订单对象** + 响应头 `Idempotent-Replayed: true`：原订单已带回；**响应头是 12-16 新增**（异常处理器 + `AgentFilter` 两处都加，否则会被网关重建响应时吃掉）。

### 7.6 库存与缺货

- 直扣 `product.stock`、不预占；`complete` 才扣：已有，无需改。
- `STOCK_NOT_ENOUGH` 后 session 保持 `in_progress` 可改量重试：已有事务回滚保证，12-16 补了断言与「改量后同一会话完成成功」的测试。
- 多商品部分缺货**整体失败**（不生成订单、不部分扣减）：已有（智能体整单回滚），无需改。

### 7.7 验收与归属分工

- **Web 端新增「手机号 + 验证码」登录**（保留用户名+密码；未注册首次登录可自动建号/引导设密）——买家/登录模块（胡成溯），不属于结算接口。
- **阶段 4 必须实际接国产大模型（推荐 DeepSeek），纯规则不算过；N = 3 类（定制、售后、规格细节）**——问答模块（胡成溯）。
- feed 定制商品照常进 feed 并标注「需回 Web 下单」；feed 只分页不做搜索；售罄 `stock=0` 二选一（我们保留 `stock=0` 进 feed）——feed 模块（黄程宇）。
- 四阶段分别验收计分；接入表单未完成阶段地址可留空；「测试连接」不建单不扣库存；`expires_at` 可选（建议 24h，不强制过期）——接入与验收口径。

### 7.8 12-16 已落地的代码（周到范围）

- `AgentCheckoutDtos`：`BuyerRef` 加 `phone`；新增 `ShippingAddress`；`CompleteRequest` 加 `shipping_address`。
- 新增 `BuyerIdentityService`：按手机号解析/自动建号。
- `CheckoutSessionService`：创建不再要求绑定/默认地点，`platform_buyer_id` 可空、`buyer_id` 先占 0；创建指纹改用手机号（或平台 id）+ 币种 + 明细。
- `CheckoutOrderService`：`complete` 接收 `CompleteRequest`，按 `buyer.phone` 定位买家，透传收货地址，完成时回写 `buyer_id`。
- `OrderCreateProvider.createOrderForAgent`：允许空地址、支持收货人/电话覆盖；原 Web 入口行为不变。
- `OrderStatusService.markShipped`：无有效收货地址禁止发货。
- 409 `ORDER_ALREADY_EXISTS` 带 `Idempotent-Replayed: true`（`AgentApiExceptionHandler` + `AgentFilter`）。
- 测试：`AgentCheckoutTest` 更新为 11 项（新增隐形注册/收货地址/同号多账号/缺手机号/无地址禁发货/缺货后改量重试等）；全量 **243 项 0 失败**。

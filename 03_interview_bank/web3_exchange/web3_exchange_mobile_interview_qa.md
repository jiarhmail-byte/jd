# Web3/交易所移动端面试题与答案

更新时间：2026-05-12

适用岗位：交易所 Android/Flutter 高级工程师、移动端架构、Web3 钱包、行情交易、AI-Native 交易助手、Bitget/Binance/OKX/Coinbase 类岗位。

## 岗位画像

交易所移动端和普通 App 最大区别在于：

- 数据高频：行情、K 线、订单簿、成交、资产估值都可能持续变化。
- 状态敏感：订单、资产、充值提现状态必须一致，不能只靠端侧猜。
- 安全要求高：签名、MPC、地址、授权、风控、KYC 都是高风险链路。
- 跨端复杂：原生、Flutter、WebView、小程序、DApp 容器经常共存。
- 国际化强：多语言、多法币、多地区合规、多网络质量。
- AI 有价值但危险：可以辅助解释、搜索、生成草稿，不能绕过确认和风控。

面试时要体现一句话：

> 我可以用 Android/Flutter 把体验做快，但在交易所场景里，我更重视事实源、安全边界、可观测性和可回滚。

## 板块一：行情、订单簿与高频数据

### 1. 行情页 WebSocket 高频数据如何设计？

#### 考察点

- WebSocket 连接管理、订阅管理、心跳重连。
- 高频数据合并、节流、背压。
- UI 局部刷新和列表性能。
- 弱网、断线、前后台切换。

#### 详细答案

交易所行情页通常包括 ticker、K 线、订单簿、成交流、资产价格。数据频率高，不能收到一条就全量刷新 UI。

设计链路：

```text
WebSocket
  -> Connection Manager
  -> Subscription Manager
  -> Message Parser
  -> Domain Event
  -> Aggregator / Throttle
  -> Repository / Store
  -> UI State
  -> Partial Render
```

关键设计：

- 连接层：心跳、断线重连、指数退避、网络切换、前后台策略。
- 订阅层：按页面可见性订阅，离开页面取消或降级。
- 消息层：按 topic 分发，避免全局大锁。
- 聚合层：高频价格合并，例如 100ms/250ms 批量推 UI。
- 状态层：内存 store 保存最新快照，必要时落 Room。
- UI 层：只刷新变化字段，RecyclerView 用 payload，Flutter 用细粒度 ValueListenable/StateFlow/Riverpod。
- 一致性：断线重连后重新拉 snapshot，再应用增量。

弱网策略：

- WebSocket 断线后显示旧数据和连接状态，不清空页面。
- 重连成功后先拉 REST snapshot，再恢复订阅。
- 对 sequenceId 不连续的订单簿增量，丢弃本地状态并重新同步。
- 前台恢复时强制刷新关键资产和订单状态。

#### 面试话术

> 行情高频流我会分连接、订阅、聚合、状态和渲染几层。WebSocket 层负责心跳、重连和 topic 分发；Repository 或 Store 维护最新快照；UI 不直接消费每一条 socket 消息，而是经过节流和 diff，只刷新变化字段。订单簿这类有 sequence 的数据，如果发现增量不连续，必须重新拉 snapshot，不能继续在错误状态上叠加。

#### 追问加分

- 高频数据 UI 刷新频率可以低于数据接收频率。
- 价格、涨跌幅、K 线、订单簿的刷新策略不同。
- WebSocket 消息解析可以放后台线程或 isolate，避免主线程 JSON 解析。

### 2. 订单簿 Order Book 如何保证一致性？

#### 详细答案

订单簿通常由 snapshot + delta 组成：

1. 通过 REST 拉取当前 snapshot。
2. WebSocket 接收增量 delta。
3. 用 sequenceId/updateId 判断顺序。
4. 如果 delta 丢失或乱序，重新拉 snapshot。

端侧数据结构：

- bids/asks 分别维护有序 Map。
- 同价位 size 为 0 表示删除。
- 聚合深度按 tick size 处理。
- UI 只展示 top N 档。

性能策略：

- 合并一批 delta 后再更新 UI。
- 计算深度条比例时只处理可见档位。
- 使用不可变快照给 UI，避免并发修改。
- 大量排序放后台线程。

#### 面试话术

> 订单簿我会按 snapshot + delta 设计，核心是 sequenceId 连续性。端侧维护 bids/asks 有序结构，delta 里数量为 0 就删除价位。只要发现 sequence 断了、乱序或本地状态不可信，就重新拉 snapshot。UI 只展示 top N，delta 批量合并后再 diff 刷新，避免每条消息都触发布局。

### 3. K 线图和交易图表如何优化？

#### 详细答案

K 线图难点是数据量、手势、绘制和实时更新。

优化策略：

- 只绘制当前 viewport 内可见 candle。
- 手势缩放和平移时使用矩阵变换和缓存。
- 十字线、浮层、指标线分层绘制。
- MA/EMA/BOLL/MACD 等指标在后台预计算。
- 实时 candle 更新只刷新最后一根或最后几根。
- 大历史数据分页加载。
- Android 自定义 View 中避免 `onDraw` 分配对象。
- Flutter 中可用 CustomPainter，并控制 `shouldRepaint` 粒度。

#### 面试话术

> K 线图我会按 viewport 绘制，不能把所有历史 candle 都画一遍。主图、指标、十字线和浮层分层，指标后台预计算，实时行情通常只更新最后一根 candle。Android 自定义 View 要避免 onDraw 创建对象，Flutter CustomPainter 要控制 shouldRepaint。手势期间可以降低部分阴影和复杂指标绘制，优先保证跟手。

## 板块二：交易、资产与状态一致性

### 4. 下单链路在移动端如何设计？

#### 考察点

- 表单校验、报价、风险提示、二次确认。
- 幂等、防重复点击、网络失败状态。
- 订单状态以服务端为准。

#### 详细答案

下单链路：

```text
Input
  -> Local Validation
  -> Quote / Preview
  -> Risk Check
  -> User Confirmation
  -> Submit with idempotency key
  -> Pending State
  -> Query / WebSocket Order Update
  -> Final State
```

本地可以做：

- 数量、价格、精度、最小下单额、余额预校验。
- 按钮防抖和 loading。
- 展示手续费、预估成交、风险提示。

本地不能做最终事实：

- 余额是否最终可用。
- 订单是否成交。
- 手续费最终金额。
- 风控是否通过。

异常处理：

- 提交接口超时：不能直接认为失败，要查询订单状态。
- 重复点击：使用 idempotency key 或 clientOrderId。
- 网络断开：展示 pending，恢复后查询。
- 服务端返回不确定状态：进入 reconciliation。

#### 面试话术

> 交易下单我会把端侧定位为预校验和交互层，最终事实源在服务端。端侧可以校验格式、精度、余额快照和最小下单额，但提交后必须用 clientOrderId 或幂等 key 防重复。接口超时不能直接提示失败，因为订单可能已到服务端，要进入 pending 并查询订单状态或等 WebSocket 回报。所有成交、撤单、资产变化最终以服务端状态为准。

### 5. 资产展示异常如何排查？

#### 详细答案

排查路径：

1. 判断风险：是否影响真实资产，还是仅展示异常。
2. 定位用户范围：版本、地区、币种、账户类型、网络、灰度。
3. 查端侧链路：缓存、汇率、精度、排序、隐藏小额资产、WebSocket。
4. 查服务端链路：资产接口、行情接口、风控冻结、充值提现状态。
5. 查数据转换：decimal 精度、科学计数法、舍入、法币估值。
6. 查配置：币种开关、链开关、维护状态、AB 实验。
7. 止血：关闭异常入口、降级服务端权威页面、回滚版本。
8. 防复发：contract test、精度测试、监控告警、灰度回放。

#### 面试话术

> 资产展示异常我会先判断是否影响真实资产和交易决策。如果只是展示，也要谨慎，因为它会影响用户信任。定位上我会按用户、版本、币种、账户类型、灰度和 TraceId 聚类，再查端侧缓存、汇率、精度、排序和服务端资产接口。金额相关尤其要查 decimal 精度和舍入。高风险先降级或回滚，修复后补 contract test 和线上告警。

### 6. 金额精度为什么不能用 Float/Double？

#### 详细答案

交易所金额、价格、手续费、汇率都不能用二进制浮点数直接计算。`Float`/`Double` 会有精度误差，可能导致显示、下单、签名或风控不一致。

策略：

- Kotlin/Java 使用 `BigDecimal`，并明确 `scale` 和 `RoundingMode`。
- 资产数量可内部用最小单位整数表示，例如 satoshi、wei。
- JSON 里金额建议用 string，避免解析为 double。
- UI 展示和业务计算分离。
- 金额格式化要区分截断、四舍五入、向下取整。
- 下单参数以服务端规则校验为准。

#### 面试话术

> 交易金额不能用 Float/Double，因为二进制浮点会产生误差。客户端金额我会用 BigDecimal 或最小单位整数，接口里金额尽量用 string 传输。展示格式化和业务计算要分开，下单时明确 scale 和 rounding mode。尤其手续费、滑点、最小下单额、链上 gas 这些字段，必须和服务端规则保持一致。

## 板块三：钱包、链上交易与 DApp

### 7. Web3 钱包签名链路如何设计？

#### 考察点

- 私钥/MPC 不出安全边界。
- 签名前展示完整可读信息。
- EIP-712、personal_sign、交易签名的区别。
- 防钓鱼、防重放、审计。

#### 详细答案

签名链路：

```text
DApp / Business Request
  -> Parse
  -> Risk Analyze
  -> Human-readable Preview
  -> User Confirmation
  -> Secure Signing
  -> Submit / Return Signature
  -> Audit
```

关键原则：

- 私钥或 MPC key share 不暴露给 JSBridge 或普通业务层。
- 签名请求必须解析成人类可读内容。
- 对合约地址、spender、amount、chainId、nonce、deadline 做风险提示。
- EIP-712 typed data 要展示 domain、message、关键字段。
- `eth_sign` 风险高，尽量限制或强提示。
- chainId 防止跨链重放。
- 高风险授权，如 unlimited approve，必须强提示。

#### 面试话术

> 钱包签名我会把解析、预览、确认和真正签名隔离。DApp 或业务层只能提交签名请求，不能接触私钥或 MPC key share。签名前必须把原始 payload 解析成人能看懂的信息，比如合约、spender、amount、chainId、nonce、deadline。EIP-712 typed data 比盲签更适合展示结构化内容；高风险授权和 eth_sign 要做强提示或限制。最终签名走安全模块，并全链路审计。

### 8. MPC 钱包和普通私钥钱包在客户端上有什么差异？

#### 详细答案

普通钱包通常由单一私钥控制。MPC 钱包把密钥分片，单个设备或服务端都不持有完整私钥，通过多方计算完成签名。

客户端关注点：

- key share 安全存储。
- 设备绑定和恢复流程。
- 签名时和服务端协同。
- 生物识别/设备认证。
- 风险控制和限额。
- 备份、迁移、丢设备恢复。
- 签名失败、网络中断的状态恢复。

#### 面试话术

> MPC 钱包客户端不是简单保管私钥，而是保管 key share 并参与签名协议。它的工程重点是设备绑定、安全存储、恢复流程、签名会话状态和服务端协同。网络中断时要能判断签名会话是失败、过期还是可恢复。用户体验上要把复杂协议隐藏掉，但安全上必须保留设备认证、风控、限额和审计。

### 9. WalletConnect / DApp 浏览器 / JSBridge 有哪些安全风险？

#### 详细答案

风险点：

- 恶意 DApp 请求危险签名。
- JSBridge 暴露过多 native 能力。
- origin 校验不严。
- 深链参数被篡改。
- WebView 开启不必要文件访问。
- 钓鱼域名伪装。
- approve 无限授权。

治理：

- 域名/origin 白名单和风险评级。
- JSBridge 方法白名单，参数 schema 校验。
- 签名请求单独安全预览页。
- 高风险合约和地址黑名单。
- 交易模拟和风险提示。
- WebView 安全配置，关闭不必要能力。
- WalletConnect session 权限最小化。

#### 面试话术

> DApp 容器最危险的是 JSBridge 和签名权限。我的原则是 DApp 只能请求能力，不能直接执行能力。JSBridge 要做方法白名单、origin 校验和参数 schema 校验；签名请求进入独立安全确认页，展示合约、金额、授权对象和 chainId。无限授权、陌生合约、钓鱼域名要强提示或拦截。

### 10. 链上交易状态如何展示？

#### 详细答案

链上交易不是提交后立刻最终完成。状态通常包括：

```text
Created
  -> Signed
  -> Broadcasted
  -> Pending
  -> Confirming
  -> Success / Failed / Dropped / Replaced
```

客户端策略：

- 广播成功只表示交易进入 mempool，不代表成功。
- 按链和交易 hash 查询状态。
- 展示确认数。
- 支持 speed up / cancel，取决于链和业务。
- 处理 nonce 冲突、gas 不足、reorg。
- 本地 pending 记录要和服务端/链上状态 reconciliation。

#### 面试话术

> 链上交易状态要避免把 broadcasted 当 success。客户端会展示 pending 和确认数，用 txHash 查询链上状态，并处理 dropped、failed、replaced 等情况。本地 pending 状态需要和服务端或链上做 reconciliation，不能只靠一次接口返回。对用户来说要解释清楚手续费、确认数和失败原因。

## 板块四：安全、风控与合规

### 11. AI 交易助手如何避免资金风险？

#### 详细答案

AI 交易助手只能做：

- 行情解释。
- 风险提示。
- 帮用户生成查询或草稿。
- 自然语言转筛选条件。
- 生成下单预览。

AI 不能直接做：

- 绕过确认提交订单。
- 改写服务端报价。
- 决定用户风险等级。
- 读取未授权隐私数据。
- 直接签名或划转资产。

安全中间层：

```text
AI Intent
  -> Risk Classifier
  -> Tool Permission
  -> Parameter Validator
  -> Server Preview
  -> User Confirm
  -> 2FA / Risk Engine
  -> Submit
  -> Audit
```

#### 面试话术

> AI 在交易场景只能是辅助层。它可以解释行情、生成筛选条件、准备下单预览，但不能绕过确认和风控直接交易。我的设计会在 AI 和业务工具之间加 Action Guard，做风险分级、权限校验、参数校验、服务端预览、用户确认、2FA 和审计。模型输出永远只是候选意图和参数，最终事实以服务端为准。

### 12. KYC、反洗钱和地区合规对客户端有什么影响？

#### 详细答案

客户端关注：

- 地区功能开关。
- KYC 等级决定能力入口。
- 提现/交易/合约权限根据合规状态展示。
- 敏感文案和风险提示本地化。
- 用户数据最小采集。
- 日志脱敏。
- 合规状态变化要实时同步。

#### 面试话术

> 合规不是纯服务端问题。客户端要根据地区、KYC 等级和风险状态控制入口展示、提示和流程，但最终权限以服务端返回为准。端侧不能缓存过期合规状态导致用户进入不可用流程。日志和埋点也要脱敏，不能把证件、地址、token、完整交易信息打出去。

### 13. 如何设计交易所 App 的风控降级和灰度？

#### 详细答案

降级策略：

- 行情降级：降低刷新频率，切 REST 轮询。
- 交易降级：只允许撤单，不允许新下单。
- 资产降级：展示服务端快照，关闭估值动画。
- DApp 降级：禁用高风险签名。
- AI 降级：只解释，不执行工具。

灰度：

- 按版本、地区、用户分层、设备、功能开关。
- 高风险功能小流量灰度。
- 实时监控错误率、投诉、交易失败率、Crash/ANR。
- 一键回滚或关闭开关。

#### 面试话术

> 交易所降级要按业务风险分层。行情问题可以降刷新频率或切轮询；交易链路异常时宁可限制新下单，也要保留撤单能力；AI 异常时降级成解释模式，不再调用工具。灰度要按地区、版本、用户层级和功能开关推进，并有一键关闭能力。

## 板块五：Android/Flutter 跨端与动态化

### 14. 交易所为什么常同时使用 Native、Flutter、WebView、小程序？

#### 详细答案

不同技术适合不同业务：

| 技术 | 适合 |
| --- | --- |
| Native | 核心交易、钱包签名、性能敏感、安全敏感 |
| Flutter | 跨端一致的复杂业务页面、资产、活动、工具页 |
| WebView | 资讯、帮助中心、运营活动、DApp |
| 小程序/动态容器 | 高频变化、跨端投放、生态能力 |

策略：

- 核心链路稳定优先。
- 高频运营动态优先。
- 安全链路原生兜底。
- 统一路由、登录态、埋点、风控、主题和多语言。

#### 面试话术

> 交易所很少只靠一种技术。核心交易、签名、安全确认页我倾向原生；跨端一致且复杂的业务可以 Flutter；资讯、活动、DApp 用 WebView 或动态容器。关键是统一路由、登录态、风控、埋点和降级，不然多技术栈会让状态和安全边界失控。

### 15. WebView 容器如何设计才适合交易所？

#### 详细答案

能力：

- 统一登录态。
- JSBridge 白名单。
- 风险域名识别。
- 页面加载性能监控。
- 文件上传、相机、剪贴板权限控制。
- H5 离线包和版本校验。
- 崩溃/白屏监控。

安全：

- 校验 URL、origin、scheme。
- 禁止任意跳转到危险 scheme。
- JSBridge 参数 schema 校验。
- 高风险能力必须 native 确认。
- 关闭不必要 WebView 设置。

#### 面试话术

> 交易所 WebView 容器我会把性能和安全一起设计。性能上有离线包、预加载、白屏监控；安全上有域名校验、JSBridge 白名单、参数 schema、权限控制和高风险 native 确认。尤其 DApp 和活动页不能拿到过宽的 native 能力，所有桥接能力都要可审计、可灰度、可关闭。

## 板块六：AI-Native 与 MCP 在交易所的加分题

### 16. MCP Tool 如何封装交易所业务能力？

#### 详细答案

MCP Tool 可以封装低风险查询和中风险预览能力：

```text
market.search
asset.balance.read
order.history.query
convert.quote.preview
risk.notice.explain
support.ticket.create
```

高风险能力必须拆成 preview 和 submit：

```text
trade.order.preview
trade.order.submit
withdraw.preview
withdraw.submit
```

submit 需要：

- 用户确认 token。
- 风控通过。
- 2FA/MPC/设备验证。
- 幂等 key。
- 审计 id。

#### 面试话术

> 我会把交易所 MCP Tool 按风险拆分。查询类可以直接执行，预览类可以自动准备，但提交类必须要求用户确认和风控凭证。比如下单要拆成 order.preview 和 order.submit，preview 返回费用、滑点和风险，submit 必须带确认 token、幂等 key 和审计 id。这样 Agent 可以提升效率，但不能越过安全边界。

### 17. AI 如何辅助客服、风控和线上排障？

#### 详细答案

场景：

- 客服：根据订单、充值提现状态生成解释，但不泄露敏感信息。
- 风控：聚类异常行为，辅助人工审核。
- 排障：APM + Crash + TraceId 生成根因候选。
- 运营：自然语言生成卡片和活动配置草稿。

限制：

- AI 输出必须带证据。
- 不能自动修改用户资产状态。
- 不能自动解除风控。
- 不能泄露 KYC 和隐私数据。

#### 面试话术

> AI 在交易所内部也很有价值，比如客服解释、异常聚类、APM 排障和运营配置生成。但我会要求 AI 输出证据链和置信度，不能自动修改资产、解除风控或暴露 KYC 数据。它更像辅助分析和草稿生成，最终动作必须由规则系统、人工或受控工具执行。

## 高频补充题清单

1. 行情 WebSocket 重连后如何恢复订阅和数据一致性？
2. 订单提交超时，用户问到底成功还是失败，你怎么设计 UI 和状态查询？
3. 充值已上链但 App 没到账，客户端如何展示和排查？
4. 提币地址如何做风险识别和用户确认？
5. 为什么交易金额用 string 传输？
6. 如何防止用户重复下单或重复提现？
7. WebView JSBridge 如何做能力分级？
8. DApp 请求无限授权时客户端如何提示？
9. Flutter 页面和原生交易页面如何共享登录态、风控态和主题？
10. AI 交易助手可以自动下单吗？边界在哪里？
11. Web3 钱包里 chainId、nonce、gas、slippage 各自有什么风险？
12. 如何设计多语言、多法币、多时区的资产展示？
13. 全球弱网场景下行情和交易如何降级？
14. 如何证明行情列表优化有效？
15. 如何从线上投诉反推端侧监控缺口？

## 最后 1 分钟总括话术

> 如果应聘交易所移动端，我会强调三类能力：第一是高频数据体验，行情、订单簿、K 线和资产列表都要通过快照、增量、diff、节流和局部刷新保证流畅；第二是交易和钱包安全，金额精度、幂等、签名预览、风控、审计和用户确认不能让位于体验；第三是跨端和 AI 能力，Flutter/WebView/MCP/Agent 可以提效，但必须放在统一路由、权限、风控和降级体系里。

## 参考资料

- [EIP-712 typed structured data](https://eips.ethereum.org/EIPS/eip-712)
- [EIP-1193 Ethereum Provider JavaScript API](https://eips.ethereum.org/EIPS/eip-1193)
- [WalletConnect documentation](https://docs.walletconnect.network/)
- [OWASP MASVS](https://mas.owasp.org/MASVS/)
- [Android Security best practices](https://developer.android.com/privacy-and-security/security-best-practices)
- [Android WebView security](https://developer.android.com/privacy-and-security/risks/insecure-webview-native-bridges)
- [Flutter platform channels](https://docs.flutter.dev/platform-integration/platform-channels)
- [Model Context Protocol architecture](https://modelcontextprotocol.io/docs/learn/architecture)


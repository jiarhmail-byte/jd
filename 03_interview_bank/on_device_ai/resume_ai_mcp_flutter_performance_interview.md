# 简历定制面试题：AI-Native、MCP、Flutter 混合栈与性能优化

更新时间：2026-05-12

适用岗位：AI-Native 移动端、Flutter/Android 资深工程师、跨端架构、资产/交易/钱包业务客户端。

## 使用方式

这份题库来自简历亮点反推，面试目标不是“证明我知道概念”，而是证明三件事：

1. MCP/AI Agent 不是包装 API，而是有协议边界、上下文治理、工具编排和安全审计。
2. 大规模列表、启动优化、内存治理能拿出可量化的基准线和定位链路。
3. 资产和 MPC 钱包场景下，AI 只能辅助，不能绕过交易安全、权限、风控和用户确认。

## 面试纠偏：MCP、Skill、Agent、端侧模型不要混讲

面试官很可能会抓住 MCP 深挖。建议主动讲清映射关系：

- MCP 是 Model Context Protocol，本质是让 AI 应用用标准方式连接外部上下文和能力。
- 官方概念里有 Host、Client、Server。Host 是 AI 应用，Client 维护到 Server 的连接，Server 暴露能力。
- MCP 基于 JSON-RPC 消息模型，能力包括 Tools、Resources、Prompts 等。
- Transport 常见是 stdio 和 Streamable HTTP。移动端不一定要在 App 内跑一个本地 server，也可以通过网关、SDK 或宿主进程桥接到 MCP Server。
- 简历里的 Skill 可以解释为内部封装层：一个 Skill 对外映射为 MCP Tool/Prompt/Resource，对内绑定业务服务、权限、参数 schema、校验器和审计。
- 端侧 LLM 和 MCP 没有必然绑定。端侧模型可以做意图识别、信息抽取、隐私预处理；复杂规划和工具调用可以在云端 Agent 或受控网关完成。

稳妥话术：

> 我在简历里用 Skill 这个词，是我们内部对 AI 可调用业务能力的抽象。严格对 MCP 来说，它通常会映射成 Tool、Resource 或 Prompt。我的设计重点不是让模型随便调业务接口，而是把业务能力用 schema、权限、上下文、确认和审计包起来，再通过 MCP 或兼容 MCP 的网关暴露给 Agent。

## 第一维度：AI-Native 与 MCP 协议

### 1. MCP 在移动端如何落地？

#### 面试官想确认

- 你是否理解 MCP 架构，而不是把它当普通 HTTP API。
- 移动端到底是 Host、Client 还是 Server。
- 你如何处理网络、权限、用户确认、流式输出和审计。

#### 回答结构

1. 先讲架构边界：移动端不一定直接跑 MCP Server，通常有三种落地方式。
2. 再讲协议能力：Tools/Resources/Prompts、schema、capability negotiation、JSON-RPC。
3. 再讲业务封装：Skill Registry、权限、参数校验、执行器、审计。
4. 最后讲移动端限制：电量、后台、网络、隐私、资金安全。

#### 详细答案

移动端落地 MCP 我会分三种形态：

| 形态 | 说明 | 适合场景 |
| --- | --- | --- |
| App 作为 MCP Host/Client | App 内嵌 AI 助手，由 App 连接 MCP Server | 移动端 AI 助手、智能客服、智能操作 |
| App 内本地 MCP Server | App 暴露本地业务能力给同进程/本机 AI Runtime | 高隐私、离线、内部调试工具 |
| 云端 MCP Gateway | 移动端把上下文发给云端 Agent，云端通过 MCP 调后端工具 | 复杂编排、多系统集成、易治理 |

我更倾向生产环境用“移动端轻 Client + 云端 MCP Gateway + 端侧安全中间层”的组合。原因是移动端受后台限制、网络波动、系统权限和包体积限制，不适合把复杂工具编排都放在 App 内。端侧负责收集上下文、做权限确认、展示流式结果、执行低风险本地能力；云端 MCP Gateway 负责连接多业务系统、做长链路编排和审计。

一个典型链路：

```text
User Intent
  -> Mobile Context Collector
  -> Policy & Consent Layer
  -> AI Host / Agent
  -> MCP Client
  -> MCP Gateway / Server
  -> Skill Registry
  -> Tool Executor
  -> Business Service
  -> Result Validator
  -> Mobile UI Confirmation / Render
```

Skill 封装通常包含：

```json
{
  "name": "asset_convert_quote",
  "description": "Get a quote for converting one asset to another.",
  "inputSchema": {
    "fromAsset": "string",
    "toAsset": "string",
    "amount": "decimal",
    "accountId": "string"
  },
  "riskLevel": "medium",
  "permissions": ["asset.read", "quote.read"],
  "requiresUserConfirmation": false,
  "timeoutMs": 3000,
  "auditTags": ["asset", "convert", "quote"]
}
```

真正执行交易的 Skill 要更严格：

- 报价查询可以自动调用。
- 下单、划转、授权、地址变更必须用户确认。
- 大额或高风险动作必须二次验证，比如 2FA、MPC 签名、多因子风控。
- AI 不能直接绕过服务端风控和交易引擎。

#### 面试话术

> 我会把移动端 MCP 落地拆成三层：端侧上下文和确认、Agent 编排层、MCP 工具层。生产环境我不倾向让 App 直接承担完整 MCP Server，而是让移动端作为轻 Client 或 Host，复杂工具连接放到云端 MCP Gateway。简历里的 Skill 是我们内部业务能力抽象，对外可以映射成 MCP Tool/Resource/Prompt，对内绑定参数 schema、权限、风控、执行器、结果校验和审计。端侧重点是拿到用户授权的上下文、展示流式结果、确认高风险动作，以及保证 AI 不能越权调用资金相关能力。

#### 可追问准备

- MCP 的传输可以是 stdio 或 Streamable HTTP；移动端生产更常见通过 HTTP 网关或 SDK 间接连接。
- JSON-RPC 请求要有 request id，方便超时、取消和链路追踪。
- 流式输出可以分成模型 token 流、工具调用事件流、业务执行进度流，不要混在一个 UI 状态里。
- 用户确认不是 UI 弹窗这么简单，它要进入审计链路。

### 2. MCP 上下文管理与多 Skill 编排

#### 面试官想确认

- 你是否能解释 Context 不是简单拼 prompt。
- 多工具调用时如何维护状态、一致性、回滚和观测。
- Agent 编排和业务事务边界是否清晰。

#### 详细答案

上下文管理我会分为四类：

| 上下文 | 示例 | 管理方式 |
| --- | --- | --- |
| 会话上下文 | 用户问题、历史对话、当前任务 | 短期 memory，做摘要和窗口裁剪 |
| 页面上下文 | 当前资产页、选中币种、表单内容 | 端侧结构化采集，只传必要字段 |
| 业务上下文 | 账户权限、风控状态、报价、订单状态 | 通过 Resource/Tool 实时读取 |
| 安全上下文 | 登录态、设备可信度、2FA 状态、风险等级 | 策略引擎判断，不交给模型自由决定 |

多 Skill 组合不能完全让 LLM 自由发挥，我会加一个受控 Planner：

```text
Intent
  -> Plan Draft
  -> Tool Schema Match
  -> Policy Check
  -> Execution DAG
  -> Step-by-step Execute
  -> Result Validate
  -> User Confirm if needed
  -> Commit / Rollback / Compensate
```

举例：用户说“帮我把小额 USDT 换成 BTC”。

可能计划是：

1. `asset_list_read`：读取用户授权范围内的小额资产。
2. `convert_rule_read`：读取小额兑换规则和支持币种。
3. `asset_convert_quote`：请求报价。
4. `risk_check`：检查风险和额度。
5. `user_confirm`：展示兑换金额、汇率、手续费、滑点、风险提示。
6. `asset_convert_submit`：用户确认后提交。
7. `order_status_query`：查询结果并展示。

注意：第 1-4 步可以是 AI 辅助编排，第 5 步必须用户确认，第 6 步必须走服务端交易校验和风控。

上下文压缩策略：

- 对话历史做摘要，不把完整日志都塞给模型。
- 页面上下文结构化，例如 asset、amount、route、visibleState。
- 业务敏感字段脱敏或只传引用 id。
- 工具返回结果做白名单字段过滤。
- 大对象使用 Resource URI 或业务 id，不直接塞 prompt。

#### 面试话术

> 我不会把上下文管理理解成简单拼 prompt。移动端上下文至少分会话、页面、业务和安全四类。会话上下文可以摘要，页面上下文要结构化采集，业务上下文通过 Tool/Resource 实时读取，安全上下文由策略引擎判断而不是交给模型。多 Skill 编排时，我会让模型生成 plan draft，但真正执行前要做 schema match、policy check，生成可观测的 DAG。涉及资金的提交动作必须停在用户确认和服务端风控之前，AI 只能辅助准备和解释，不能直接 commit。

#### 结果校验机制

- 参数 schema 校验：类型、枚举、范围、必填。
- 业务规则校验：币种是否支持、额度是否合规、账户是否可用。
- 权限校验：用户、设备、会话、功能开关。
- 结果一致性：报价 id、过期时间、金额和手续费不能被模型改写。
- 幂等：提交类 Tool 要有 idempotency key。
- 审计：每次工具调用记录 requestId、userId、tool、params hash、result hash、riskLevel。

### 3. AI Agent 代码生成、逻辑校验与幻觉控制

#### 面试官想确认

- AI 提效是否进入工程闭环。
- 代码生成是否有规范和测试门禁。
- 你是否能控制幻觉和安全风险。

#### 详细答案

我会把 AI 代码生成分成“建议”和“落地”两层。AI 可以生成候选代码，但不能直接绕过 CI、Review、测试和安全扫描。

闭环如下：

```text
Requirement / Bug
  -> Context Pack
  -> AI Draft
  -> Static Rules
  -> Unit / Golden / Integration Tests
  -> Security Scan
  -> Human Review
  -> Staged Rollout
  -> Runtime Metrics
```

Context Pack 包含：

- 相关源码片段和接口定义。
- 团队编码规范。
- 架构边界，例如 UI 不直接调 API。
- 已有测试和错误日志。
- 禁止项，例如不能改交易签名流程、不能记录敏感字段。

幻觉控制：

- 让 AI 输出修改计划和依赖假设，先审计划再写代码。
- 限制修改文件范围。
- 要求引用真实文件、真实 API，不允许虚构类名。
- 用编译、lint、类型检查、单测、快照测试验证。
- 对资金、权限、加密、隐私相关代码设置人工强审。
- AI 生成的业务规则必须回到服务端规则源校验。

逻辑校验：

- 单元测试覆盖正常、异常、边界、权限失败。
- 属性测试或 fuzzing 覆盖金额、精度、币种、网络异常。
- Golden test 覆盖智能卡片 UI。
- Contract test 覆盖端云协议。
- 静态扫描检查敏感日志、硬编码密钥、不安全 API。

#### 面试话术

> 我不会让 AI 直接提交代码。我的做法是把 AI 放进工程闭环里：先提供 context pack，包括相关源码、规范、架构边界和禁止项；让 AI 输出修改计划和假设；再限制修改范围生成候选代码。之后必须经过编译、lint、单测、快照测试、安全扫描和人工 review。幻觉控制的核心不是靠 prompt 祈祷，而是靠真实上下文、schema、测试、CI 门禁和高风险代码强审。

### 4. 智能卡片 DSL 与自然语言到 DSL

#### 面试官想确认

- DSL 是否真的设计过。
- NLU 准确率怎么保证。
- 卡片渲染、业务动作、安全边界如何统一。

#### 详细答案

智能卡片 DSL 我会设计成声明式、可校验、可版本化的结构，而不是让模型直接生成 Flutter Widget 代码。

一个资产卡片 DSL 示例：

```json
{
  "schemaVersion": "1.2",
  "cardType": "asset_action",
  "title": "小额兑换",
  "dataBindings": {
    "fromAsset": "$context.selectedAsset",
    "toAsset": "BTC",
    "amount": "$tool.assetDust.amount"
  },
  "layout": {
    "sections": [
      { "type": "asset_summary", "fields": ["fromAsset", "amount", "estimatedValue"] },
      { "type": "quote", "fields": ["rate", "fee", "expiresAt"] },
      { "type": "actions", "primary": "confirm_convert", "secondary": "cancel" }
    ]
  },
  "actions": [
    {
      "id": "confirm_convert",
      "type": "business_route",
      "route": "asset/convert/confirm",
      "riskLevel": "high",
      "requiresUserConfirmation": true
    }
  ]
}
```

核心设计：

- DSL 只描述 UI、数据绑定和允许的动作，不包含任意代码。
- 组件类型白名单，比如 asset_summary、quote、risk_notice、action_button。
- Action 白名单，只能映射到注册过的业务路由或 Tool。
- schemaVersion 支持兼容和灰度。
- 客户端用 JSON Schema 或自研 validator 校验。
- 渲染失败有 fallback 卡片或普通页面。

自然语言到 DSL 不建议一步到位让 LLM 直接吐完整 DSL。更稳的是三段式：

```text
Natural Language
  -> Intent + Slots
  -> Business Plan / Tool Results
  -> DSL Template Fill
```

例如“小额兑换”：

1. 意图识别：`asset_dust_convert`。
2. 槽位抽取：fromAssets、targetAsset、amountPolicy、accountId。
3. 业务查询：小额资产列表、可兑换目标、报价、风险。
4. 模板填充：选择 `asset_action` 模板。
5. DSL 校验：schema、路由、风控、文案。
6. 客户端渲染。

准确率治理：

- 用规则和模型混合：高频强规则，长尾用 LLM/NLU。
- Intent 置信度低时追问，不直接执行。
- 金额、币种、方向必须二次确认。
- 用线上样本构建 eval set，指标包括 intent accuracy、slot F1、unsafe action rate、fallback rate。
- 对 DSL 做离线回放和 golden 截图测试。

#### 面试话术

> 智能卡片 DSL 我不会设计成让模型直接生成代码，而是声明式、白名单、可校验、可版本化。自然语言到卡片我会拆成 Intent/Slots、业务查询、DSL 模板填充三步。这样模型负责理解和组织，业务系统负责事实和规则，客户端负责校验和渲染。准确率上我会用规则加模型混合，低置信度追问，涉及金额和方向必须用户确认，并用 intent accuracy、slot F1、fallback rate、unsafe action rate 做长期评估。

### 5. 资产交易场景端侧意图识别与业务路由

#### 详细答案

小额兑换指令可以这样设计：

```text
Input: "帮我把小额 USDT 换成 BTC"

端侧：
  - 轻量意图分类：asset_convert / dust_convert
  - 槽位预抽取：USDT, BTC, 小额
  - 页面上下文补齐：当前账户、资产页、法币偏好
  - 安全策略：是否登录、是否可交易、是否需要 2FA

服务端/Agent：
  - 查询可兑换资产
  - 查询报价
  - 风控检查
  - 返回确认卡片

端侧：
  - 展示金额、汇率、费用、滑点、报价有效期
  - 用户确认
  - 调用正式交易接口
```

是否使用 On-Device LLM：

- 如果只是高频意图和槽位，端侧小模型或规则模型足够，成本低、延迟低、隐私好。
- 如果是复杂多轮、多资产、多条件表达，可以端云协同：端侧做隐私过滤和粗分类，云端 LLM 做复杂解析。
- 端侧 LLM 不应直接决定交易，只能给候选 intent/slots/plan。

#### 面试话术

> 资产交易里的自然语言指令我会拆成理解、准备、确认、提交四段。端侧可以做轻量意图识别和槽位抽取，比如识别 dust_convert、USDT、BTC，但报价、额度、风控和提交必须走服务端权威链路。On-Device LLM 可以用来降低延迟和保护隐私，但它输出的只是候选意图和参数，不能绕过确认页和交易风控。尤其是金额、币种方向、手续费和报价有效期必须明确展示给用户确认。

## 第二维度：跨端与架构设计

### 6. Flutter 与原生状态同步，故事播放强交互场景

#### 详细答案

故事播放场景的难点是状态变化频繁，而且播放器可能在原生层，UI 可能在 Flutter 层。状态同步要避免“双主状态”。

我会定义一个 Playback State Machine：

```text
Idle
  -> Preparing
  -> Playing
  -> Paused
  -> Buffering
  -> Completed
  -> Error
```

状态源原则：

- 播放器原生 SDK 是播放事实源，负责 position、duration、buffer、playbackState。
- Flutter 是 UI 展示和用户意图源，发 play/pause/seek/next 等 command。
- 中间用 PlaybackBridge 做协议转换和去抖。

通信协议：

- Flutter -> Native：Command，带 requestId。
- Native -> Flutter：Event，带 sequenceId、timestamp、state。
- Flutter 对事件做幂等处理，丢弃旧 sequence。
- 高频进度事件降频，比如 250ms/500ms 一次，拖动时暂停自动刷新。
- 关键状态必须 ack，比如 seek、switch story、play error。

一致性策略：

- 乐观 UI 只用于低风险操作，比如按钮 loading。
- 播放状态以 native event 为准。
- Flutter 页面销毁时解绑监听。
- 后台/前台切换时主动拉一次 snapshot。
- 断链恢复时用 `getPlaybackSnapshot()` 补齐。

#### 面试话术

> 播放场景我会避免 Flutter 和原生各维护一份状态。播放器原生 SDK 是事实源，Flutter 只表达用户意图和 UI。桥接层里我会把 Flutter 到 Native 定义成 Command，把 Native 到 Flutter 定义成 Event，并给事件加 sequenceId 和 timestamp，Flutter 侧做幂等和旧事件丢弃。进度这类高频事件要降频，seek、切歌、错误这些关键事件要有 ack。页面恢复或前后台切换时再主动拉一次 snapshot，保证状态最终一致。

### 7. Dart 层响应式布局与多端适配

#### 详细答案

我不会单纯按屏幕比例缩放所有尺寸。比例缩放容易导致字体、间距、点击区域和信息密度失控。Flutter 更适合基于 constraints 做响应式布局。

常用策略：

- 用 `LayoutBuilder` 获取父级 constraints。
- 用 breakpoints 划分 compact、medium、expanded。
- 用 `MediaQuery` 获取 textScale、padding、viewInsets、orientation。
- 用 Sliver 做复杂滚动布局。
- 用 `AspectRatio`、`FractionallySizedBox`、`Flexible`、`Expanded` 管理约束。
- 对卡片/列表定义最小宽度、最大宽度和栅格列数。
- 字体遵守系统缩放，但关键布局要做溢出保护。

类似 ConstraintLayout 的思路可以在 Flutter 里通过组合布局实现：

- 简单场景用 Row/Column/Flex。
- 依赖父约束用 LayoutBuilder。
- 复杂相对定位用 Stack/Positioned，但要谨慎。
- 高复杂布局可以自定义 RenderObject 或使用 Flow/CustomMultiChildLayout。

#### 面试话术

> 我在 Dart 层做适配不会简单把所有 dp 按比例缩放，而是以 constraints 为核心。Flutter 的布局模型本身就是约束向下、尺寸向上，所以我会用 LayoutBuilder、MediaQuery、Flex、Sliver 和 breakpoint 来做响应式。复杂页面按 compact、medium、expanded 定义不同布局策略，列表和卡片控制 min/max width 和列数。只有图表或视觉稿强绑定比例的局部区域才做比例缩放，文本和点击区域不能盲目缩。

### 8. 组件依赖冲突、路由通信与 Flutter 模块引入

#### 详细答案

组件化里我会把依赖治理分三层：

| 层 | 职责 |
| --- | --- |
| API 模块 | 只放接口、路由声明、DTO，不依赖实现 |
| Impl 模块 | 业务实现，可替换 |
| Shell/App | 组装依赖、路由注册、环境配置 |

Flutter 模块引入后要解决：

- 原生和 Flutter 的路由协议统一。
- Flutter module 的构建产物管理。
- 插件依赖和宿主依赖冲突。
- 多环境配置一致。
- CI 缓存和产物版本。
- FlutterEngine 生命周期和多实例。

路由通信：

- 统一 route schema，例如 `app://asset/detail?id=12345`。
- 原生路由中心决定页面归属。
- Flutter 侧只发送 route request，不直接假设原生页面类。
- 结果回传用 requestId，不依赖内存 callback。
- Deep Link 先进入宿主，再分发到 Flutter。

编译流程调整：

- 开发期可源码依赖，方便调试。
- CI/发版期可预编译 AAR/XCFramework，提升宿主构建稳定性。
- 锁定 Flutter SDK、Dart、AGP、Kotlin、CocoaPods 版本。
- 对 pubspec.lock、Podfile.lock、Gradle version catalog 做版本基线。

#### 面试话术

> 组件化最怕实现互相依赖和路由互相知道。我会把组件拆成 API、Impl 和 Shell 三层，API 只暴露接口、DTO 和路由声明，Impl 做实现，Shell 负责装配。引入 Flutter 后，原生和 Flutter 都不直接跳具体页面类，而是走统一 route schema，由宿主路由中心判断页面归属。构建上开发期可以源码依赖，发版期更倾向预编译 AAR/XCFramework，并锁定 Flutter、AGP、Kotlin、Pods 的版本基线。

## 第三维度：性能优化与底层攻坚

### 9. 万级资产列表：分片加载与懒加载动画

#### 面试官想确认

- 你是否真的优化过大列表，而不是只用了 `ListView.builder`。
- 首屏 50% 是怎么测出来的。
- 数据、渲染、图片、动画、状态更新是否分层优化。

#### 详细答案

万级资产列表不能只靠 `ListView.builder`。它能懒构建可见 item，但数据处理、排序过滤、状态更新、图片加载、动画和缓存仍然可能卡住。

我会把列表链路拆成：

```text
Network / DB
  -> Parse
  -> Normalize
  -> Sort / Filter / Group
  -> Diff
  -> ViewModel Slice
  -> Build visible items
  -> Image / Icon / Price update
  -> Animation
```

分片加载设计：

- 首屏优先：只准备首屏 + 预加载窗口的数据，比如 30-80 条。
- 后台分片：其余数据按 chunk 处理，例如每 100/200 条一批。
- 排序过滤放 isolate 或原生层，避免 UI isolate 长任务。
- 每批处理后通过 diff 更新列表，不全量 setState。
- 对实时价格更新做合并和节流，例如 300ms/500ms 批量刷新。
- item 使用稳定 key，避免状态错乱。
- 头像、币种图标、涨跌动画按可见性懒加载。

预加载策略：

| 策略 | 用途 |
| --- | --- |
| 基于滑动距离 | 接近底部或当前窗口边界时加载下一片 |
| 基于速度 | 快速 fling 时减少动画和图片优先级 |
| 基于优先级队列 | 可见区最高，预取区其次，离屏最低 |
| 基于业务权重 | 用户持仓资产、搜索结果、热门币种优先 |

懒加载动画：

- 首屏不做复杂入场动画，避免影响可交互时间。
- item 首次进入可见区再触发轻量动画。
- 快速滑动时禁用或降级动画。
- 价格闪烁、涨跌颜色变化做批量合并。
- 用 `RepaintBoundary` 隔离高频变化区域，但控制数量。
- 动画控制器随 item 生命周期释放。

测量首屏提升 50% 时要说清楚基准线：

- 基准：优化前从进入资产页到首屏可交互的 P50/P95。
- 指标：TTI、first useful paint、首屏 Skeleton 消失时间、首批数据展示时间。
- 工具：Flutter DevTools Timeline、业务埋点、Android Perfetto、iOS Instruments。
- 数据口径：同一设备档位、同一网络/缓存条件、同一数据量。

示例口径：

> 优化前万级资产全量 parse + sort + build view model 在主 isolate 做，P50 首屏 1200ms，P95 2200ms。优化后首屏只处理前 60 条，其余分片在 isolate 处理，价格更新批量 diff，P50 降到 600ms 左右，P95 降到 1200ms 左右，所以说首屏体验提升约 50%。

#### 面试话术

> 万级列表我会先拆链路，不会只说用了 ListView.builder。builder 解决的是可见 item 懒构建，但全量解析、排序、过滤、价格更新和动画仍然会卡 UI。我的方案是首屏优先，只准备首屏和一个预取窗口；其余数据按 chunk 在 isolate 或后台任务处理；每批结果用 diff 合并到 ViewModel，不全量刷新。预加载结合滑动距离、速度和业务优先级，可见区最高优先级；动画只在 item 进入可见区触发，快速滑动时降级。50% 的提升必须有基准线，比如首屏可交互 P50/P95 从多少降到多少。

#### 追问加分

- 不要把 `cacheExtent` 调很大当作优化，它会增加构建和内存压力。
- 价格流要按可见性订阅，离屏 item 不应高频 rebuild。
- 搜索、排序、分组要做 debounce 和增量 diff。
- Skeleton 只能改善感知，不能掩盖主线程阻塞。

### 10. Flutter 混合开发中特殊内存泄漏

#### 详细答案

除了 Android Handler、静态引用、匿名内部类，Flutter 混合栈还有一些特殊泄漏：

| 场景 | 泄漏原因 | 修复 |
| --- | --- | --- |
| EventChannel | 原生 stream handler 未在 cancel 解绑 | onCancel 清理 listener |
| MethodChannel | plugin 持有 Activity/Context | 使用 applicationContext，detach 时置空 |
| PlatformView | WebView/MapView 未 destroy | dispose 时释放 native view |
| Texture | SurfaceTexture/TextureEntry 未 release | Dart dispose + 原生 release 双端兜底 |
| FlutterEngine | cached engine 长期持有页面资源 | 页面级资源不要挂 engine，全局 engine 要有清理策略 |
| Isolate | ReceivePort/SendPort 未 close | cancel 任务并 close port |
| Stream/Timer | Dart 订阅未取消 | dispose/autoDispose |
| BuildContext | 被单例、闭包、异步回调持有 | 不跨生命周期持有 context |
| ImageCache | 大图缓存无上限 | 调整 cache、按尺寸解码 |
| FFI/native handle | C++ 对象未释放 | Finalizer + 显式 dispose |

排查工具：

- Flutter DevTools Memory：Dart heap、snapshot diff、retaining path。
- Android Studio Profiler：Java/Kotlin heap、native memory。
- LeakCanary：原生 Activity/Fragment/View 泄漏。
- Xcode Instruments：Leaks、Allocations。
- 自定义生命周期日志：engine、plugin、platform view、texture。

#### 面试话术

> Flutter 混合栈的泄漏很多发生在边界层。比如 EventChannel cancel 没解绑、Plugin 持有 Activity、PlatformView 里的 WebView/MapView 没 destroy、TextureEntry 没 release、cached FlutterEngine 持有页面对象、Isolate 的 ReceivePort 没 close。我的排查会先用 DevTools 看 Dart heap，如果 Dart heap 不涨但 RSS 涨，就转到 Android Profiler 或 Instruments 查 native 和平台视图。修复原则是资源归属清晰，Dart dispose 和原生 detach/destroy 都要覆盖。

### 11. 启动速度优化与任务依赖拓扑

#### 面试官想确认

- 启动优化是不是只做懒加载。
- 是否有启动任务编排、依赖图、并行化和指标。
- 是否理解 Android 构建期优化与运行时启动优化的区别。

#### 详细答案

启动优化先定义口径：

- 冷启动：进程不存在到首帧/可交互。
- 温启动：进程存在但 Activity 重建。
- 热启动：回到前台。
- 指标：TTID、TTFD、首帧、首屏数据、可交互时间。

启动任务分类：

| 类型 | 示例 | 策略 |
| --- | --- | --- |
| 首帧前必须 | crash、基础配置、路由、关键依赖 | 串行最小化 |
| 首屏必须 | 用户态、首页必要数据、AB 实验 | 并行 + 超时降级 |
| 首屏后可做 | 埋点、预加载、非关键 SDK | idle 或后台 |
| 用户触发才做 | 大模型、地图、支付 SDK | 懒加载 |

依赖拓扑：

```text
Crash Init
  -> Config Init
  -> Login State
  -> Route Decide
  -> First Screen

AB Test
  -> Feature Flags
  -> First Screen Variants

Network Stack
  -> User Profile
  -> Asset Snapshot
```

实现方式：

- 每个启动任务声明 id、依赖、线程、超时、是否阻塞首帧。
- 构建 DAG，拓扑排序。
- 没依赖的任务并行执行。
- 阻塞任务设置超时和默认值。
- 启动阶段禁止任意 SDK 自启动。
- 用 trace 标记每个任务耗时。

Android 可用 Jetpack App Startup 管理初始化依赖；但大型项目通常会在它之上再封装自己的启动编排和 trace。AGP Transform API 旧方案已逐步被替代，现代 AGP 更推荐 Instrumentation API、ASM 或 Gradle task/variant API 做字节码插桩和构建治理。要区分：

- 运行时启动优化：减少首帧前任务、并行化、懒加载、预热。
- 构建期优化：减少编译耗时、缓存、模块化、R8、资源处理。
- 插桩统计：通过 Gradle/AGP 在构建期插入 trace 或统计代码，帮助定位运行时启动耗时。

#### 面试话术

> 启动优化我会先定义口径，是冷启动首帧、首屏可见还是可交互。然后把任务分成首帧前必须、首屏必须、首屏后可做和用户触发才做。每个任务声明依赖、线程、超时和是否阻塞首帧，构建 DAG 做拓扑排序，无依赖任务并行，有风险任务超时降级。Android 可以用 App Startup 管理初始化依赖，大工程会再封装统一启动编排和 trace。Gradle/AGP 相关更多是构建治理或插桩统计，不应该和运行时启动优化混为一谈。

#### 数据话术

> 35% 的启动优化我会用同一设备档位和同一启动场景对比。比如冷启动 TTI 优化前 P50 1800ms、P95 3000ms，优化后 P50 1170ms、P95 2100ms。具体收益来自：首帧前任务减少、非关键 SDK 后置、网络并行、FlutterEngine 预热或延迟、启动 trace 定位慢任务。

## 第四维度：工程化与业务安全

### 12. CLI 跨平台构建工具链

#### 详细答案

CLI 可以用 Node.js、Dart、Python 或 Go。选型取决于团队生态：

- Node.js：前端/跨端团队熟悉，包生态强。
- Dart：Flutter 团队一致性好，可以复用 pub 生态。
- Go：单文件分发、性能好，适合基础设施。

工具链核心不是语言，而是配置一致性：

```text
build.yaml
  -> env: dev/staging/prod
  -> platforms: android/ios/flutter
  -> version: appVersion/buildNumber
  -> signing: key alias / profile
  -> featureFlags
  -> dartDefines
  -> native config
  -> ci steps
```

能力清单：

- 多环境配置生成：Android `BuildConfig`、iOS xcconfig、Flutter `--dart-define`。
- 版本号和构建号统一。
- 产物命名、渠道包、符号文件收集。
- Flutter SDK、Xcode、CocoaPods、Gradle 版本检查。
- CI 参数校验，防止 prod 包使用 dev 配置。
- 构建缓存和增量构建。
- 上传 mapping、dSYM、Flutter symbols、native symbols。
- 生成构建报告：耗时、包体积、依赖变更、commit、产物 hash。

#### 面试话术

> CLI 工具链我更看重配置源统一，而不是它用 Node 还是 Dart 写。我的设计会有一个 build.yaml 或类似配置作为单一事实源，然后生成 Android BuildConfig、iOS xcconfig 和 Flutter dart-define，统一版本号、渠道、签名、环境、feature flag 和符号上传。CI 里会做环境校验，防止生产包混入测试配置，并输出构建报告，包括耗时、包体积、依赖变更、commit 和产物 hash。

### 13. APM 原始数据转 AI 可理解上下文

#### 详细答案

APM 数据不能直接全量丢给 LLM。要先结构化、聚合、脱敏和摘要。

处理链路：

```text
TraceId / Crash Log / ANR / Network Error
  -> Parse
  -> Symbolicate / Deobfuscate
  -> Normalize
  -> Aggregate
  -> Correlate
  -> Context Pack
  -> AI Diagnosis
  -> Human Verify / Ticket
```

Context Pack 包含：

- 基本信息：appVersion、device、OS、ABI、network、user segment。
- 事件链：页面路径、点击、接口、错误、耗时。
- Crash 栈：符号化后的关键帧，过滤无意义框架栈。
- 相关变更：最近 release、commit、配置开关、灰度策略。
- 统计信息：影响用户数、发生率、P95 耗时、设备分布。
- 已知知识：历史相似问题、解决方案、Owner。

脱敏：

- userId hash。
- 金额、地址、手机号、邮箱、token 不进入模型。
- 资金类日志只传错误码、链路状态和脱敏 id。

AI 输出也要结构化：

```json
{
  "summary": "asset list crash on Android 13 after v8.2.1",
  "suspectedRootCauses": [],
  "evidence": [],
  "nextChecks": [],
  "risk": "high",
  "confidence": 0.72
}
```

#### 面试话术

> APM 原始数据我不会直接塞给 AI，而是先做符号化、反混淆、聚合、脱敏和摘要，生成 context pack。里面包括版本、设备、页面路径、接口链路、关键堆栈、影响面、最近变更和历史相似问题。AI 的输出也必须结构化，比如疑似根因、证据、下一步检查、风险和置信度。资金和隐私字段只传脱敏 id、错误码和状态，不把金额、地址、token 这类敏感信息交给模型。

### 14. 资金安全：AI 触发交易指令的安全校验中间层

#### 面试官想确认

- 你是否理解交易/钱包业务的红线。
- AI 在资金场景里能做什么，不能做什么。
- 风控、确认、幂等、审计、回滚是否完整。

#### 详细答案

资金场景我会把 AI 定位为“理解和辅助层”，不是“决策和执行层”。安全中间层可以叫 AI Action Guard。

```text
AI Plan
  -> Intent Classification
  -> Risk Level
  -> Permission Check
  -> Parameter Validation
  -> Business Rule Check
  -> Quote / Preview
  -> User Confirmation
  -> 2FA / MPC / Risk Engine
  -> Idempotent Submit
  -> Audit
```

风险分级：

| 风险 | 示例 | 策略 |
| --- | --- | --- |
| Low | 查询余额、解释术语、展示教程 | 可自动执行，脱敏展示 |
| Medium | 获取报价、模拟兑换、生成草稿 | 可自动准备，不能提交 |
| High | 划转、交易、授权、地址修改 | 必须用户确认 + 风控 |
| Critical | 大额转账、提币、MPC 签名 | 多因子验证 + 服务端策略 + 人工/延时风控 |

关键原则：

- AI 输出不能作为交易事实，只能作为候选参数。
- 交易参数以服务端报价和规则为准。
- 用户确认页必须展示币种、方向、数量、手续费、滑点、目标地址、风险提示。
- 提交使用 idempotency key，防止重复执行。
- 交易前后都写审计日志。
- 高风险场景支持撤销窗口、延迟到账或人工复核，按业务规则决定。
- AI 调用工具必须受权限系统和风控系统约束。
- 任何模型不确定、低置信度、字段冲突都降级为人工确认或普通流程。

#### 面试话术

> 资金场景里 AI 不能成为交易决策和执行主体。我的设计会加 AI Action Guard，把 AI plan 先做意图分类、风险分级、权限校验、参数校验、业务规则校验，再生成报价或预览。查询类能力可以自动执行，报价类可以自动准备，但划转、交易、授权、提币、MPC 签名必须用户确认，并经过 2FA、风控和服务端权威校验。AI 输出只是候选参数，最终金额、费率、地址和订单状态都以服务端返回为准，全链路要有幂等和审计。

## Owner 意识追问：线上资产展示异常排查路径

#### 回答结构

1. 先止血：确认影响面，必要时降级或回滚。
2. 再定位：端、服务端、行情、缓存、配置、灰度。
3. 再修复：短期修复和长期治理分开。
4. 再复盘：监控、告警、测试、流程防复发。

#### 面试话术

> 如果线上资产展示异常，我会先判断影响面和风险等级，比如是否影响真实资产、是否只是展示层、是否涉及交易决策。高风险先止血，关闭相关开关、回滚版本或降级到服务端权威页面。定位上我会沿着用户、版本、设备、页面、接口、缓存、行情源、汇率、灰度配置查链路，并用 TraceId 串起端侧日志和服务端日志。修复后不只关单，还要补监控和防复发，比如金额字段 contract test、缓存一致性校验、异常兜底和发布前回放测试。

## 量化数据追问模板

### “50% 提升怎么测？”

回答模板：

> 我当时把指标定义为 X，基准线是优化前同设备、同数据量、同网络条件下的 P50/P95。优化前是 A，优化后是 B，所以提升约为 `(A - B) / A`。数据来源包括端侧埋点、DevTools/Perfetto trace 和灰度对比。为了避免幸存者偏差，我没有只看单次本地测试，而是看多次采样和线上分桶。

### “70% 或 80+ 怎么证明？”

回答模板：

> 这类数字我会拆成统计口径。比如 80+ 内存泄漏点，是按 leak ticket 或修复 PR 统计，包含 Dart 订阅、Controller、Plugin、PlatformView、Texture 和原生 Activity 泄漏几类。每类都有复现路径、检测工具、修复方式和回归验证，不是泛泛地说优化了很多。

## 最后 30 秒总括

> 我的简历亮点其实有两条线：一条是 AI-Native，把 MCP/Skill/Agent 接入移动业务，但我会用 schema、权限、上下文、确认、风控和审计把它管住；另一条是资深客户端基本功，能在万级列表、混合栈、启动和内存问题里拿出 trace、指标和工程治理。尤其资产和钱包场景，我的原则是 AI 可以提升效率和体验，但不能绕过用户确认、服务端规则和资金安全边界。

## 参考资料

- [Model Context Protocol architecture](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP server concepts](https://modelcontextprotocol.io/docs/learn/server-concepts)
- [MCP transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)
- [MCP elicitation](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation)
- [Flutter long lists](https://docs.flutter.dev/cookbook/lists/long-lists)
- [Flutter isolates](https://docs.flutter.dev/perf/isolates)
- [Flutter platform channels](https://docs.flutter.dev/platform-integration/platform-channels)
- [Flutter DevTools Memory view](https://docs.flutter.dev/tools/devtools/memory)
- [Android App Startup](https://developer.android.com/topic/libraries/app-startup)
- [Android app startup time](https://developer.android.com/topic/performance/vitals/launch-time)
- [Android Gradle Plugin instrumentation](https://developer.android.com/build/extend-agp)

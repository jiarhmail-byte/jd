# Flutter 专家级架构与 AI 端侧面试题

更新时间：2026-05-12

适用岗位：Flutter 高级/专家、跨端架构、Android/Flutter 混合开发、AI 端侧落地。

## 答题总原则

高级面试不要只背概念。每道题建议按这个结构回答：

1. 先给判断：我会如何看这个问题，优先关注什么。
2. 再讲机制：底层链路、线程、生命周期、边界。
3. 然后讲定位或方案：工具、指标、步骤、取舍。
4. 最后落项目：我做过或我会如何设计，结果如何衡量。

一个比较稳的开场句：

> 这类问题我一般不会先猜原因，而是先把它归类到 UI 线程、Raster/GPU 线程、平台线程、IO 或业务架构问题，再用工具把慢帧、内存、Crash 或通道耗时量化出来。Flutter 的优势是链路相对清晰，但混合栈和端侧 AI 会把平台线程、原生资源和模型资源都拉进来，所以工程治理要提前设计。

## 板块一：Flutter 深度与架构设计

### 1. Flutter 渲染机制与卡顿优化

#### 考察点

- Widget、Element、RenderObject 三棵树的关系。
- Flutter 从状态变化到 GPU 出图的帧管线。
- UI 线程、Raster 线程、Platform 线程的分工。
- Skia 与 Impeller 的差异。
- DevTools、Performance Overlay、Timeline、Perfetto/Systrace 的定位方法。

#### 详细答案

Flutter 的 UI 不是直接操作原生 View，而是由 Flutter Framework 生成渲染描述，再交给 Flutter Engine 通过 Skia 或 Impeller 绘制。

三角关系可以这样理解：

| 层 | 作用 | 生命周期 | 面试关键词 |
| --- | --- | --- | --- |
| Widget | 不可变的 UI 配置描述 | 频繁创建、可丢弃 | 声明式、immutable、配置 |
| Element | Widget 在树中某个位置的实例 | 跨帧复用 | BuildContext、diff、挂载点 |
| RenderObject | 负责布局、绘制、命中测试和语义 | 相对稳定 | layout、paint、hitTest、semantics |

当状态变化时，Flutter 不是直接修改屏幕，而是标记脏节点。下一帧 VSync 到来后，大致经过：

1. Animation/Ticker 推进动画。
2. Build 阶段根据新状态生成 Widget，更新 Element。
3. Layout 阶段父节点向子节点传 constraints，子节点向父节点回 size。
4. Paint 阶段生成绘制指令。
5. Compositing 阶段生成 Layer Tree。
6. Raster 线程把 Layer Tree 光栅化，并交给 GPU 显示。

定位卡顿时，第一步是区分 UI 线程慢还是 Raster 线程慢。DevTools Performance 里每一帧有 UI 和 Raster 两条柱：

- UI 慢：通常是 build/layout/paint 太重、同步计算、JSON 解析、大列表一次性构建、状态管理粒度太粗。
- Raster 慢：通常是 saveLayer、复杂裁剪、阴影、透明度叠加、大图解码或上传、Shader/管线问题、PlatformView 混合合成。
- Platform 线程慢：常见于插件、Platform Channel、PlatformView、原生 SDK 回调阻塞。

Skia 和 Impeller 的区别可以这样答：

- Skia 是成熟的 2D 图形库，Flutter 早期主要依赖 Skia。
- Impeller 是 Flutter 新渲染运行时，目标是更可预测的性能。它会在构建或引擎阶段预处理更小、更稳定的 shader/pipeline，减少运行时首次 shader 编译导致的 jank。
- 截至 Flutter 3.27 之后，官方文档说明 Impeller 在 iOS 和 Android API 29+ 默认启用。它能缓解 shader jank，但不能替代业务层优化。比如 build 太重、图片太大、PlatformView 复杂，换引擎也不会自动变好。

我的排查路径一般是：

1. 用 profile/release 模式复现，避免 debug 模式误判。
2. 打开 DevTools Performance，观察 janky frame 是 UI 还是 Raster。
3. 开启 Track Widget Builds、Track Layouts、Track Paints，缩小到具体 Widget 或 RenderObject。
4. 如果 UI 慢，看 rebuild 范围、同步任务、状态更新粒度、列表构建方式。
5. 如果 Raster 慢，看 saveLayer、Opacity、Clip、Shader、图片、RepaintBoundary、PlatformView。
6. 对混合栈问题，用 Android Perfetto/Systrace 或 iOS Instruments 看主线程、RenderThread、GPU、插件回调。
7. 用 `dart:developer` 的 Timeline 标记业务阶段，把“猜测”变成 trace。
8. 修复后保留对比数据，比如平均帧耗时、P95 帧耗时、掉帧率、内存峰值。

常见优化动作：

- 使用 `const`、拆分 Widget、`Selector`/`Consumer`/细粒度状态订阅，减少无效 rebuild。
- 大列表使用 `ListView.builder`、分页、预取、item 高度缓存，避免一次性构建。
- 避免复杂 intrinsic layout，尤其是大列表里套 `IntrinsicHeight`、`IntrinsicWidth`。
- 合理使用 `RepaintBoundary`，隔离频繁重绘区域，但不要滥用导致 raster cache 压力。
- 减少 `saveLayer`，谨慎使用大范围 `Opacity`、`Clip.antiAliasWithSaveLayer`、模糊、阴影。
- 图片按展示尺寸解码，做好内存缓存、磁盘缓存和预加载。
- CPU 密集任务放到 Isolate 或原生线程。
- PlatformView 场景避免在动画过程中频繁混合合成，可用占位截图或降低动画复杂度。

#### 面试话术

> 我理解 Flutter 渲染链路时会把 Widget、Element、RenderObject 分开看。Widget 是不可变配置，Element 是跨帧复用的挂载实例，RenderObject 负责真正的 layout、paint、hitTest。卡顿定位时我不会直接说“Widget 太多”，而是先看 DevTools 的 UI/Raster 帧图。如果 UI 线程超时，我重点查 build、layout、同步计算和状态粒度；如果 Raster 超时，我查 saveLayer、clip、opacity、大图、shader、PlatformView 合成。Impeller 的价值是让渲染更可预测，减少运行时 shader 编译类 jank，但业务层的 rebuild、图片和平台视图问题仍然要靠工程优化解决。

#### 追问加分

- 120Hz 设备下单帧预算约 8.3ms，60Hz 是 16.7ms，不能只按 16ms 设计。
- UI 线程生成 Layer Tree，Raster 线程执行图形库相关工作。
- `RepaintBoundary` 不是越多越好，它会增加 layer 和缓存成本。
- 首屏优化要把启动、Dart isolate 初始化、引擎预热、首帧绘制分开看。

#### 避坑

- 不要说 Flutter 只有一个线程。Dart UI 代码主要在 UI isolate，但引擎还有 Raster、IO、Platform 等线程。
- 不要把 Impeller 说成万能性能优化。
- 不要只说“用 const 优化”，专家面试会继续追问 trace 和指标。

### 2. 状态管理选型与架构

#### 考察点

- Bloc、Provider、GetX、Riverpod 的适用边界。
- 大型 Flutter 工程如何分层。
- 如何保证高内聚、低耦合、可测试、可替换。
- 如何处理全局状态、局部状态、异步状态和副作用。

#### 详细答案

我选状态管理不会只看“哪个框架流行”，而是看几个维度：

| 维度 | 关注点 |
| --- | --- |
| 团队规模 | 新人是否容易遵守约定，代码审查是否容易发现问题 |
| 业务复杂度 | 状态是否跨页面、跨模块、跨生命周期 |
| 可测试性 | 能否脱离 Widget 测业务逻辑 |
| 副作用管理 | 网络、缓存、埋点、导航、弹窗是否有清晰边界 |
| 类型安全 | 状态、事件、依赖是否容易被编译器约束 |
| 性能 | 是否支持细粒度 rebuild |
| 工程治理 | 模块化、依赖注入、代码生成、可观测性 |

常见方案取舍：

| 方案 | 优点 | 风险 | 适合场景 |
| --- | --- | --- | --- |
| Provider | 官方生态常见、简单、适合依赖注入和局部状态 | 复杂异步和依赖关系容易散 | 中小项目、轻状态、DI |
| Riverpod | 不依赖 BuildContext、依赖声明清晰、支持 autoDispose、异步状态表达好 | 需要团队理解 provider 图和生成式写法 | 中大型项目、复杂依赖、可测试架构 |
| Bloc | 事件到状态单向流、约束强、测试友好、团队协作稳定 | 模板代码较多，简单页面显得重 | 金融、电商、复杂业务流、大团队 |
| GetX | 上手快，路由、状态、DI 一体化 | 全局隐式依赖多，长期可维护性和边界容易失控 | 小团队、内部工具、快速交付 |

大型项目里，我倾向于 Riverpod 或 Bloc 作为主状态方案。选择 Bloc 时，我会强调业务流显式化；选择 Riverpod 时，我会强调依赖图、异步状态和模块组合能力。Provider 可以作为依赖注入或轻状态补充。GetX 我会谨慎使用，尤其避免把路由、全局状态、业务逻辑全部揉在 Controller 里。

架构上我通常采用 feature-first 加分层：

```text
features/
  order/
    presentation/
      order_page.dart
      order_view_model.dart 或 order_bloc.dart
      widgets/
    domain/
      order_entity.dart
      submit_order_use_case.dart
    data/
      order_repository.dart
      order_api.dart
      order_dao.dart
      dto/
core/
  network/
  storage/
  analytics/
  routing/
  design_system/
```

核心原则：

- UI 层只表达界面和用户事件，不直接访问 API。
- ViewModel/Bloc 负责把业务数据转成 UI State。
- Repository 是数据源的单一事实来源，处理缓存、重试、合并、错误映射。
- Service/API/DAO 只做外部系统访问，不持有复杂状态。
- Domain/UseCase 只在业务复杂、跨多个 Repository 或复用度高时引入。
- 状态尽量 immutable，UI 是 state 的函数。
- 副作用要收口，比如导航、toast、埋点、权限请求不能散落在任意 Widget。

状态分类也要讲清楚：

- Ephemeral state：页面内临时 UI 状态，如 tab、输入框、展开收起，可用 `StatefulWidget` 或局部 provider。
- Feature state：某个业务页面的加载、成功、失败、空状态，交给 ViewModel/Bloc。
- App state：登录态、配置、用户资料、购物车、全局缓存，放 Repository 或全局 provider。
- Derived state：由已有状态计算出来，不要重复存储，避免一致性问题。

#### 面试话术

> 在大型 Flutter 项目里，我会先区分状态的生命周期和业务归属，而不是先选框架。页面局部状态可以很轻，跨页面和跨模块的业务状态必须有单一事实来源。Bloc 的优势是事件和状态显式，适合复杂业务流和大团队；Riverpod 的优势是依赖图清晰、不绑定 BuildContext、异步和 autoDispose 体验好。我的架构习惯是 feature-first，再按 presentation、domain、data 分层，UI 不直接访问 API，Repository 负责数据一致性，ViewModel 或 Bloc 只暴露 UI 所需状态和命令。

#### 追问加分

- 状态管理不是架构本身，它只是架构里 UI 状态和依赖关系的承载方式。
- 不要让 Repository 互相依赖，复杂组合放到 ViewModel 或 UseCase。
- 导航属于副作用，复杂项目要有统一路由协议和权限拦截。
- 用 freezed/equatable/sealed class 表达不可变状态和错误类型，会让测试更稳。

#### 避坑

- 不要绝对说某方案最好。
- 不要把所有状态都塞全局。
- 不要在 Widget `build()` 里发请求、写缓存、打埋点。

### 3. Dart 并发与 Isolate

#### 考察点

- Dart 的单线程事件循环与 async/await。
- Isolate 与传统线程的差异。
- 内存隔离、消息传递、拷贝和转移。
- Flutter 中如何处理 CPU 密集任务。
- Isolate 与 Platform Channel、FFI 的边界。

#### 详细答案

Dart 的 async/await 解决的是异步等待，不等于并行计算。默认 Flutter 应用的 Dart 代码运行在 main isolate 上，如果在这个 isolate 里做大 JSON 解析、图片处理、加密、向量计算，就会阻塞 UI 事件循环，造成掉帧。

Isolate 是 Dart 的并发模型。它和传统共享内存线程不同：

- 每个 isolate 有自己的内存和事件循环。
- isolate 之间不能共享可变对象。
- 通信通过 `SendPort` 和 `ReceivePort` 消息传递。
- 可变对象通常会被拷贝。
- 不可变对象可能传引用。
- 大二进制数据可以用 `TransferableTypedData` 降低跨 isolate 传输成本。
- `Isolate.run` 和 Flutter 的 `compute` 适合短任务。
- 长期高频任务更适合维护 worker isolate 或 isolate pool。

任务选型：

| 场景 | 方案 |
| --- | --- |
| 一次性大 JSON 解析 | `Isolate.run` 或 `compute` |
| 图片压缩、音视频处理 | 长生命周期 isolate 或原生线程 |
| 大量向量距离计算 | isolate pool、FFI、SIMD/原生库 |
| 模型推理 | 原生 runtime 线程、FFI、平台 SDK，Dart 只调度 |
| 高频传感器流 | 原生侧聚合降频，再传 Dart |

设计高并发耗时任务时，我会注意：

1. 主 isolate 只做 UI 和调度。
2. 任务进入队列，设置优先级、取消、超时和背压。
3. 任务消息带 requestId，用 `Completer` 映射响应。
4. 大数据用文件路径、共享缓存 key、`TransferableTypedData` 或原生句柄，避免大对象频繁拷贝。
5. 任务结果只返回 UI 需要的数据，避免把原始中间结果传回主 isolate。
6. 对后台 isolate 的异常和退出做监控，必要时自动重建。
7. 在移动端评估功耗和热量，不盲目开很多 isolate。

限制也要讲：

- spawned isolate 不能操作 Widget，也不能直接使用 `dart:ui`。
- Flutter web 不支持真正多 isolate，`compute` 在 web 上会退化。
- 后台 isolate 可以注册后使用部分 platform channel，但不能接收所有原生侧主动推送。
- isolate 有创建成本，高频小任务不一定划算。

#### 面试话术

> Dart 的 async 不是多线程，它只是让事件循环不被等待型 IO 卡住。真正要利用多核，需要 Isolate。Isolate 的关键是内存隔离，没有共享可变状态，所以不会有传统锁和数据竞争问题，但代价是消息传递和拷贝成本。我的实践是：短任务用 `Isolate.run` 或 `compute`，长期高频任务维护 worker isolate；大二进制数据用 `TransferableTypedData` 或文件/原生句柄传递；UI isolate 只负责调度和渲染，模型推理、图片处理这类重任务尽量放原生 runtime 或后台 isolate。

#### 追问加分

- `async/await` 适合 IO 等待，不适合 CPU 密集计算。
- isolate pool 要考虑设备核心数，不是越多越好。
- `TransferableTypedData` 是移动所有权思路，适合大 byte buffer。
- AI 推理不要在 Dart 层写大量矩阵计算，应该交给 LiteRT、ExecuTorch、ONNX Runtime、Core ML、NNAPI、GPU/NPU delegate。

#### 避坑

- 不要说 Dart 完全单线程。准确说是每个 isolate 单线程事件循环，多个 isolate 可并行。
- 不要把耗时任务简单包一层 `Future`，CPU 任务仍然会阻塞 main isolate。

### 4. 路由与混合栈管理

#### 考察点

- 官方 add-to-app 与 FlutterBoost 的理解。
- 原生页面和 Flutter 页面之间的统一路由协议。
- 生命周期、返回栈、状态恢复、深链和结果回传。
- 多 engine、engine 预热、FlutterEngineGroup 的取舍。

#### 详细答案

混合栈的核心不是“怎么打开一个 Flutter 页面”，而是“谁拥有路由真相”。我倾向于让宿主 App 有一个统一 Route Coordinator，Flutter 和 Native 都通过同一套路由协议通信。

路由协议通常包括：

```text
routeName: /order/detail
params: { id: "123" }
presentation: push | modal | replace | tab
owner: native | flutter
result: typed result 或 callback id
restoreState: 是否需要恢复
authRequired: 是否需要登录
```

典型链路：

1. Native 页面点击入口。
2. Native Route Coordinator 判断登录、灰度、路由归属。
3. 如果是 Flutter 页面，选择 cached engine、new engine 或 engine group。
4. Native 容器打开 `FlutterActivity`/`FlutterFragment`/iOS `FlutterViewController`。
5. 初始路由和参数传给 Dart。
6. Flutter 内部用 Navigator 2.0 或封装后的 Router 管理子栈。
7. Flutter 需要打开 Native 页面时，通过统一 channel 发路由事件给宿主。
8. 返回时统一处理 back、result、生命周期和状态保存。

状态恢复要分层：

- 短期 UI 状态：Flutter 页面内 state restoration 或 ViewModel 缓存。
- 业务状态：Repository 持久化或内存缓存。
- 路由状态：宿主和 Flutter 都能序列化 route stack。
- 结果回传：不要只依赖内存 callback，跨进程恢复时要有 requestId 或业务状态兜底。

FlutterBoost 和官方 add-to-app 的取舍：

| 方案 | 优点 | 风险 |
| --- | --- | --- |
| 官方 add-to-app | 官方支持、可控、底层清晰、适合自建路由治理 | 路由和生命周期要自己封装 |
| FlutterBoost | 对混合导航封装多，上手快，适合已有大原生 App 渐进接入 Flutter 页面 | 引入额外框架约束，升级和定制要评估 |

多 engine 取舍：

- 单 cached engine：启动快、内存省、状态共享方便，但多 Flutter 页面并存和隔离较弱。
- 多 engine：页面隔离好，适合多实例，但内存更高。
- FlutterEngineGroup：多个 engine 共享部分资源，适合多实例场景降低成本。
- 预热 engine：能优化首开，但要控制启动时机和内存占用。

#### 面试话术

> 混合栈里我最关注的是统一路由真相，而不是单点跳转。我的做法是宿主维护 Route Coordinator，Flutter 和 Native 都走统一 route 协议，协议里包含 routeName、参数、展示方式、结果回传、登录要求和恢复策略。官方 add-to-app 给的是底层能力，适合自建治理；FlutterBoost 更偏混合导航框架，能加速接入，但要评估升级和定制成本。生命周期上，我会把页面状态、业务状态和路由状态拆开，避免 Flutter 页面返回或进程恢复后状态丢失。

#### 追问加分

- Android 返回键、手势返回、iOS interactive pop 都要统一到路由层。
- Deep Link 应该先进入宿主路由，再分发到 Flutter 或 Native。
- 插件如果假设存在 Activity，在 add-to-app 多容器场景可能出问题。

#### 避坑

- 不要让 Flutter 和 Native 各维护一套路由且互相不知道。
- 不要只依赖内存 callback 做结果回传。

### 5. 内存泄漏排查

#### 考察点

- Dart GC 下为什么仍然会泄漏。
- 常见泄漏场景。
- DevTools Memory 的使用。
- Dart 堆、Native 内存、图片缓存、PlatformView 的区别。

#### 详细答案

Dart 有 GC，但 GC 只能回收不可达对象。如果对象仍被全局变量、静态缓存、长生命周期对象、闭包、订阅或原生资源引用，它就不会被回收。

常见泄漏场景：

- `StreamSubscription` 没有 cancel。
- `Timer`、`AnimationController`、`ScrollController`、`TextEditingController`、`FocusNode`、`TabController` 没有 dispose。
- `ChangeNotifier`、`ValueNotifier`、事件总线 listener 没有移除。
- 闭包捕获 `BuildContext`、State、巨大对象，并被长生命周期对象持有。
- `BuildContext` 存到字段或单例里。
- `MethodChannel`、EventChannel、原生 SDK callback 没有解绑。
- static Map/List 做缓存没有上限。
- 图片缓存过大，未按展示尺寸解码。
- PlatformView、WebView、MapView 生命周期没有释放。
- isolate、ReceivePort、native handle 没有关闭。

排查路径：

1. 用 DevTools Memory 观察 heap、external、RSS 趋势。
2. 设计可重复路径，比如进入详情页 20 次再退出。
3. 操作前拍 snapshot，操作后退出页面并手动 GC，再拍 snapshot。
4. 用 Diff Snapshots 看哪些类实例数量只增不减。
5. 用 Trace Instances 看对象从哪里分配。
6. 看 retaining path，确认是谁还持有它。
7. 如果 Dart heap 正常但 RSS 或 native memory 增长，看图片、PlatformView、FFI、原生 SDK。
8. 在 Android Studio Profiler、Xcode Instruments 继续查 native memory。
9. 对易泄漏对象加入测试或 leak tracking。

修复原则：

- 谁创建，谁释放。
- 生命周期跟页面走的对象放 State/ViewModel，并在 dispose/close 释放。
- 长生命周期对象不要持有短生命周期 `BuildContext`。
- 缓存必须有容量、过期和清理策略。
- Provider/Riverpod 可用 `autoDispose` 管理页面级资源。
- 原生插件要在 `onDetachedFromEngine`、`onDetachedFromActivity`、iOS deinit 中解绑。

#### 面试话术

> Flutter 有 GC，但只要对象仍然可达，GC 就不会释放，所以泄漏常见于订阅、Controller、闭包、静态缓存和原生资源。我排查时会先构造可重复路径，用 DevTools Memory 做前后 snapshot 和强制 GC，再看 diff 和 retaining path。如果 Dart heap 不涨但 RSS 涨，我会转向图片、PlatformView、FFI 或原生 SDK。修复上我强调生命周期归属，页面级资源必须 dispose，长生命周期对象不能持有 BuildContext，缓存必须有上限和清理策略。

#### 追问加分

- `BuildContext` 本质上和 Element 位置有关，不应该被长生命周期对象捕获。
- 内存泄漏和内存膨胀不同，后者可能是缓存策略或图片尺寸不合理。
- WebView/MapView 泄漏往往需要看 native profiler。

## 板块二：原生深度与跨端桥梁

### 1. Platform Channel 原理与优化

#### 考察点

- MethodChannel、EventChannel、BasicMessageChannel、BinaryMessenger。
- 编解码、线程、异步调用。
- 高频和大数据传输优化。
- Pigeon、TaskQueue、后台 isolate、FFI 的选择。

#### 详细答案

Flutter 与原生通信的底层抽象是 BinaryMessenger。Channel 本质上是在命名通道上收发二进制消息，再用 codec 把 Dart 对象和平台对象编码/解码。

常见 Channel：

| 类型 | 特点 | 场景 |
| --- | --- | --- |
| MethodChannel | Dart 调原生方法，返回一次结果 | 获取设备信息、调用支付、权限 |
| EventChannel | 原生向 Dart 持续推送 Stream | 传感器、定位、下载进度 |
| BasicMessageChannel | 双向消息，无固定方法语义 | 自定义协议、双向通信 |
| Pigeon | 生成类型安全桥接代码 | 多端长期维护的插件 API |

默认情况下，平台侧 handler 很多会跑在主线程或平台线程，如果在 handler 里做 IO、压缩、解码、模型推理，就会阻塞宿主 UI。Android 可以用 TaskQueue 让 channel handler 跑到后台线程；iOS 也要主动 dispatch 到后台队列。Flutter 侧如果从后台 isolate 调 channel，需要注册 `BackgroundIsolateBinaryMessenger`。

大数据和高频场景不要直接用 MethodChannel 逐帧传：

- 图片流、视频帧、相机预览：用 Texture、Surface、PlatformView 或原生 SDK 直接渲染。
- 大文件：传文件路径、content uri、缓存 key，而不是传 byte array。
- 大 byte buffer：考虑 `TransferableTypedData`、mmap、native handle、FFI。
- 高频传感器：原生侧聚合、降频、批量传输，Dart 侧只接业务需要的频率。
- 结构化 API：用 Pigeon 生成类型安全协议，减少字符串方法名和手写解析错误。
- 计算密集：放原生线程或 isolate，channel 只做控制面。

通道性能治理：

1. 设计协议时区分 control plane 和 data plane。
2. control plane 用 MethodChannel/Pigeon。
3. data plane 用 Texture、文件、共享缓存或 FFI。
4. 原生侧加队列和背压，避免 Dart 消费不过来。
5. 对每个通道打点：调用次数、平均耗时、P95、错误率、payload 大小。
6. 避免主线程同步等待 Dart 或原生返回，防止死锁。

#### 面试话术

> Platform Channel 不是适合所有数据的通道。它底层通过 BinaryMessenger 传二进制消息，MethodChannel 适合一次性方法调用，EventChannel 适合事件流，Pigeon 适合长期维护的类型安全接口。大数据和高频流我会把控制面和数据面分开：控制面走 Channel，图片流、视频帧、模型输入输出尽量走 Texture、文件、native buffer、FFI 或原生 SDK。平台侧 handler 也要避免跑重任务，Android 可用 TaskQueue，iOS 主动切后台队列，必要时 Flutter 侧用后台 isolate 调度。

#### 追问加分

- Channel 名称冲突会互相干扰，要有命名规范。
- 高频场景要有 backpressure，否则 UI 端消费不过来。
- Pigeon 提升的是类型安全和维护性，不一定自动解决所有性能问题。

### 2. 原生插件开发与 UI 嵌入

#### 考察点

- AndroidView、UiKitView、PlatformView。
- Hybrid Composition 与 Texture Layer 的性能取舍。
- 原生复杂控件的生命周期、手势、渲染和状态同步。

#### 详细答案

如果业务需要嵌入原生地图、WebView、支付控件，我会优先判断它是“必须嵌入 Flutter widget 树”还是“可以作为独立原生页面”。复杂原生 UI 如果频繁参与动画、滚动和遮罩，放在独立原生页面有时更稳定。

必须嵌入时，Flutter 提供 PlatformView：

- Android：`AndroidView` 或相关 platform view API。
- iOS：`UiKitView`。
- Dart 侧创建 Widget，传 creation params。
- 原生侧注册 view factory，创建并管理 native view。
- 通过 MethodChannel/Pigeon 或 controller 同步事件和状态。

Android PlatformView 主要有两类实现取舍：

| 模式 | 优点 | 代价 |
| --- | --- | --- |
| Hybrid Composition | 原生 View 保真度好，兼容复杂 View | Flutter UI 合成受影响，FPS 可能下降，部分变换受限 |
| Texture Layer Hybrid Composition | Flutter 渲染性能更好，变换支持更完整 | 快速滚动 WebView 等场景可能 jank，SurfaceView 复杂 |

优化策略：

- 尽量减少 PlatformView 数量，避免列表里大量嵌入。
- 复杂动画期间使用截图占位，动画结束再恢复原生 View。
- 原生 View 初始化提前或懒加载，避免首帧阻塞。
- 手势冲突要明确 gesture recognizer 和事件分发策略。
- 资源释放要覆盖页面销毁、engine detach、activity detach。
- 对 WebView/MapView 做独立内存和生命周期监控。
- 如果只是展示图片、地图截图、视频封面，不要嵌真 View。

#### 面试话术

> 我会先判断原生控件是否必须嵌在 Flutter 树里。如果是支付或地图全屏页，独立原生页面可能更稳定；如果必须嵌入，再用 AndroidView/UiKitView。PlatformView 的成本主要在合成和线程同步，Hybrid Composition 原生保真度好但会影响 Flutter 渲染，Texture 模式对 Flutter 更友好但某些原生 View 会有兼容问题。我的优化思路是少嵌入、少动画、生命周期明确，复杂过渡用截图占位，避免在列表或高频动画里放大量 PlatformView。

#### 追问加分

- PlatformView 不只是性能问题，还涉及手势、可访问性、输入法、焦点和生命周期。
- Android 10 以下 Hybrid Composition 的图形拷贝成本更明显。
- WebView 和 MapView 的泄漏要用原生工具一起查。

### 3. 底层 Crash 与疑难杂症排查

#### 考察点

- Dart、Flutter Engine、Android NDK、iOS native crash 的区分。
- 符号化、混淆、dSYM、tombstone、native symbols。
- 独立定位偶发 crash 的流程。

#### 详细答案

线上偶发底层 crash，我会先把问题分类：

| 类型 | 线索 |
| --- | --- |
| Dart exception | Dart stack、FlutterError、Zone 捕获 |
| Framework assert | debug/profile 明显，release 少见 |
| Plugin/native crash | Java/Kotlin/ObjC/Swift/C/C++ 栈 |
| Engine crash | `libflutter.so`、Flutter engine symbols、GPU/Skia/Impeller |
| 系统兼容问题 | 特定 OS、机型、GPU、ABI、厂商 ROM |
| 内存问题 | OOM、SIGSEGV、SIGABRT、野指针、use-after-free |

排查流程：

1. 收集信息：版本、Flutter 版本、engine hash、设备、OS、ABI、是否 Impeller、页面路径、最近发布变更。
2. 确保符号完整：Dart split-debug-info、Android R8 mapping、native debug symbols、iOS dSYM。
3. Android native：拿 logcat/tombstone/minidump，用 ndk-stack、addr2line、Play Console native symbols 或 Crashlytics 符号化。
4. iOS native：拿 crash log 和 dSYM，用 Xcode Organizer 或 `atos` 符号化。
5. 如果栈在插件：看插件版本、原生 SDK 版本、线程调用要求、生命周期 detach。
6. 如果栈在 engine/GPU：看是否特定 Impeller/Skia、特定设备、特定 shader/图片/PlatformView，尝试最小复现。
7. 如果偶发：按设备、OS、页面、操作、时间、内存、网络状态聚类。
8. 做灰度验证：回滚、关闭开关、降级渲染路径、禁用某插件能力。
9. 输出根因和防复发：监控、符号上传检查、回归测试、发布准入。

Flutter 相关发布要特别注意：

- `--obfuscate` 和 `--split-debug-info` 后要上传 Flutter symbols。
- Android native 依赖要保留或上传 native debug symbols。
- iOS 必须保留对应版本 archive 和 dSYM。
- 插件的 `onDetachedFromActivity`、`onDetachedFromEngine` 没处理好，混合栈很容易 crash。

#### 面试话术

> 遇到底层 crash 我会先分类，而不是看到 `libflutter.so` 就认定是引擎 bug。第一步是保证符号化完整：Flutter symbols、R8 mapping、Android native symbols、iOS dSYM 都要和线上版本匹配。Android 我会看 tombstone、signal、ABI、fault addr、backtrace，用 ndk-stack 或 addr2line 还原；iOS 用 dSYM 和 atos/Xcode 符号化。然后按机型、系统、页面路径和发布变更聚类。如果最终指向引擎或 GPU，我会构造最小复现，同时用灰度开关先止血，比如关闭某个特效、降级某个插件路径或调整 Impeller 相关配置。

#### 追问加分

- SIGSEGV 常见于非法内存访问，SIGABRT 常见于主动 abort/assert。
- 没有符号的 crash 基本无法高效定位，符号上传应纳入 CI/CD。
- 偶发问题要先聚类，不要只盯单条堆栈。

### 4. 混合工程化建设

#### 考察点

- Flutter 模块接入大型 Android/iOS 工程的工程问题。
- 依赖冲突、构建速度、CI/CD、版本治理。
- 插件、产物、发布、灰度和回滚。

#### 详细答案

把 Flutter 模块接入大原生工程，常见问题不在页面本身，而在工程边界。

常见难题：

- Gradle、Android Gradle Plugin、Kotlin、minSdk、compileSdk 版本冲突。
- iOS CocoaPods、Swift 版本、静态/动态库、bitcode、签名冲突。
- Flutter 插件依赖的原生 SDK 与宿主已有 SDK 重复。
- 资源命名、Manifest、权限、URL Scheme、Info.plist 冲突。
- 构建慢，CI 环境 Flutter SDK、CocoaPods、Gradle cache 不稳定。
- Flutter module 产物是源码集成、AAR、XCFramework 还是私有包。
- 多业务共用一个 Flutter module 时版本难以治理。
- 插件假设单 Activity 或单 engine，混合栈下生命周期异常。
- 线上回滚时 Flutter、原生、服务端协议版本不一致。

治理方案：

1. 版本基线：统一 Flutter SDK、Dart、AGP、Kotlin、CocoaPods、Xcode 版本。
2. 依赖治理：Android 用 version catalog 或统一 BOM，iOS 锁定 Podfile.lock。
3. 模块边界：Flutter module 对外只暴露路由、能力 API 和产物，不让业务直接耦合内部实现。
4. 构建产物：大团队可采用预编译 AAR/XCFramework，加速宿主构建。
5. CI 缓存：缓存 Flutter SDK、pub、Gradle、Pods、DerivedData。
6. 插件规范：插件必须处理 attach/detach、多 engine、activity null、权限回调。
7. 灰度回滚：路由开关、功能开关、服务端降级、原生兜底页面。
8. 质量门禁：flutter analyze、unit test、integration test、产物 size diff、符号上传检查。

#### 面试话术

> Flutter 混合工程化最大的风险是依赖和发布边界失控。我会先建立版本基线，锁定 Flutter SDK、AGP、Kotlin、Pods、Xcode，再定义 Flutter module 对宿主暴露的稳定接口。构建上，大工程可以用预编译 AAR/XCFramework 降低宿主编译成本；CI 里缓存 pub、Gradle、Pods，并把 analyze、测试、包体积、符号上传作为门禁。插件层面必须按多 engine 和 add-to-app 生命周期写，不能假设永远有 Activity 或单一 FlutterActivity。

#### 追问加分

- 预编译产物提升构建速度，但调试和源码追踪成本会上升。
- Flutter 和宿主发版节奏不一致时，要有协议兼容和降级策略。

## 板块三：跨端技术选型与视野

### 1. Flutter、React Native、Lynx、Telegram 小程序横向对比

#### 考察点

- 渲染原理。
- 性能、动态化、生态、工程成本。
- 不同业务场景的技术适配。

#### 详细答案

对比时建议不要说“谁更好”，而是说“谁更适合什么约束”。

| 方案 | 渲染原理 | 性能特点 | 动态化 | 生态成熟度 | 适合场景 |
| --- | --- | --- | --- | --- | --- |
| Flutter | 自绘引擎，Framework 生成 Layer Tree，Engine 用 Skia/Impeller 绘制 | 跨端一致性强，动画和复杂 UI 可控；引擎和首包有成本 | 弱，Dart AOT 下热更新受限制 | 移动端成熟，原生插件丰富 | 高一致性 UI、复杂交互、跨端 App |
| React Native | JS/React 逻辑映射到原生 View，新架构用 Fabric/JSI/TurboModules 降低桥接成本 | 原生控件体验好；JS 线程和原生交互仍需治理 | 较强，JS bundle 可动态 | 非常成熟，Web/React 人才多 | 有 React 团队、需要原生控件生态、动态业务 |
| Lynx | 类 Web/ReactLynx 开发体验，双线程运行时，强调首帧和主线程脚本能力 | 首帧和动态内容体验好，适合内容流、活动页、轻交互 | 强，bundle 下发友好 | 新兴，生态和招聘面相对小 | 内容/活动/电商页面、强动态、高首帧要求 |
| Telegram Mini Apps | HTML5 Web App 运行在 Telegram WebView/容器内，通过 Telegram JS API 调能力 | 接近 WebView 性能，受容器和 Web 能力限制 | 很强，Web 发布 | 依赖 Telegram 生态 | Telegram 内服务、交易、社区工具 |

本质差异：

- Flutter 控制像素，换来一致性和复杂 UI 性能，但动态化弱。
- RN 控制原生 View，换来平台原生体验和 React 生态，但 JS/native 协作要治理。
- Lynx 更偏动态业务容器，用双线程、主线程脚本、首帧机制解决 Web-like 方案的响应问题。
- Telegram Mini Apps 是平台内 Web 应用，分发成本低，但能力边界由 Telegram 容器决定。

#### 面试话术

> 我不会简单把跨端方案排一二三。Flutter 是自绘，优势是跨端一致性、复杂动画和工程可控，代价是引擎成本和动态化弱；RN 是原生 View 加 JS/React 逻辑，新架构通过 Fabric、JSI、TurboModules 降低旧桥接成本，适合 React 生态和需要原生控件的团队；Lynx 更像高性能动态内容容器，双线程和首帧能力适合活动、电商、内容流；Telegram Mini Apps 本质是 Telegram 容器内的 Web App，分发强但性能和能力边界受 WebView 与平台 API 限制。

### 2. 技术选型决策

#### 考察点

- 如何根据启动速度、交互复杂度、动态化、团队能力做取舍。
- 如何设计混合方案，而不是单一技术答案。

#### 详细答案

如果新业务对启动速度要求极高、且重度交互，我会先拆目标：

- 首屏是否必须 300ms/500ms 内可见？
- 是否需要复杂动画、手势、长列表、视频、地图？
- 是否要求跨端一致？
- 是否频繁改版，需要热更新或动态下发？
- 团队已有原生、Flutter、React 哪种能力？
- 是否有合规限制，比如金融交易不能动态下发核心逻辑？

不同约束下的选择：

| 业务约束 | 倾向方案 |
| --- | --- |
| 极致启动、核心链路、强平台体验 | 原生或原生首屏 + Flutter/RN 后置 |
| 复杂 UI、高一致性、跨 iOS/Android | Flutter |
| 需要 React 生态和较强动态化 | RN |
| 活动页、内容流、高频改版、强首帧 | Lynx 或小程序/动态容器 |
| Telegram 生态内分发 | Telegram Mini Apps |
| AI 本地推理重、原生 SDK 多 | 原生能力层 + Flutter/RN UI 层 |

如果启动极致但又想用 Flutter，可以做混合策略：

- 原生启动页/首页骨架。
- 预热 FlutterEngine。
- 首屏关键路径原生化或轻量化。
- Flutter 页面延迟加载。
- 缓存首屏数据和资源。
- 监控冷启动、温启动、首帧、可交互时间。

如果动态化下发能力变成第一优先级，我会调整选型：

- 核心稳定链路：原生或 Flutter。
- 高频变化页面：RN/Lynx/WebView/小程序容器。
- 能力通过原生插件/JS bridge 暴露。
- 动态代码必须有权限控制、灰度、回滚、签名校验和白名单。

#### 面试话术

> 如果业务同时要求极致启动和重度交互，我不会直接选一个跨端框架，而是先拆首屏、交互、动态化和团队能力。核心首屏如果极致敏感，我倾向原生首屏加跨端后置，或至少预热 FlutterEngine；复杂跨端一致 UI 可以用 Flutter；如果动态化是第一优先级，Flutter 的 AOT 和热更新限制会让我更倾向 Lynx/RN/Web 容器承接高频变化页面。最终方案往往是组合：核心链路稳定技术，运营和内容链路动态技术，中间用统一路由和能力协议连接。

### 3. Lynx 与小程序架构、与 Flutter 自绘引擎区别

#### 考察点

- Web 标准/JS 运行时/宿主容器的跨端思路。
- Flutter 自绘的根本差异。
- 动态化、性能、能力、安全之间的取舍。

#### 详细答案

Lynx 和小程序类方案的核心是“宿主容器 + 动态 bundle + 受控 API”。开发者通常使用接近 Web 或 React 的声明式语法，业务代码以 bundle 形式下发，在宿主提供的 JS runtime、渲染系统和 native API 沙箱中运行。

Lynx 的特点是：

- 使用双线程模型，主线程负责初始渲染和 UI 更新，后台线程运行完整 React runtime 和副作用。
- 主线程脚本可处理手势和动画，降低多线程切换带来的响应延迟。
- Instant First-Frame Rendering 强调首帧内容直接可见，减少白屏。
- 适合动态内容、活动、电商、内容流等需要快速发布的场景。

小程序架构通常包括：

- 逻辑层 JS runtime。
- 视图层 WebView 或 native 渲染层。
- JSBridge/Native API。
- 安全沙箱、权限、包管理、审核/签名。
- 宿主提供登录、支付、分享、存储等能力。

与 Flutter 的本质区别：

| 维度 | Lynx/小程序 | Flutter |
| --- | --- | --- |
| 渲染控制 | 宿主渲染系统或 Web/native 混合 | Flutter Engine 自绘 |
| 动态化 | 强，bundle 可下发 | 弱，AOT 和商店政策限制 |
| UI 一致性 | 受宿主和平台实现影响 | 一致性强 |
| 性能模型 | JS runtime、bridge、宿主渲染协作 | Dart UI isolate + Engine raster |
| 能力边界 | 宿主开放什么才能用什么 | 通过插件接原生能力 |
| 安全治理 | 沙箱、权限、签名、包管控 | App 自身发布与权限模型 |

#### 面试话术

> Lynx 和小程序类方案本质上是动态容器思路，业务代码以 bundle 运行在宿主受控环境里，通过 JS runtime、渲染层和 native API 协作。Flutter 则是自绘引擎思路，Dart Framework 生成渲染树，Engine 控制像素输出。前者优势是动态化、首帧和发布效率，后者优势是跨端一致性、复杂 UI 可控和工程闭环。选型时核心问题是：业务更需要动态发布，还是更需要一致体验和渲染可控。

## 板块四：AI 赋能与前沿探索

### 1. AI 辅助开发实战

#### 考察点

- 是否真正把 AI 工具纳入工程流程。
- 是否知道 AI 生成代码的风险。
- 是否能举具体提效案例。

#### 详细答案

我会把 AI Coding 助手当作“结对工程师”和“自动化脚手架”，而不是直接替代代码审查。

高价值场景：

- 读陌生代码：总结模块职责、调用链、潜在风险。
- 生成单元测试：根据已有逻辑补边界条件、异常分支、mock。
- 重构辅助：拆函数、提接口、迁移状态管理、消除重复逻辑。
- Crash/日志分析：把堆栈、日志、版本差异交给 AI 做初步聚类。
- 文档生成：把技术方案、接口约定、面试复盘整理成文档。
- Code review：让 AI 从空指针、生命周期、并发、性能、测试缺口角度审查。

我的使用流程：

1. 先给 AI 明确上下文和目标，不让它猜工程规则。
2. 要求它输出方案和风险，而不是直接大改。
3. 小步生成代码，每一步都跑测试和静态检查。
4. 对安全、支付、隐私、并发、性能代码必须人工复核。
5. 最终代码仍以项目规范、测试和 review 为准。

具体案例话术可以这样准备：

> 我做过一个列表状态管理重构，原来页面里混了请求、缓存、筛选和埋点。我的做法是先让 AI 根据代码生成调用链和状态流图，再让它提出分层方案。我人工确认后，把网络和缓存收进 Repository，把 UI 状态收进 ViewModel，再让 AI 辅助补单元测试，覆盖加载成功、空数据、网络失败、重试和筛选组合。最后我用 analyze 和测试兜底，没有直接接受 AI 的大段重写。

#### 面试话术

> 我使用 AI 的方式偏工程化，不是让它直接写完功能。我会让它做代码理解、测试补全、重构建议和风险扫描，然后我负责约束上下文、拆小步、跑测试和做最终判断。比如重构状态管理时，我先让 AI 生成调用链和风险点，再按项目分层规范拆 Repository 和 ViewModel，最后让它补边界测试。AI 提效最大的地方是缩短探索和样板代码时间，但质量仍然靠测试、review 和工程约束。

#### 避坑

- 不要说“AI 生成的我都直接用”。
- 不要只说聊天问问题，要体现工程闭环。

### 2. 端侧 AI 集成

#### 考察点

- TensorFlow Lite/LiteRT、ExecuTorch、ONNX Runtime、Core ML、ML Kit、FFI。
- 端侧 AI 的性能、隐私、离线、功耗、模型更新。
- Flutter/Android/iOS 集成架构。

#### 详细答案

端侧 AI 方案设计我会从需求约束开始：

- 任务类型：分类、检测、OCR、语音、embedding、LLM、RAG。
- 延迟目标：首响、单次推理耗时、流式 token latency。
- 设备覆盖：低端 Android、iPhone、平板、是否有 NPU/GPU。
- 模型大小：是否内置包内，还是按需下载。
- 离线与隐私：数据是否允许上传。
- 准确率：端侧模型是否能满足，是否需要云端兜底。
- 功耗和热量：连续推理是否会降频。

运行时选择：

| 方案 | 适合场景 |
| --- | --- |
| LiteRT/TensorFlow Lite | Android/iOS 常见视觉、语音、轻量模型，生态成熟 |
| ExecuTorch | PyTorch 模型端侧部署，移动和边缘设备，PyTorch 生态 |
| ONNX Runtime Mobile | 多框架模型统一 ONNX，跨平台推理 |
| Core ML | iOS 高性能，Apple Neural Engine |
| ML Kit | OCR、条码、人脸等通用能力，接入快 |
| FFI + C++ runtime | 需要统一 C++ 推理库或自研 runtime |

Flutter 集成架构可以分三层：

```text
Flutter UI
  - 展示结果、任务状态、权限
  - 调度请求，不做重计算

Dart AI Facade
  - 统一接口：loadModel / run / cancel / release
  - 状态流：loading / ready / running / error
  - 队列、超时、降级

Native AI Runtime
  - Android: LiteRT/ONNX/ExecuTorch/NNAPI/GPU delegate
  - iOS: Core ML/LiteRT/ONNX/Metal/ANE
  - C++: FFI bridge
```

关键设计：

- 模型加载和预热：应用启动后空闲加载，避免首用卡顿。
- 模型文件管理：版本、完整性校验、灰度、回滚、按需下载。
- 量化：FP16、INT8、4-bit 根据精度、速度、内存权衡。
- 输入输出：图片缩放、归一化、音频分帧、tokenization 要和训练一致。
- 线程：推理放原生工作线程或 isolate，不阻塞 UI。
- 内存：复用输入输出 buffer，避免频繁分配。
- 加速：Android NNAPI/GPU delegate，iOS Core ML/Metal/ANE，按设备降级。
- 观测：模型加载耗时、推理耗时、内存峰值、错误率、设备分布。
- 隐私：本地处理、最小化日志、敏感数据不落盘或加密。

一个图片识别方案可以这样讲：

1. Flutter 负责拍照/选图和结果展示。
2. 原生层用 LiteRT 或 Core ML 加载模型。
3. 图片预处理在原生侧完成，避免大图通过 MethodChannel 传输。
4. 推理结果只返回 label、score、box 等小结构。
5. 对低端设备降低输入尺寸或切云端兜底。
6. 记录 P50/P95 推理耗时和内存峰值。

#### 面试话术

> 端侧 AI 我会先从任务和约束选型，而不是直接说用某个库。视觉和轻量模型可以用 LiteRT 或 Core ML，PyTorch 生态可考虑 ExecuTorch，多框架统一可考虑 ONNX Runtime。Flutter 侧我只做 UI 和调度，推理放原生 runtime 或 C++/FFI，避免把大图或音频帧通过 MethodChannel 高频传输。工程上重点是模型版本、量化、加载预热、线程、内存复用、设备降级、隐私和指标监控。

#### 追问加分

- 端侧 AI 的难点往往不是“跑起来”，而是模型更新、兼容性、功耗和效果评估。
- 大模型端侧落地要考虑 tokenizer、KV cache、内存峰值、量化格式、流式输出。
- RAG 端侧方案要考虑 embedding 模型、向量索引、召回质量、隐私和增量更新。

### 3. AI Agent 在移动端的应用

#### 考察点

- 是否理解 Agent 不是简单聊天框。
- 能否结合移动端上下文、权限、工具调用和安全边界设计。
- 是否能落到可实现方案。

#### 详细答案

移动端 Agent 可以理解为“能感知上下文、规划步骤、调用工具、执行动作并反馈结果”的智能层。它不应该只是一个聊天入口，而应该嵌入具体业务流程。

架构可以拆成：

```text
User Intent
  -> Context Collector
  -> Planner
  -> Tool Router
  -> Action Executor
  -> Memory
  -> Safety Policy
  -> UI Confirmation
```

移动端可用上下文：

- 当前页面、用户选择、表单内容。
- 本地文件、图片、语音、剪贴板。
- 日历、定位、联系人等授权数据。
- App 内订单、消息、收藏、历史行为。
- 设备状态、网络、电量、崩溃日志。

可调用工具：

- App 内搜索、筛选、下单、收藏、分享。
- 本地 OCR、语音识别、图片分类。
- RAG 知识库检索。
- 网络 API。
- 日历、提醒、邮件、客服、工单。
- 运维监控、日志聚类、异常诊断。

落地场景：

1. 智能搜索：用户说自然语言，Agent 转成筛选条件和排序规则。
2. 表单助手：自动从图片、聊天、历史记录填表，但关键提交前让用户确认。
3. 客服助手：端侧先做意图识别和本地知识召回，复杂问题再云端。
4. 智能运维：移动端收集 crash、卡顿、网络失败，Agent 生成初步诊断。
5. 个人工作流：把“订票、报销、提醒、分享”串成多步流程。

移动端 Agent 的核心约束：

- 权限最小化：没有授权不能读联系人、定位、文件。
- 高风险动作确认：支付、删除、发送、下单必须用户确认。
- 可解释：告诉用户将执行哪些步骤。
- 可撤销：尽量支持撤销或二次确认。
- 隐私：敏感上下文优先本地处理，上传前脱敏。
- 延迟：端侧小模型做意图识别和工具选择，云端大模型做复杂推理。
- 稳定性：工具调用要有超时、重试、幂等和降级。

端云协同设计：

- 端侧：意图粗分类、权限判断、上下文裁剪、简单 RAG、离线能力、隐私保护。
- 云端：复杂规划、大模型推理、跨设备记忆、长上下文分析。
- 中间：工具协议、审计日志、策略引擎、灰度开关。

#### 面试话术

> 我理解移动端 Agent 不是单纯聊天框，而是一个能理解当前页面和用户意图、调用 App 工具、完成多步任务的智能层。架构上我会拆成上下文收集、规划、工具路由、动作执行、记忆和安全策略。端侧适合做隐私敏感、低延迟的小模型能力，比如意图分类、OCR、embedding 检索；云端适合复杂规划和长上下文。移动端最重要的是权限和确认边界，支付、删除、发送这类高风险动作必须让用户确认，工具调用也要可观测、可重试、可降级。

#### 追问加分

- Agent 的工具协议要类型化，不能让模型随便拼字符串调用。
- 需要 action audit log，方便问题追踪。
- 对移动端来说，Agent 的体验成败常在“是否打断用户”和“是否真的省步骤”。

## 高频追问清单

1. 你怎么证明一次 Flutter 性能优化有效？
   - 用 profile/release 数据对比：帧耗时、janky frame、P95、内存峰值、启动首帧、包体积。

2. 你怎么判断用 Bloc 还是 Riverpod？
   - 复杂业务流、强流程约束、大团队偏 Bloc；复杂依赖、异步状态、组合能力偏 Riverpod。

3. MethodChannel 传图片为什么慢？
   - 编解码、拷贝、线程切换、主线程压力。应传路径、texture、native buffer 或只传结果。

4. Flutter 混合栈最容易出什么事故？
   - 生命周期、路由状态不一致、插件假设 Activity 存在、多 engine 资源泄漏、返回结果丢失。

5. 端侧 AI 最大工程风险是什么？
   - 兼容性、模型包体积、内存峰值、功耗、效果监控、模型更新和隐私合规。

## 参考资料

- [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview)
- [Flutter Performance view](https://docs.flutter.dev/tools/devtools/performance)
- [Flutter performance profiling](https://docs.flutter.dev/perf/ui-performance)
- [Flutter Impeller rendering engine](https://docs.flutter.dev/perf/impeller)
- [Flutter app architecture guide](https://docs.flutter.dev/app-architecture/guide)
- [Flutter concurrency and isolates](https://docs.flutter.dev/perf/isolates)
- [Dart concurrency](https://dart.dev/language/concurrency)
- [Flutter platform channels](https://docs.flutter.dev/platform-integration/platform-channels)
- [Flutter Android platform views](https://docs.flutter.dev/platform-integration/android/platform-views)
- [Flutter add-to-app](https://docs.flutter.dev/add-to-app)
- [Flutter DevTools Memory view](https://docs.flutter.dev/tools/devtools/memory)
- [React Native Fabric renderer](https://reactnative.dev/architecture/fabric-renderer)
- [React Native performance overview](https://reactnative.dev/docs/performance)
- [Lynx Instant First-Frame Rendering](https://lynxjs.org/guide/interaction/ifr.html)
- [Lynx Main Thread Script](https://lynxjs.org/react/main-thread-script.html)
- [Telegram Mini Apps official docs](https://core.telegram.org/bots/webapps)
- [LiteRT overview](https://ai.google.dev/edge/litert/)
- [ExecuTorch overview](https://docs.pytorch.org/executorch/stable/intro-overview.html)
- [ONNX Runtime Mobile](https://onnxruntime.ai/docs/get-started/with-mobile.html)
- [Dart FFI C interop](https://dart.dev/interop/c-interop)
- [Android NDK debug native crashes](https://developer.android.com/ndk/guides/debug)
- [Android ndk-stack](https://developer.android.com/ndk/guides/ndk-stack)
- [Apple symbolicate crash reports](https://developer.apple.com/documentation/xcode/adding-identifiable-symbol-names-to-a-crash-report/)
- [Firebase Crashlytics Flutter symbols](https://firebase.google.com/docs/crashlytics/flutter/get-deobfuscated-reports)


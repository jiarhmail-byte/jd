# Android 资深/专家级面试题与答案

更新时间：2026-05-12

适用岗位：Android 高级/资深工程师、移动端架构、Flutter/Android 混合栈、端侧 AI 落地客户端。

## 答题总原则

Android 资深面试最容易被追问的是“你到底有没有在线上复杂 App 里解决过问题”。回答时建议使用这个结构：

1. 先归类：这是架构、生命周期、线程、性能、稳定性、工程化还是业务安全问题。
2. 再讲机制：Android 系统、Jetpack、Kotlin 或 Gradle 的底层边界是什么。
3. 再讲方案：你如何设计、定位、验证和灰度。
4. 最后讲指标：启动耗时、ANR 率、Crash 率、内存峰值、掉帧率、包体积、构建耗时。

通用面试话术：

> 我回答 Android 问题时一般会先把它拆成系统边界和业务边界。比如性能问题先看主线程、Binder、IO、锁、渲染和内存；架构问题先看状态归属、数据源、生命周期和模块依赖。最后我一定会落到可观测指标，否则优化很容易变成主观感受。

## 板块一：Kotlin、协程与 Flow

### 1. Kotlin 协程的本质是什么？和线程有什么关系？

#### 考察点

- 协程不是线程。
- `suspend`、`CoroutineScope`、`Job`、`Dispatcher` 的关系。
- 结构化并发、取消传播、异常传播。
- Android 中如何选择 `viewModelScope`、`lifecycleScope`、`repeatOnLifecycle`。

#### 详细答案

Kotlin 协程是轻量级并发抽象，不等于线程。协程可以挂起和恢复，挂起时不会阻塞当前线程。真正执行代码仍然需要线程，线程由 `Dispatcher` 调度。

几个核心概念：

| 概念 | 作用 |
| --- | --- |
| `suspend` | 标记函数可以挂起，挂起不等于阻塞线程 |
| `CoroutineScope` | 管理一组协程的生命周期 |
| `Job` | 协程任务句柄，负责取消、父子关系、完成状态 |
| `Dispatcher` | 决定协程在哪类线程执行，比如 Main、IO、Default |
| `CoroutineContext` | 协程上下文，包含 Job、Dispatcher、Name、ExceptionHandler |

Android 常用选择：

- UI 更新：`Dispatchers.Main`。
- 网络、数据库、文件：`Dispatchers.IO`。
- CPU 密集计算：`Dispatchers.Default`。
- ViewModel 级任务：`viewModelScope`。
- LifecycleOwner 级任务：`lifecycleScope`。
- 收集 UI 可见期间数据流：`repeatOnLifecycle`。

结构化并发的核心是：协程要挂在明确的 scope 下，父协程取消会取消子协程，避免全局乱飞的后台任务。不要随手使用 `GlobalScope`，因为它脱离生命周期，容易泄漏和产生不可控任务。

#### 面试话术

> 我理解协程是并发模型，不是线程模型。`suspend` 只是让函数可以挂起和恢复，真正运行还是由 Dispatcher 分配到底层线程。Android 里我会按生命周期选择 scope，比如页面业务用 `viewModelScope`，UI 可见期间收集 Flow 用 `repeatOnLifecycle`。我比较看重结构化并发，任务必须有父 scope，取消和异常都要能被管理，所以不会随便用 `GlobalScope`。

#### 追问加分

- `withContext(Dispatchers.IO)` 适合切换上下文，不是创建新的长期任务。
- `launch` 返回 `Job`，适合 fire-and-forget；`async` 返回 `Deferred`，适合并发计算结果。
- `SupervisorJob` 可以让子任务失败不自动取消兄弟任务，但不能滥用。
- 协程取消是协作式的，CPU 循环里要检查 `isActive` 或调用可取消挂起函数。

### 2. 协程异常和取消怎么处理？

#### 考察点

- `CancellationException` 的语义。
- `try/catch`、`CoroutineExceptionHandler`、`supervisorScope`。
- `launch` 和 `async` 异常差异。
- Android 业务中如何避免异常吞掉或崩溃。

#### 详细答案

协程异常处理要区分“失败”和“取消”。取消通常通过 `CancellationException` 表达，它是正常控制流，不应该被当成业务错误吞掉。

`launch` 中未捕获异常会向父协程传播，最终可能交给 `CoroutineExceptionHandler` 或导致 scope 取消。`async` 的异常会保存在 `Deferred` 中，直到调用 `await()` 时抛出。

常见模式：

```kotlin
viewModelScope.launch {
    _uiState.value = UiState.Loading
    runCatching {
        repository.loadData()
    }.onSuccess {
        _uiState.value = UiState.Success(it)
    }.onFailure { error ->
        if (error is CancellationException) throw error
        _uiState.value = UiState.Error(error.toUserMessage())
    }
}
```

并发多个独立任务时：

```kotlin
viewModelScope.launch {
    supervisorScope {
        val profile = async { repository.loadProfile() }
        val config = async { repository.loadConfig() }
        // 单个任务失败是否影响整体，由业务决定
    }
}
```

关键原则：

- 不要把 `CancellationException` 当普通异常吞掉。
- UI 层不要暴露原始异常堆栈，映射成错误状态或用户可理解文案。
- Repository 层可以统一把网络、业务码、解析异常映射成 domain error。
- 高风险任务要有超时、重试、幂等和日志。

#### 面试话术

> 协程异常我会先区分取消和失败。`CancellationException` 是协程取消的正常信号，不能随便 catch 后吞掉。`launch` 的未捕获异常会向父 scope 传播，`async` 的异常通常在 `await` 时抛出。业务上我会在 Repository 或 UseCase 做错误归一化，在 ViewModel 里映射成 UI State；多个相互独立的任务用 `supervisorScope` 控制失败影响范围。

### 3. Flow、StateFlow、SharedFlow、Channel 怎么选？

#### 考察点

- 冷流和热流。
- UI 状态和一次性事件的区别。
- 背压、重放、生命周期收集。
- `repeatOnLifecycle` 和 `collectAsStateWithLifecycle`。

#### 详细答案

Flow 默认是冷流，只有被 collect 时才执行。`StateFlow` 和 `SharedFlow` 是热流，可以在没有收集者时仍然存在。

| 类型 | 特点 | 适合场景 |
| --- | --- | --- |
| `Flow` | 冷流，按 collect 触发 | 数据库查询、网络请求组合、一次性数据管道 |
| `StateFlow` | 热流，永远有当前值，状态可重放 1 个 | UI State、登录态、配置状态 |
| `SharedFlow` | 热流，可配置 replay/buffer | 多订阅事件流、广播事件 |
| `Channel` | 点对点通信，更像队列 | 任务队列、一次性消费事件 |

UI 状态建议用 `StateFlow<UiState>`：

- 页面旋转后可以拿到最新状态。
- 和 ViewModel 生命周期匹配。
- 配合 `repeatOnLifecycle` 避免后台收集浪费。

一次性事件，比如 toast、navigation，可以用 `SharedFlow` 或明确的 event channel，但要注意配置 buffer，避免事件丢失或重复消费。

生命周期收集：

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.uiState.collect { state ->
            render(state)
        }
    }
}
```

Compose 中可以用 `collectAsStateWithLifecycle()`，减少手写生命周期收集。

#### 面试话术

> 我会先区分状态和事件。页面可恢复、可重放的 UI 状态用 `StateFlow`，因为它始终有当前值；一次性导航或 toast 不适合塞进 StateFlow 里反复重放，可以用 `SharedFlow` 或事件队列。普通 `Flow` 是冷流，适合数据库和数据管道。Android UI 收集时一定要考虑生命周期，View 系用 `repeatOnLifecycle`，Compose 用 `collectAsStateWithLifecycle`。

#### 追问加分

- `StateFlow` 需要初始值。
- `SharedFlow` 的 `replay`、`extraBufferCapacity`、`onBufferOverflow` 要按事件语义配置。
- `flowOn` 只影响它上游的执行上下文。
- `catch` 只捕获上游异常，位置很重要。

### 4. Flow 性能、背压和复杂数据流如何治理？

#### 详细答案

Flow 数据流复杂后，最容易出现几个问题：

- 高频数据导致 UI 频繁刷新。
- 上游慢、下游慢导致积压。
- 多个 Flow combine 后状态爆炸。
- 错误处理散落在各处。
- 生命周期不匹配导致重复请求。

常用治理：

| 问题 | 方案 |
| --- | --- |
| 高频输入 | `debounce`、`sample`、`distinctUntilChanged` |
| 下游慢 | `buffer`、`conflate`、`collectLatest` |
| 搜索请求 | `debounce` + `flatMapLatest` |
| 多源状态 | `combine` 后映射成唯一 UI State |
| 生命周期重复 | ViewModel 中 `stateIn`/`shareIn` 缓存 |
| 错误归一 | Repository 层映射 Result/DomainError |

示例：

```kotlin
val uiState: StateFlow<SearchUiState> =
    query
        .debounce(300)
        .distinctUntilChanged()
        .flatMapLatest { keyword ->
            repository.search(keyword)
        }
        .map { result -> SearchUiState.Success(result) }
        .catch { emit(SearchUiState.Error(it.toUserMessage())) }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = SearchUiState.Idle
        )
```

#### 面试话术

> Flow 复杂以后我会重点控制频率、生命周期和错误边界。比如搜索场景用 debounce、distinctUntilChanged 和 flatMapLatest，确保新请求来了取消旧请求；UI 层只收集一个聚合后的 UiState，而不是到处 collect 多个 Flow。对于高频行情或播放器进度，我会用 sample/conflate/collectLatest，避免 UI 被每一条数据打爆。

## 板块二：Jetpack 架构、生命周期与数据层

### 5. 你如何设计 Android 应用架构？

#### 考察点

- UI layer、domain layer、data layer。
- 单向数据流、状态提升。
- Repository 和单一事实源。
- 可测试和可替换。

#### 详细答案

我倾向于 feature-first + 分层架构：

```text
feature_asset/
  api/
  impl/
    presentation/
      AssetFragment / AssetScreen
      AssetViewModel
      AssetUiState
    domain/
      GetAssetListUseCase
      ConvertAssetUseCase
    data/
      AssetRepositoryImpl
      AssetRemoteDataSource
      AssetLocalDataSource
      AssetEntity / AssetDto
core/
  network/
  database/
  analytics/
  design/
  routing/
```

职责划分：

- UI 层：渲染状态，收集用户事件，不直接访问 API。
- ViewModel：持有 UI state，协调 use case/repository，处理生命周期。
- Domain：复杂业务规则、跨 repository 编排。简单 CRUD 可以不强行加。
- Data：Repository 作为数据入口，协调 remote/local/cache。
- Core：网络、存储、日志、路由、设计系统等基础能力。

单向数据流：

```text
User Action
  -> ViewModel Intent
  -> UseCase / Repository
  -> Data Source
  -> UiState
  -> UI Render
```

Repository 应该对上层屏蔽数据来源。比如资产列表可以来自本地缓存、网络和 WebSocket 更新，但 UI 只关心 `Flow<AssetUiState>`。

#### 面试话术

> 我设计 Android 架构时会把 UI 状态和数据事实源分开。UI 层只渲染 state 和发送 intent，ViewModel 负责状态转换，Repository 负责数据来源和一致性。复杂业务会引入 UseCase，简单业务不强行套层。模块上我更倾向 feature-first，每个 feature 有 api 和 impl，避免业务模块互相依赖实现。

#### 追问加分

- 架构不是层越多越好，要看复杂度。
- Repository 不应该直接持有 Activity/Context。
- ViewModel 不应该暴露可变状态给 UI。
- DTO、Entity、Domain Model、UiModel 不要无脑共用一个类。

### 6. ViewModel、SavedStateHandle 和进程死亡如何处理？

#### 详细答案

ViewModel 能在配置变化时保留状态，比如旋转屏幕。但它不能保证进程死亡后还存在。进程被系统杀掉后，ViewModel 会重新创建。

状态分类：

| 状态 | 示例 | 保存方式 |
| --- | --- | --- |
| UI 临时状态 | 输入框、滚动位置、tab | `rememberSaveable`、`SavedStateHandle`、View state |
| 页面业务状态 | 资产列表、订单详情 | Repository 缓存或重新拉取 |
| 长期用户数据 | 登录态、配置、草稿 | DataStore、Room、加密存储 |
| 大对象 | 图片、列表全量数据 | 不放 Bundle，使用 id 或缓存 key |

`SavedStateHandle` 适合保存小而关键的恢复参数，例如 `assetId`、筛选条件、草稿 id。不要把大列表或复杂对象塞进去。

#### 面试话术

> ViewModel 解决的是配置变化，不是完整的进程死亡持久化。进程死亡后它会重建，所以我会把状态分级：小的 UI 恢复参数放 SavedStateHandle，业务数据由 Repository 通过缓存或网络恢复，长期数据放 DataStore/Room。大对象只存 id 或 key，不塞 Bundle，避免 TransactionTooLarge 和恢复成本过高。

### 7. Repository、单一事实源和离线优先怎么设计？

#### 详细答案

离线优先的关键是本地数据库成为单一事实源。UI 观察本地数据库，网络负责同步本地数据，而不是 UI 同时拼网络和数据库。

典型流程：

```text
UI observes Room Flow
  -> Repository exposes Flow<DomainModel>
  -> Network refresh
  -> Write DB in transaction
  -> Room emits new data
  -> UI updates
```

好处：

- UI 数据来源稳定。
- 离线可用。
- 网络失败不会清空页面。
- 数据一致性更好。

分页场景可以使用 Paging 3 + Room + RemoteMediator：

- Room 作为本地分页源。
- RemoteMediator 负责从网络加载下一页并写入数据库。
- UI 只收集 `PagingData`。
- ViewModel 使用 `cachedIn(viewModelScope)` 避免旋转后重新分页。

#### 面试话术

> 我理解单一事实源不是所有数据都从一个接口来，而是 UI 只观察一个权威来源。离线优先场景下，我会让 Room 成为 UI 的事实源，Repository 负责网络刷新并事务写库，Room Flow 再驱动 UI 更新。分页场景用 Paging 3 和 RemoteMediator，网络只负责补充数据库，UI 不直接拼接网络页。

### 8. Hilt/依赖注入在大型项目中如何使用？

#### 详细答案

DI 的目标不是“少写 new”，而是控制依赖方向、生命周期和可测试性。

Hilt 常见 scope：

| Scope | 生命周期 |
| --- | --- |
| `SingletonComponent` | App 进程级 |
| `ActivityRetainedComponent` | 配置变化保留 |
| `ViewModelComponent` | ViewModel 级 |
| `ActivityComponent` | Activity 级 |
| `FragmentComponent` | Fragment 级 |

使用原则：

- Repository、数据库、网络客户端通常是 Singleton。
- ViewModel 依赖 UseCase/Repository，不依赖 View。
- Activity/Fragment 相关对象不要注入到 Singleton。
- 多实现用 Qualifier 区分，例如真实 API、Mock API、不同 baseUrl。
- 测试中替换 Module 或使用 fake repository。

#### 面试话术

> 我使用 Hilt 最关注 scope 是否正确。Repository、数据库、网络客户端可以是进程级，但 Activity、Fragment、View 相关对象绝不能被 Singleton 持有。DI 帮我保证依赖方向和可测试性，ViewModel 只依赖接口或 UseCase，测试时可以替换 fake 实现。大型项目还要用 Qualifier 管理多环境、多实现，避免隐式依赖失控。

## 板块三：UI、Compose、RecyclerView 与自定义 View

### 9. Compose 的重组机制和性能优化怎么讲？

#### 考察点

- Recomposition、State、Snapshot。
- 稳定性、跳过重组、`remember`。
- 状态提升和副作用 API。
- Compose 性能定位。

#### 详细答案

Compose 是声明式 UI，UI 是状态的函数。状态变化会触发相关 Composable 重组，但不等于整个页面都重画。Compose 会根据状态读取位置、参数稳定性和编译器分析尽量跳过不需要重组的部分。

常见优化：

- 状态下沉/提升要合理，让变化范围尽可能小。
- 避免在 Composable 中创建昂贵对象，使用 `remember`。
- 列表使用 `LazyColumn`，item 提供稳定 key。
- 对频繁变化的派生状态使用 `derivedStateOf`。
- lambda 使用 `rememberUpdatedState` 处理副作用中的最新值。
- 避免把不稳定大对象作为参数一路传递。
- 使用 Compose Compiler metrics、Layout Inspector、Perfetto 定位。

副作用 API：

| API | 场景 |
| --- | --- |
| `LaunchedEffect` | 进入组合后启动协程 |
| `DisposableEffect` | 需要注册/注销 listener |
| `SideEffect` | 每次成功重组后同步外部状态 |
| `rememberCoroutineScope` | 事件回调中启动协程 |
| `produceState` | 把外部异步数据转成 State |

#### 面试话术

> Compose 性能我会从状态读取范围和参数稳定性看。重组不是整页刷新，Compose 会根据状态依赖和稳定性尽量跳过，但如果把大而不稳定的对象传遍全树，或者在根部收集高频状态，就会导致无效重组。我的优化是稳定 key、状态范围收窄、昂贵对象 remember、派生状态 derivedStateOf，副作用用 LaunchedEffect/DisposableEffect 管生命周期。

### 10. RecyclerView 万级列表怎么优化？

#### 详细答案

RecyclerView 优化要分数据层、布局层、绑定层、图片层、更新层。

| 层 | 优化点 |
| --- | --- |
| 数据 | 分页、差量更新、后台排序过滤 |
| 布局 | 固定高度、减少嵌套、避免复杂 measure |
| 绑定 | ViewHolder 只绑定可见必要字段，避免同步计算 |
| 图片 | 按尺寸加载、预取、取消离屏请求 |
| 更新 | DiffUtil/ListAdapter、payload 局部刷新 |
| 动画 | 高频更新关闭或降级 ItemAnimator |

关键点：

- 使用 Paging 3 处理大数据分页。
- 使用 `DiffUtil` 避免 `notifyDataSetChanged()`。
- 高频价格更新使用 payload，只刷新价格区域。
- `setHasFixedSize(true)` 适用于 item 尺寸不影响 RecyclerView 自身大小的场景。
- 共享 `RecycledViewPool` 可优化嵌套列表。
- 预加载要控制窗口，不能无限增大缓存。

#### 面试话术

> RecyclerView 万级列表我不会只说复用 ViewHolder。真正的瓶颈通常在全量排序过滤、全量 notify、图片解码和复杂布局。我的做法是 Paging 分页、DiffUtil 差量、payload 局部刷新，价格这类高频字段不触发整行重绑。布局上减少嵌套和动态测量，图片按实际尺寸加载，快速滑动时降低动画和图片优先级。

### 11. 自定义 View 的绘制流程和触摸事件分发

#### 详细答案

View 绘制流程：

1. `measure`：父 View 通过 MeasureSpec 约束子 View。
2. `layout`：确定 View 的位置。
3. `draw`：绘制背景、内容、子 View、前景。

自定义 View 常见注意点：

- `onMeasure` 里处理 `wrap_content`。
- `onDraw` 不要创建大量对象。
- 复杂绘制缓存 Path/Paint。
- 只重绘必要区域。
- 支持 padding、RTL、字体缩放、无障碍。

事件分发：

```text
Activity.dispatchTouchEvent
  -> ViewGroup.dispatchTouchEvent
  -> ViewGroup.onInterceptTouchEvent
  -> Child.dispatchTouchEvent
  -> View.onTouchEvent
```

冲突处理：

- 外部拦截：父 View 在 `onInterceptTouchEvent` 判断是否拦截。
- 内部拦截：子 View 调用 `requestDisallowInterceptTouchEvent`。
- 多指和嵌套滑动优先用 NestedScrolling 机制。

#### 面试话术

> 自定义 View 我会先讲 measure、layout、draw。性能上最重要的是不要在 onDraw 里分配对象，复杂 Path 和 Paint 要复用，wrap_content 要在 onMeasure 里给出合理尺寸。事件分发上，ViewGroup 通过 onInterceptTouchEvent 决定是否拦截，子 View 可以 requestDisallowInterceptTouchEvent。复杂嵌套滑动我会优先使用 NestedScrolling，而不是硬写一堆坐标判断。

## 板块四：性能优化与稳定性

### 12. Android 启动优化怎么做？

#### 考察点

- 冷启动、温启动、热启动。
- 首帧、首屏、可交互时间。
- App Startup、Baseline Profiles、懒加载。
- Trace/Perfetto 定位。

#### 详细答案

启动优化先定义指标：

| 指标 | 含义 |
| --- | --- |
| Cold start | 进程不存在，完整创建进程和 Application |
| Warm start | 进程存在但 Activity 需要重建 |
| Hot start | Activity 从后台回前台 |
| TTID | 初始显示时间 |
| TTFD | 完全绘制时间，可用 reportFullyDrawn 辅助 |
| TTI | 可交互时间，业务自定义埋点 |

优化路径：

1. 用 Perfetto/System Trace/Android Studio Profiler 找启动主线程长任务。
2. 精简 `Application.onCreate()`。
3. 非关键 SDK 延迟初始化。
4. 初始化任务做依赖 DAG，能并行的并行，能后置的后置。
5. 使用 Jetpack App Startup 管理组件初始化依赖。
6. 使用 Baseline Profiles 提升关键路径代码执行速度。
7. 首屏布局减少层级和同步 IO。
8. 首屏数据有缓存、超时和降级。
9. 避免 ContentProvider 被第三方 SDK 隐式提前初始化。

#### 面试话术

> 启动优化我会先定义口径，是冷启动首帧、完全绘制还是可交互。定位上用 Perfetto 看主线程、Binder、IO 和锁。方案上先精简 Application，把非关键 SDK 后置；启动任务声明依赖，做 DAG 编排和超时降级；关键路径结合 Baseline Profiles；首屏布局和数据都要轻量。最后用 P50/P95 和线上分桶验证，而不是只看本地一次启动。

### 13. ANR 如何定位和治理？

#### 考察点

- ANR 类型。
- 主线程阻塞、Binder、锁、IO。
- traces、Perfetto、ApplicationExitInfo、Android Vitals。
- 线上治理。

#### 详细答案

ANR 本质是应用在规定时间内没有响应系统输入或组件回调。常见类型：

- Input dispatching timed out。
- BroadcastReceiver 超时。
- Service 超时。
- ContentProvider 发布超时。

定位路径：

1. 看 ANR 类型和发生场景。
2. 看主线程堆栈是否卡在 IO、锁、Binder、数据库、布局、反序列化。
3. 看其他线程是否持有主线程等待的锁。
4. 看 CPU 是否被打满，是否有后台线程抢占。
5. 看 Binder 对端是否慢。
6. 用 Perfetto 还原 ANR 前后的调度和耗时。
7. 按版本、机型、系统、页面、操作聚类。

治理：

- 主线程禁止磁盘 IO、网络、数据库重查询。
- BroadcastReceiver 快速返回，长任务交给 WorkManager。
- Service 初始化轻量化。
- 锁粒度收窄，避免主线程等待后台锁。
- 大对象序列化、JSON 解析放后台。
- 卡顿监控和慢调用埋点前置发现风险。

#### 面试话术

> ANR 我不会只看最后一行堆栈。先看类型，是输入超时、广播、Service 还是 Provider；再看主线程卡在哪里，是 IO、锁、Binder、数据库还是布局。很多 ANR 是主线程等后台线程的锁，或者等 Binder 对端返回，所以要结合其他线程和 Perfetto 调度看。治理上核心是主线程无重活、组件回调快速返回、锁和 Binder 调用可控。

### 14. 卡顿和掉帧怎么定位？

#### 详细答案

Android 一帧通常要在 VSync 周期内完成。60Hz 预算约 16.7ms，120Hz 预算约 8.3ms。

定位工具：

- Android Studio Profiler。
- Perfetto/System Trace。
- JankStats。
- FrameMetricsAggregator。
- Compose/RecyclerView 相关指标。

常见原因：

- 主线程执行长任务。
- 布局层级深，measure/layout 多次。
- RecyclerView 绑定过重。
- 图片解码或上传纹理。
- 过度绘制和复杂动画。
- GC 频繁。
- 锁竞争和 Binder 慢调用。

治理：

- 主线程任务切片或后台化。
- 减少布局层级，避免复杂 Constraint 链和嵌套滚动。
- 列表用 payload 局部刷新。
- 图片按尺寸加载，预解码和缓存。
- 动画期间减少布局请求。
- 使用 Baseline Profiles 降低启动和关键路径解释/JIT 成本。

#### 面试话术

> 卡顿定位我会先看慢帧发生在哪个场景，然后用 Perfetto 把主线程、RenderThread、GPU 和 Binder 放在一起看。60Hz 只有 16.7ms，120Hz 更紧。常见问题是主线程长任务、列表绑定过重、图片解码、布局多次 measure、GC 或锁竞争。优化后要用掉帧率、慢帧比例、P95 帧耗时验证。

### 15. 内存泄漏、OOM 和内存抖动如何处理？

#### 详细答案

要区分三类问题：

| 问题 | 特征 | 例子 |
| --- | --- | --- |
| 内存泄漏 | 退出页面后对象仍被引用 | Activity 被单例持有 |
| OOM | 内存峰值超过限制 | 大图、列表缓存、一次性加载 |
| 内存抖动 | 短时间大量分配回收 | onDraw/new 对象、列表频繁创建 |

常见泄漏：

- 静态变量持有 Activity/View。
- Handler/Runnable 延迟任务未取消。
- BroadcastReceiver、listener、callback 未注销。
- Coroutine/Flow 超出生命周期收集。
- Dialog/PopupWindow 持有旧 Activity。
- WebView、MapView、播放器未释放。
- Flutter 混合栈里 Plugin、PlatformView、Texture、Engine 泄漏。

工具：

- LeakCanary。
- Android Studio Memory Profiler。
- heap dump + dominator tree。
- native memory 用 heapprofd、malloc debug、Perfetto。

治理：

- 使用 applicationContext 替代 Activity context，前提是不需要 UI。
- 生命周期内注册，生命周期内注销。
- 图片按展示尺寸加载。
- LruCache 设置上限。
- 对大对象使用流式处理。
- 页面退出后做泄漏回归。

#### 面试话术

> 内存问题我会先区分泄漏、OOM 和抖动。泄漏看对象退出页面后是否仍可达，OOM 看峰值和大对象，抖动看短时间分配回收。Android 里常见是静态引用、Handler、listener、WebView、播放器和协程生命周期不匹配。工具上用 LeakCanary 和 Memory Profiler，必要时看 native heap。修复后要跑重复进入退出页面的回归，而不是只看代码觉得释放了。

### 16. 包体积优化怎么做？

#### 详细答案

包体积优化先用 APK Analyzer 或 bundle 分析拆分来源：

- dex 代码。
- native so。
- res 资源。
- assets。
- 图片和字体。
- 第三方 SDK。

优化手段：

- R8 shrink/obfuscate/optimize。
- resource shrink。
- WebP/AVIF、矢量图、图片按密度清理。
- App Bundle 按 ABI、语言、屏幕密度拆分。
- 移除无用 so 和重复 SDK。
- 动态特性模块按需下载。
- 资源命名和扫描治理。
- 字体和模型文件按需下发。

#### 面试话术

> 包体积我会先用 APK Analyzer 拆来源，不会盲目压缩图片。代码层用 R8 和资源 shrink，native 层看 ABI 和重复 so，资源层清理无用图片、语言包和密度资源。App Bundle 能利用 ABI、语言、密度拆分。大模型、字体、地图包这类资源尽量按需下发，并且在 CI 里做包体积 diff 门禁。

## 板块五：后台任务、系统组件与 IPC

### 17. WorkManager、Service、AlarmManager 怎么选？

#### 详细答案

| 方案 | 适合场景 |
| --- | --- |
| WorkManager | 可延迟、需要保证最终执行的后台任务 |
| Foreground Service | 用户可感知、正在进行、需要持续运行的任务 |
| AlarmManager | 精确时间触发，闹钟/日历类 |
| JobScheduler | 系统调度后台任务，WorkManager 底层可能使用 |

WorkManager 适合日志上传、数据同步、图片压缩等可延迟任务。它支持约束条件，比如网络、电量、充电状态，也支持重试和链式任务。

Foreground Service 必须有用户可见通知，适合导航、音频、运动记录等用户明确感知的任务。Android 新版本对后台启动前台服务限制越来越严格，需要关注权限和类型声明。

#### 面试话术

> 后台任务我会按“是否用户可感知、是否要求准时、是否可延迟”来选。可延迟且要保证最终执行，用 WorkManager；用户正在感知的持续任务，用 Foreground Service；闹钟日历这种精确时间，用 AlarmManager。新版本 Android 对后台启动和前台服务限制更严格，所以不能把 Service 当万能后台线程。

### 18. Binder/IPC 的原理和常见问题

#### 详细答案

Binder 是 Android 主要 IPC 机制。上层 AIDL、Service、ContentProvider、系统服务很多都基于 Binder。

核心特点：

- 客户端通过代理对象调用远端服务。
- 调用会跨进程，涉及 Binder 线程池。
- 传输数据需要序列化。
- 大对象传输会有大小限制和性能成本。
- 远端死亡需要 DeathRecipient 或重连机制。

常见问题：

- 主线程发起耗时 Binder 调用导致卡顿/ANR。
- 大 Bundle/Intent 导致 `TransactionTooLargeException`。
- 远端服务死亡没有处理。
- Binder 线程池被阻塞。
- 回调跨进程频率过高。

#### 面试话术

> Binder 调用看起来像本地方法，但本质是跨进程 IPC，有线程切换、序列化和远端执行成本。所以我会避免主线程做不可控 Binder 调用，大数据不通过 Intent/Bundle 传，改用文件、URI 或共享存储引用。对重要远端服务要处理 binder died 和重连，高频回调要合并或降频。

### 19. BroadcastReceiver、ContentProvider、Activity/Fragment 生命周期有哪些坑？

#### 详细答案

BroadcastReceiver：

- `onReceive` 时间很短，不能做长任务。
- 长任务交给 WorkManager 或 Service。
- 动态注册必须注销。
- Android 新版本对隐式广播限制较多。

ContentProvider：

- 启动早于 Application 某些逻辑，第三方 SDK 可能通过 Provider 提前初始化。
- 查询不能在主线程做重 IO。
- 跨进程访问要考虑权限。

Activity/Fragment：

- Fragment view 生命周期和 Fragment 生命周期不同。
- ViewBinding 要在 `onDestroyView` 清空。
- 不要在 `onCreateView` 或 `onResume` 重复注册未注销 listener。
- 异步回调回来时页面可能已销毁。

#### 面试话术

> Android 组件坑很多都和生命周期有关。Receiver 要快进快出，长任务交给 WorkManager；ContentProvider 可能很早初始化，不能让它隐式拖慢启动；Fragment 要区分 Fragment 生命周期和 view 生命周期，binding、adapter、listener 要在 onDestroyView 清理。异步回调回来时必须判断当前生命周期和状态。

## 板块六：网络、存储与安全

### 20. 网络层怎么设计？缓存、重试和错误如何处理？

#### 详细答案

网络层常见分层：

```text
API Service
  -> RemoteDataSource
  -> Repository
  -> UseCase/ViewModel
```

设计点：

- API 层只关心 HTTP 和 DTO。
- RemoteDataSource 做请求和基础解析。
- Repository 做缓存、错误映射、数据合并。
- 业务错误码转换为 domain error。
- 重试要按错误类型，不能所有请求无脑重试。
- 提交类接口要幂等 key。
- Token 刷新要防止并发刷新风暴。
- 网络日志脱敏。

缓存策略：

- HTTP cache：适合标准缓存头。
- Room cache：适合业务可查询数据。
- Memory cache：适合短期热点。
- Stale-while-revalidate：先展示旧数据，再后台刷新。

#### 面试话术

> 网络层我会把 HTTP 细节和业务语义分开。API 层返回 DTO，Repository 负责缓存、合并和错误映射。重试必须按错误类型，比如网络抖动可重试，参数错误不能重试，提交类接口要有幂等 key。缓存上可以 HTTP cache、Room 和内存缓存组合，资产这类页面可以先展示本地快照，再后台刷新。

### 21. DataStore、Room、SharedPreferences 如何选？

#### 详细答案

| 方案 | 适合场景 |
| --- | --- |
| DataStore Preferences | 简单 key-value，异步、Flow 支持 |
| DataStore Proto | 类型安全配置、结构化小数据 |
| Room | 结构化关系数据、查询、事务 |
| SharedPreferences | 老项目存量，简单配置，但不适合复杂异步场景 |

DataStore 比 SharedPreferences 更适合现代异步读取和 Flow 观察。Room 适合资产、订单、消息、缓存表等结构化数据。

安全数据：

- token、私钥、敏感配置不能明文存储。
- 使用 Android Keystore 管理密钥。
- 加密存储要考虑备份、迁移、Root 风险和设备绑定。

#### 面试话术

> 简单配置我倾向 DataStore，结构化数据用 Room。DataStore 有异步和 Flow 体验，Proto DataStore 还能提供类型安全。SharedPreferences 在老项目里常见，但新功能我会谨慎使用。敏感数据不能只靠本地加密自我安慰，密钥要进 Keystore，还要考虑备份、迁移、Root 和服务端风控。

### 22. Android 安全与隐私合规怎么做？

#### 详细答案

安全分层：

| 层 | 关注点 |
| --- | --- |
| 传输 | HTTPS、证书校验、必要时 pinning |
| 存储 | Keystore、加密、最小化落盘 |
| 日志 | 脱敏、禁止 token/私钥/完整地址 |
| 权限 | 最小权限、运行时权限、权限降级 |
| WebView | JSBridge 白名单、域名校验、文件访问限制 |
| 反编译 | R8 混淆、完整性校验、风控 |
| 业务 | 交易确认、幂等、风控、审计 |

WebView/JSBridge 特别容易被追问：

- JSBridge 方法白名单。
- 校验 origin/domain。
- 高风险接口二次确认。
- 不暴露任意 native 能力。
- 关闭不必要文件访问。

#### 面试话术

> Android 安全我会按传输、存储、日志、权限、WebView 和业务风控分层。客户端不能单独保证绝对安全，但要做到最小权限、敏感数据不明文、不打敏感日志、JSBridge 白名单和域名校验。资金类业务还要靠服务端风控、幂等、二次确认和审计，不能只依赖客户端判断。

## 板块七：工程化、Gradle、测试与线上治理

### 23. Android 组件化/模块化怎么设计？

#### 详细答案

模块化目标：

- 降低耦合。
- 提升构建速度。
- 支持多人协作。
- 支持独立测试和灰度。

常见模块：

```text
app
core:network
core:database
core:ui
core:analytics
feature:asset:api
feature:asset:impl
feature:trade:api
feature:trade:impl
```

依赖原则：

- feature 之间不依赖 impl。
- 跨模块通信走 api、路由、事件或服务接口。
- core 不反向依赖 feature。
- app/shell 负责装配。
- 公共模块不能变成垃圾桶。

依赖冲突治理：

- 使用 Gradle version catalog 或统一 BOM。
- 锁定 Kotlin、AGP、Compose Compiler、Hilt 等版本。
- CI 检查依赖图和重复依赖。
- 禁止业务模块直接依赖另一个业务 impl。

#### 面试话术

> 组件化我会控制依赖方向。业务模块拆 api 和 impl，其他模块只能依赖 api，真正实现由 app 或 shell 装配。跨模块跳转走统一路由，跨模块能力走接口或服务注册。公共 core 要按能力拆，不能变成大杂烩。依赖版本用 version catalog/BOM 统一，CI 检查依赖图，避免业务 impl 互相引用。

### 24. Gradle 构建速度怎么优化？

#### 详细答案

构建优化先量化：

- clean build。
- incremental build。
- assembleDebug。
- unit test。
- configuration time。
- task execution time。

优化手段：

- 开启 Gradle build cache。
- 使用 configuration cache，前提是插件兼容。
- 减少模块间不必要的 api 依赖，优先 implementation。
- 避免 buildSrc 频繁变更导致全量失效，可用 convention plugins。
- KSP 优先于 KAPT，减少注解处理成本。
- 依赖版本统一，减少冲突解析。
- CI 缓存 Gradle、Android SDK、Kotlin daemon。
- 拆分大模块，但不要过度模块化导致配置成本上升。

#### 面试话术

> 构建优化我会先看 Build Scan 或 Gradle profile，区分配置阶段和执行阶段。配置慢就看插件、buildSrc、configuration cache；执行慢就看注解处理、资源处理、Kotlin 编译和模块依赖。依赖上尽量用 implementation 降低 ABI 扩散，注解处理能用 KSP 就不用 KAPT。CI 里缓存 Gradle 和 SDK，并把构建耗时作为趋势监控。

### 25. Android 测试体系如何搭建？

#### 详细答案

测试金字塔：

| 类型 | 覆盖 |
| --- | --- |
| Unit Test | ViewModel、UseCase、Repository 纯逻辑 |
| Robolectric | 部分 Android framework 行为 |
| Instrumentation Test | 真机/模拟器上的组件和集成 |
| UI Test | Espresso、Compose UI Test |
| Contract Test | 端云接口、schema、业务规则 |
| Snapshot/Golden | UI 渲染回归 |

重点：

- ViewModel 测 UI state 转换。
- Repository 用 fake data source 测缓存和错误。
- 协程测试使用 test dispatcher。
- Flow 测试可用 Turbine。
- Compose 测试用 semantic node。
- 资金类业务补充边界值、精度、幂等和权限测试。

#### 面试话术

> Android 测试我会把纯逻辑尽量放到 JVM 单测里，速度快、稳定。ViewModel 测状态转换，Repository 测缓存和错误映射，UI 用 Espresso 或 Compose Test 覆盖关键路径。协程和 Flow 要用 test dispatcher 和可控时间。对资产交易这类业务，我会额外加 contract test 和边界值测试，比如金额精度、币种、权限失败、重复提交。

### 26. 线上 Crash、ANR、性能监控闭环怎么做？

#### 详细答案

完整闭环：

```text
Collect
  -> Symbolicate / Deobfuscate
  -> Aggregate
  -> Prioritize
  -> Assign Owner
  -> Fix
  -> Gray Release
  -> Verify
  -> Prevent
```

关键治理：

- R8 mapping、native symbols、Flutter symbols、dSYM 必须随版本上传。
- Crash 按版本、设备、OS、页面、堆栈聚类。
- ANR 看类型和主线程堆栈。
- 性能看启动、卡顿、内存、耗电、网络。
- 资产和交易异常要关联 TraceId 和服务端日志。
- 修复后用灰度验证，观察 crash-free、ANR rate、慢帧率。
- 高发问题沉淀成 lint、测试或发布门禁。

#### 面试话术

> 线上治理我会把符号化、聚类、优先级和防复发串起来。没有 mapping 和 native symbols 的 crash 基本很难高效定位，所以符号上传必须进 CI。问题按影响用户数、发生率、业务风险排序，修复后灰度观察 crash-free、ANR rate 和性能指标。最终还要把问题沉淀成测试、lint、监控或发布门禁。

## 板块八：Android 端侧 AI 集成追问

### 27. Android 中集成端侧 AI 模型怎么设计？

#### 详细答案

Android 端侧 AI 要先看任务：

- 图片分类/检测/OCR。
- 语音识别。
- embedding/语义检索。
- 小模型意图识别。
- 本地 RAG。

技术选择：

| 方案 | 场景 |
| --- | --- |
| LiteRT/TensorFlow Lite | 常见移动端模型推理 |
| ONNX Runtime Mobile | ONNX 模型跨平台 |
| ML Kit | OCR、条码、人脸等成熟能力 |
| MediaPipe | 视觉、音频、多模态 pipeline |
| llama.cpp/自研 C++ runtime | 端侧 LLM，小心包体积和内存 |

Android 设计：

- 模型按需下载或内置，做版本和完整性校验。
- 推理放后台线程，不阻塞主线程。
- 输入预处理和输出后处理尽量在 native/runtime 层完成。
- 使用 NNAPI/GPU delegate 时要做设备兼容和降级。
- 记录加载耗时、推理耗时、内存峰值、失败率。
- 隐私数据优先端侧处理，日志脱敏。

#### 面试话术

> Android 端侧 AI 我会先根据任务选 runtime。视觉轻模型可以 LiteRT 或 ML Kit，ONNX 模型用 ONNX Runtime Mobile，小型 LLM 才考虑 C++ runtime。工程上重点不是跑通一次，而是模型版本、按需下载、完整性校验、后台线程、内存峰值、delegate 兼容和降级。推理结果也要接入业务校验，不能让模型输出直接驱动高风险动作。

## 高频追问清单

1. `viewModelScope` 为什么不会泄漏？
   - 它和 ViewModel 生命周期绑定，ViewModel cleared 时取消协程。但如果协程里持有 Activity/View 或交给全局单例，仍然可能泄漏。

2. `repeatOnLifecycle` 和普通 `launchWhenStarted` 有什么区别？
   - 推荐用 `repeatOnLifecycle` 在目标状态进入/退出时启动和取消收集，更适合 Flow 生命周期治理。

3. 为什么不能在主线程做看起来很快的 IO？
   - IO 延迟不可控，低端机、闪存压力、锁竞争时会放大成卡顿或 ANR。

4. 如何证明启动优化有效？
   - 明确冷/温/热启动口径，用 Perfetto 和线上埋点看 P50/P95，对比同设备档位和同版本分桶。

5. 为什么 `notifyDataSetChanged()` 不好？
   - 它让 RecyclerView 失去精确变更信息，影响动画、复用和局部刷新，高频场景会放大卡顿。

6. Compose 和 XML/View 谁性能更好？
   - 不能绝对比较。Compose 声明式开发效率高，但要理解重组和稳定性；传统 View 成熟可控。关键是状态粒度、布局复杂度和工具定位。

7. Android 安全能不能只靠客户端？
   - 不能。客户端要做最小权限、加密、脱敏、完整性和交互确认，但资金和权限最终要由服务端风控与审计兜底。

## 参考资料

- [Guide to app architecture](https://developer.android.com/topic/architecture)
- [UI layer](https://developer.android.com/topic/architecture/ui-layer)
- [Data layer](https://developer.android.com/topic/architecture/data-layer)
- [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)
- [Kotlin coroutines on Android](https://developer.android.com/kotlin/coroutines)
- [Repeat work with lifecycle-aware coroutines](https://developer.android.com/topic/libraries/architecture/coroutines)
- [StateFlow and SharedFlow](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow)
- [Dependency injection with Hilt](https://developer.android.com/training/dependency-injection/hilt-android)
- [App Startup](https://developer.android.com/topic/libraries/app-startup)
- [App startup time](https://developer.android.com/topic/performance/vitals/launch-time)
- [Diagnose ANRs](https://developer.android.com/topic/performance/vitals/anr)
- [JankStats](https://developer.android.com/topic/performance/jankstats)
- [Inspect your app's memory usage](https://developer.android.com/studio/profile/memory-profiler)
- [Paging 3 overview](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
- [Room](https://developer.android.com/training/data-storage/room)
- [DataStore](https://developer.android.com/topic/libraries/architecture/datastore)
- [Background work overview](https://developer.android.com/develop/background-work/background-tasks)
- [Modularization guide](https://developer.android.com/topic/modularization)
- [Optimize your build speed](https://developer.android.com/build/optimize-your-build)
- [Test apps on Android](https://developer.android.com/training/testing)
- [Security best practices](https://developer.android.com/privacy-and-security/security-best-practices)


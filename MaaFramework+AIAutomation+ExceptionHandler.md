玩星布谷地用到了 MaaPetit，想知道它底下的 MaaFramework 是怎么工作的，以及除了游戏还能拿来做什么。后面顺着聊到 AI 怎么参与进来，还有哪些软件工程的老概念可以直接拿来用。和 ok-script 的对比、license 在 [OpenSourceLicense+MaaFramework+OkScript.md](OpenSourceLicense+MaaFramework+OkScript.md)。

# 整体流程

截图 → 识别 → 判断 → 模拟键鼠，然后循环。

任务用 JSON pipeline 写，每个节点是：看到什么（recognition）→ 做什么（action）→ 接下来可能看到什么（next）。复杂逻辑用 Python 写成 custom action / custom recognition。

# 流程是一个有限状态机

recognition 就是 if：看到了某个东西。action 就是 then：干什么。A 的 action 干完之后，要么结束，要么去 next 里的某个节点，要么出错。

![节点 A 做完动作后能去哪里](images/maa-node-transition.svg)

1. A 的动作做完，截一张图。
2. 按 next 的顺序挨个对。像节点 1 就进节点 1，后面的不再看。
3. 哪个都不像，就重新拍一张，从头再对一遍。
4. 一直都不像，到了 timeout（默认 20 秒），走 on_error。动作本身失败也走 on_error。

进了节点 1 以后，把节点 1 当成新的 A，同样的过程再来一遍。

| 状态机 | pipeline |
|---|---|
| 状态 | 节点 |
| 进入条件 | recognition，写在目标节点上 |
| 进入后做什么 | action |
| 能转去哪些状态 | next |
| 出错转去哪 | on_error |
| 结束 | next 是空的 |

几个容易出错的地方：

- next 的顺序就是优先级。弹窗、报错这类会挡路的放前面。
- 没写进 next 的节点，画面再像也不会去。
- 点击成功只代表点出去了，页面有没有变，要靠下一个节点认出来。
- next 空了就结束，但事情不一定办成了。最后放一个识别成功画面的节点。
- 计数、去重、记住处理到第几条，这些用 Python 写。

# 输入：能识别什么

原始输入就是一张截图。

| 识别方式 | 用来做什么 |
|---|---|
| OCR | 认字，并给出位置 |
| 模板匹配 | 找一张小图在不在、在哪 |
| 颜色匹配 | 找某种颜色 |
| 神经网络分类 / 检测 | 认形状会变的东西，要自己准备模型 |
| Custom | 用 Python 自己写 |

声音、文件、网页数据不在里面，需要的话自己用 Python 补。

# 输出：能控制什么

- 鼠标 / 触屏：点击、长按、滑动、滚轮
- 键盘：按键、输入文字
- 应用：打开、关闭
- 运行别的程序、执行自定义 Python

不同平台支持的动作不完全一样。

# 截图和 ROI

顺序是先截整个窗口，再在划定的区域里找：

1. 截整个窗口，比如 1920×1080
2. 等比缩小，默认短边缩到 720，变成 1280×720
3. 只看 ROI（region of interest，感兴趣区域）
4. 在 ROI 里找图、找颜色或 OCR
5. 把坐标换算回真实窗口，再点击

MaaPetit 里的例子：

```json
"MaaPetit_StartGame_UpdateTitle": {
  "recognition": "OCR",
  "roi": [480, 230, 320, 60],
  "expected": "发现新版本|發現新版本"
}
```

roi 的四个数是左边距、上边距、宽、高，按缩小后的图算。不写 roi 就是找整张图。划小了更快，也不容易认错；位置会变的东西要划大一点。

## 分辨率

要固定的是比例，不是分辨率。

| 情况 | 结果 |
|---|---|
| 1080p、2K、4K，都是 16:9 | 都缩成 1280×720，坐标基本通用 |
| 16:10 | 缩成 1152×720，靠右或居中的东西位置会变，要另外适配 |
| 随便拉大小的普通窗口 | 按钮会重新排列，坐标容易失效，运行前先把窗口调成固定大小 |

模板匹配默认不适应大小，小图标要从缩小后的 720p 图里裁，不能从 4K 原图裁。

# 换 OCR 模型

OCR 模型是单独的三个文件，pipeline 里只写要找什么字，不管背后是哪个模型。

| 文件 | 作用 |
|---|---|
| `det.onnx` | 找出哪里有字 |
| `rec.onnx` | 认出是什么字 |
| `keys.txt` | 字表 |

PaddleOCR 系列的新版转成 ONNX 后，三个文件一起换。完全不同的模型（比如能看图的大模型）要写成 custom recognition 接进去。换完要重新测一遍流程。

MaaPetit 自带的（在 `resource/model/ocr/`）不要直接换，它会检查文件完整性，更新时也会覆盖。

# 沿白线走的原理

学名是视觉伺服（visual servoing），用画面做反馈的闭环控制：看线 → 算偏了多少 → 修正 → 走一小步 → 再看。下面是 MaaPetit 砍树的做法。

1. 镜头压到最低头，接近俯视。角色固定在画面里的同一点，所以“偏了多少”就是线离这个点多少像素。
2. 找白线的像素。传统视觉看三点：HSV 颜色够白够亮，用白顶帽变换（white top-hat）只留窄的亮条，两边是深色土路。另外跑一个语义分割网络，把两种方法的结果合起来。
3. 把像素拟合成直线，做法接近 RANSAC，得到横向偏移和角度偏差。
4. 角度歪了就转镜头，位置偏了就按 A/D。偏得越多按得越久，偏得很少就不管。这是比例控制（PID 里的 P）加死区。

要深色地面，是因为它按三条线来对：白线在中间，两边的暗色是另外两条。这样能排除白椅子、白墙这些东西。

屏幕边上还有一条平行的白线，正常不会认错。它只在人物左右各 170 像素里找，而且离脚近的优先。脚下的线被树冠挡住时才可能认错。

## 侧向平移

路和人不变，镜头转 90 度，对着树。白线在画面里变成横的，用 A/D 前进，用 W/S 修正。

树冠在画面里总是在树干上方。朝前走时，前一棵的树冠会挡住后一棵的砍树点，转过去就不挡了。

走了多远是靠比较前后两张图、看地面滑了多少像素算出来的，叫视觉里程计（visual odometry），用的方法是相位相关（phase correlation）。

# 设计一个任务要想清楚的

1. 从哪个画面开始
2. 每一步看到什么、点什么
3. 可能冒出什么意外（广告、登录过期、超时）
4. 看到什么才算成功

付款、发消息、删除这类不能撤回的，停在最后一步自己点。

# 游戏以外

官方列表里的应用几乎都是游戏。比较接近的是官方的 MaaMCP，让 AI 直接操作手机和电脑。

适合的场景：没有导出功能的老软件、只有手机 App 的服务、每天重复的签到和查询、把 App 里的数字抄进表格。

网页优先用 Playwright，能读到控件的桌面软件优先用 pywinauto，读不到再用 MaaFramework 识图。

## 为什么识图放最后

| | 原理 |
|---|---|
| Playwright | 通过调试协议（Chrome 是 CDP）连上浏览器，直接读 DOM，按名字找按钮 |
| pywinauto | 读 Windows 的控件树，走 UI Automation 或 Win32 接口 |
| MaaFramework | 从截图的像素反推 |

前两个是软件自己给的信息，按钮挪位置、换颜色一般不影响，找不到会报错。识图可能认错了还继续点，而且误差会累积：每步 99% 准，连做 50 步，全对的概率约 60%。

游戏和自己画界面的软件读不到控件，只能识图。

# AI 参与自动化的三种方式

| 方式 | 项目 | 特点 |
|---|---|---|
| AI 每一步都看着点 | [browser-use](https://github.com/browser-use/browser-use)、[Windows-MCP](https://github.com/CursorTouch/Windows-MCP)、[Midscene](https://github.com/web-infra-dev/midscene) | 灵活，慢，贵。适合一次性的任务 |
| AI 写脚本，坏了 AI 修 | [Playwright Test Agents](https://playwright.dev/docs/test-agents)、[UiPath Healing Agent](https://docs.uipath.com/agents/automation-cloud/latest/user-guide-ha/what-is-healing-agent) | 比较成熟，主要用在网页测试和企业 |
| AI 做一遍，存成可重放的流程 | [Stagehand](https://docs.stagehand.dev/v3/best-practices/caching)、[workflow-use](https://github.com/browser-use/workflow-use) | workflow-use 写明了不要用于正式环境 |

# 把 AI 当 exception handler

原来的流程是哪个都不像就重试，重试完还不像就报 error。改成在这个点去喊 AI，让 AI 做 reasoning。平时还是脚本在跑，不是从头到尾用 AI。

![卡住时才叫 AI](images/maa-ai-fallback.svg)

卡住的时候一般是这四种情况：

| 情况 | AI 该选什么 |
|---|---|
| 是物品 2，换了样子 | 去节点 2 |
| 有弹窗挡着 | 关掉，再看一遍 |
| 还在加载 | 再等等 |
| 没见过的物品 3 | 停下叫人 |

## 在 MaaFramework 里怎么接

1. 节点 A 的 on_error 指向一个“问 AI”节点。
2. 这个节点是 custom action，把截图、刚才在做什么、有哪些选项发给 AI。
3. AI 只回答选哪个。
4. Python 用 `context.override_next()` 改掉下一步。

这个还没有实际做过，只确认了接口是有的。

## 规则

1. 能用固定规则解决的，不叫 AI。
2. 卡住先分类。软件没响应就重试，看不懂画面才叫 AI，数据本身缺了就找人。
3. AI 只能从给的选项里选，权限也限定死。
4. AI 选完，用固定规则检查结果，不用另一个 AI 打分。
5. 处理完马上回到固定流程。
6. 同一种情况反复出现，就写成新规则，比如把新图存成模板，下次脚本自己就认得。
7. 同一处问两次还不行就停。不能撤回的操作也停下来找人。

管不到的情况：脚本把物品 3 错认成物品 1，它会直接走下去，AI 没有机会参与。所以关键步骤后面要再检查一次，看是不是真的到了该到的画面。

# 读文章：Your AI Agent Is Slowly Turning Into a DAG

[原文](https://enterprisecontextmanagement.substack.com/p/your-ai-agent-is-slowly-turning-into)，Emanuele Melis，2026-08-26。

看 MaaFramework 的 pipeline 时想到，重试完还是哪个都不像，可以不报 error，去喊 AI 做 reasoning。想看看前人是怎么做的，就找到了这篇。

## DAG

Directed Acyclic /ˌeɪˈsaɪklɪk/ Graph，有向无环图。边有方向，顺着走不会回到走过的点。拓扑排序就是给 DAG 排出执行顺序。工程里常用来表示固定的工作流，节点是步骤，边是依赖关系。

状态机可以有环，比如关掉弹窗再看一遍，DAG 不行。

标题的意思是：agent 跑多了，每次都按同样的顺序调同样的工具，这条路就可以写成固定流程，不用每步都问 AI。

## 三层结构

1. Deterministic backbone：固定流程走正常路，管顺序、重试、状态、权限。
2. Agentic exception path：规则处理不了的交给 AI，处理完把控制权还给固定流程。这里的 exception 不只是报错，也包括输入对不上格式、信息不全、两边数据冲突。
3. Human escalation boundary：信息还是不够，或者风险太大，就找人。

## 两种起步方式

| | 做法 | 适合 | 风险 |
|---|---|---|---|
| Agent-first | 先全交给 AI，再把稳定的部分抽成代码 | 流程还没摸清楚 | 一直往 prompt 里加东西，没人去抽 |
| Tool-first | 先写固定流程，代码处理不了的地方才加 AI | 流程已经清楚，或者要求可靠 | 还没弄懂流程就写死了 |

两种最后会走到同一个结构。在 MaaFramework 里加 AI 属于 tool-first。

## 要不要用 AI，看四个问题

1. 路径能预测吗？能就写成固定流程。
2. 结果能用规则检查吗？能就用代码检查。
3. 代码够用吗？够用就不调 AI。
4. AI 这一段有边界吗？能用哪些工具、什么时候交回控制权、什么时候找人，都要写明。

## 读完之后的理解

作者没有说 agentic system 变成 deterministic workflow 是坏事，他是认可的，原文说这是 useful progress。他担心的是路已经走熟了，还一直让 AI 管每一步。

LLM 的 sweet spot 在 the edge of the code，也就是代码不好处理的地方。一开始很难把所有东西都 formalize，因为 the team don't know what they don't know。

Agent-first：先让 agent 做所有事，然后会发现有些过程一直在重复。要看 trace（每次运行实际调了什么工具、什么顺序），prompt 只能当线索。找到固定的 trace，就写成 deterministic workflow，不要继续留在 prompt 里。

Tool-first：从工具开始写固定代码。实际场景通常比团队一开始想的多，想用代码处理所有 corner case，规则会越堆越多，很难维护。写不下去的那个点就是该放 LLM 的地方，它处理完再交回给代码。

Validation：能用固定规则检查的，就用固定规则，不要再找一个 LLM 来查，那样只会多一层随机性。要判断意思对不对、内容全不全的时候，才适合用 LLM 检查。

三层结构那张图这样看：

1. 蓝色的固定流程跑完，到菱形判断。
2. 正常就走绿线，回到开头等下一次。
3. 有例外就走橙线给 AI，AI 处理不了再给人，人处理完回到固定流程。

图里没画 AI 处理完直接回固定流程的线，正文里是有这一步的。

# 读文章：Ironies of Automation

[解读](https://blog.acolyer.org/2020/01/08/ironies-of-automation/)，Adrian Colyer，2020-01-08。原论文是 Bainbridge 1983 年写的，讲工厂里的自动控制系统。

上一篇对“什么时候找人”写得很少，这篇专门讲人接手会有什么问题。

## 讽刺在哪

越自动化，越需要更熟练的 operator。简单的情况机器自己处理了，轮到人的都是最难的。可是技能不用就会退化，平时又没有机会练。

## 靠人盯着不行

人盯着一个几乎没变化的东西，最多坚持半小时左右，所以要有报警器。报警器自己也可能坏，所以可能还要 alarms for alarms。

自动控制会一直补偿，把变坏的过程藏起来，等看出来已经控制不住了。比如车胎慢慢漏气，车往右偏，系统一直悄悄往左修正。

Graceful degradation（优雅降级）：坏了一部分，系统不整个垮掉，降低水平继续跑。文章认为自动系统不该追求这个，因为人会发现不了它坏了，应该 fail obviously，坏得明显。做软件可以降级，但降级时要报警。

## 怎么办

1. 每个班次让人手动操作一小段时间。
2. 做不到就用模拟器练。模拟器也有盲区：没想到的故障没法模拟；想到了但没发生过的，也不一定知道系统会怎么反应。所以要练的是用已知信息解决问题。
3. 人要一直知道机器在管哪些事、怎么管的。

越成功、越少需要人插手的系统，可能越要花钱训练人。

## 信息怎么显示

这里的 display 是屏幕上的一个画面，可以当成一个页面，不是指显示器。

- 做一个决定需要的信息，放在同一个画面里，不要来回翻页。
- 别的部分出了异常，不用翻页也要能看到。
- 不能从别的信息推出来的，要有一个地方一直显示。比如油量不能从车速推出来，所以两个都要一直显示。

# 跟 exception handler 同一级的老概念

这些词可以当咒语用：跟 AI 说出名字，它就知道对应的整套设计，不用逐条解释。

## 流程怎么走

| 概念 | 定义 | 用在 AI 自动化里 |
|---|---|---|
| State machine 状态机 | 有限的状态，加上明确的转移条件 | 限定 AI 只能走这几条路 |
| Chain of responsibility 责任链 | 请求沿一串处理者往下传，直到有一个能处理 | 脚本 → 小模型 → 大模型 → 人 |
| Just-in-time (JIT) compilation 即时编译 | 运行时把常走的代码编译成机器码 | 走熟的流程固化成脚本，见下面 |
| Adapter 适配器 | 把外部接口转成内部统一的接口 | 换模型、换 OCR 时不动业务逻辑 |

## 出错怎么办

| 概念 | 定义 | 用在 AI 自动化里 |
|---|---|---|
| Timeout 超时 | 外部调用不能无限等 | 等画面、等 AI 回复都要设上限 |
| Fail fast 快速失败 | 注定要失败的尽早报错 | 没登录就直接停，不要跑到一半 |
| Fallback 兜底方案 | 主方案不行时的备用 | AI 用不了就转人工 |
| Circuit breaker 熔断器 | 失败到阈值就停止调用，冷却后放少量请求试探 | 防止一直重试烧钱 |
| Idempotency 幂等 | 执行多次，效果等同于一次 | 重试时不会重复下单 |
| Checkpoint 检查点 | 把中间状态存下来，故障后从那里恢复 | 第 37 步挂了，从 37 接着跑 |
| Dead letter queue (DLQ) 死信队列 | 多次失败的消息移到单独的队列 | 不卡住其他任务，之后集中看 |
| Bulkhead 舱壁隔离 | 把资源分隔开，一处出问题不影响别处 | 一个任务卡死，不拖累其他任务 |

## 怎么限制和检查 AI

| 概念 | 定义 | 用在 AI 自动化里 |
|---|---|---|
| Least privilege 最小权限 | 只给完成任务够用的权限 | 防止误碰跟任务没关系的东西，减少风险敞口（blast radius） |
| Design by contract 契约式设计 | 写明前置条件、后置条件和不变量 | AI 说做完了不算，后置条件通过才算 |
| Dry run 试运行 | 走完整逻辑，不产生真实的副作用 | 先看它打算做什么，再执行 |
| Shadow mode 影子模式 | 新系统接真实输入，输出只记录和对比，不生效 | 新版先跟旧版并行一段时间 |
| Governor 限速器 | 限制自动化执行危险操作的速度 | 删 500 个文件时限制每分钟删几个，留出喊停的时间 |
| Human-in-the-loop (HITL) 人工介入 | 关键步骤要人确认 | 付款、发送、删除之前停下 |
| Escalation 升级处理 | 处理不了就往上交 | AI 拿不准就找人 |

Dry run 是单次执行之前看计划，shadow mode 是一段时间内跟现有系统并行对比。

## JIT

- 解释执行（interpretation）：运行时逐条解释，启动快，反复执行时慢。
- 提前编译（ahead-of-time, AOT）：运行前全部编译成机器码，跑得快。
- JIT：先解释执行，统计哪些代码跑得最多（hot path），只把这部分编译成机器码并缓存。编译时的假设不成立了，就退回解释执行，叫去优化（deoptimization）。Java 的 HotSpot 和 JavaScript 的 V8 都是这样。

| JIT | AI 自动化 |
|---|---|
| 解释执行 | AI 每步看屏幕、推理 |
| 发现 hot path | 同一个流程反复成功 |
| 编译并缓存 | 固化成脚本 |
| 去优化 | 界面改版，脚本失效，退回 AI |

## 怎么跟 AI 说

场景 + 概念 + 担心什么：

> Build a tool that downloads my bills every month. Use a state machine for the main flow. For unknown screens, use a chain of responsibility, with human escalation as the last step. Make each download idempotent. Add a circuit breaker that stops after 3 failures in a row. Start with a dry run.

不知道该用哪个的时候：

> Is there an existing software engineering pattern for this problem? What is it called? Which ones would be over-engineering for my case?

小工具先用 state machine、idempotency、design by contract、dry run 这四个，其他的遇到问题再加。

# 推荐阅读

先看第一篇，其他的按需要看。

| 读什么 | 讲什么 |
|---|---|
| [Your AI Agent Is Slowly Turning Into a DAG](https://enterprisecontextmanagement.substack.com/p/your-ai-agent-is-slowly-turning-into) | 三层结构：固定流程走正常路，AI 处理例外，人兜底。个人经验文章，约 2700 词 |
| [Business Exception vs Application Exception](https://docs.uipath.com/orchestrator/automation-cloud/latest/user-guide/business-exception-vs-application-exception) | UiPath 文档。技术故障可以重试，数据缺了重试没用，要通知人 |
| [Ironies of Automation 解读](https://blog.acolyer.org/2020/01/08/ironies-of-automation/) | 原论文是 1983 年的。自动化越成功，人越生疏，最难的情况又偏偏要人来接手；系统坏了要坏得明显 |
| [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html) | Martin Fowler 讲熔断器的短文 |
| [Agentic Compilation](https://arxiv.org/html/2604.09718v2) 3.4 节 | 把 LLM 只当 exception handler。自动重新编译还列在未来工作里 |
| [AgentRR](https://arxiv.org/abs/2505.17716) | 把成功的经验录下来再重放，重放时做检查。看摘要就够 |

书：

- 《Release It!》（中文版《发布！》），Michael Nygard，看第二版。讲软件上线后为什么会崩、怎么设计才扛得住。只看稳定性模式（stability patterns）那章，timeout、circuit breaker、bulkhead、fail fast、governor 都在里面。
- 《设计模式》（Design Patterns），责任链、适配器的出处，当字典查。

# 链接

- https://github.com/MaaXYZ/MaaFramework
- [任务流水线协议](https://github.com/MaaXYZ/MaaFramework/blob/main/docs/zh_cn/3.1-%E4%BB%BB%E5%8A%A1%E6%B5%81%E6%B0%B4%E7%BA%BF%E5%8D%8F%E8%AE%AE.md)
- [控制方式说明](https://github.com/MaaXYZ/MaaFramework/blob/main/docs/zh_cn/2.4-%E6%8E%A7%E5%88%B6%E6%96%B9%E5%BC%8F%E8%AF%B4%E6%98%8E.md)
- https://github.com/MaaXYZ/MaaMCP
- https://github.com/architect9331/MaaPetit

# Copilot Studio Related

> 学习 Microsoft Copilot Studio 时的笔记和吐槽。对照 Azure AI Foundry / AWS 理解。

## 吐槽 1：不同 background 的人，对 AI engineer 的理解完全不一样

我发现其实不同 background 的人，他们对 AI engineer 是完全不同的一个预期和概念。虽然大家都可能会说 AI engineer 你是一个什么各种各样的 engineer，但是其实这个里面的区别巨大，真的巨大。

之前我都没有这么觉得，因为我自己本身是一个科班出身的人，而且是在还没有出现 AI booming 的年代去学的计算机，拿的是 computer science and technology 的本科学历。我们那个年代仍然是去 Stack Overflow、去网上找代码复制粘贴的年代。那个时候 ChatGPT 基本上完全不可用，更不要说现在的 Codex 和 Claude Code 了，完全没有这么一回事儿。

所以当我去看 AI engineering 的问题的时候，我的思考一定是先从代码、从一个非常 customized、非常本源的角度去说的。我会把它理解成：你谈 AI engineering，你给公司做知识库、做 RAG 或者做什么东西，你最底下差不多也得用个 framework 吧，用个 LangChain 或者怎么样。我说的不是图像化拖拽，我说的是你起码得调用一下人家那个包吧。做一个 chatbot、做一个 agent，你起码得往里边写点代码吧。

哪怕现在各种云平台提供的自动化程度其实已经挺不错了，我对它的理解是：用 Azure 的话你得用到 Azure AI Foundry，用 AWS 的话得用 Bedrock、得用 AgentCore，里面起码得来点代码，然后也得去配置它怎么跟 Lambda 交互、怎么调用它的一些 function，还有各种 skill、各种 MCP，然后数据库要怎么走，文件又得存到 Elastic File System，然后还涉及日志的保存、observability、各种各样的鬼 metric 怎么配置。如果我觉得这些是最基本的，那我对 AI engineer 这个 title 的理解，它不是一个能用低价钱去买的岗位。

但是前些日子投简历的过程中，我发现一些公司确实在招 engineer，title 确实是这么写的，job description 可能没有谈得那么细，但也是一个非常纯正的做 AI、做 workflow、做 RAG、做 agent 的描述，可是他们给的薪资就非常之低。纯属让人觉得要么他们是从一个非常 malicious 的 mindset 去想，就是故意在当前这么一个很糟糕的环境里低价抢人，他们就是想要那种落魄的凤凰……当时我其实就是这个想法。所以我跟招这个职位的企业有点对不上，我不理解为什么他们会觉得这个职位只配得到这么低的价格。

但是之后我无意中再去看 Copilot Studio 的内容的时候，我发现也许他们不是这个意思，也许他们不是从这种不好的心态去招人的。还是那句话，不同的 background 让我们的 perspective 实际上是不一样的。哪怕是在这么小、这么明确的一个 JD 里，文字是非常标准的，各种 be familiar with、be professional with，我们对它的解读仍然是不一样的。

当我看到这样的 job description，我的解读一定是这个东西得写点代码，或者起码得懂一下它里面的逻辑、流程是怎么走的，不然你怎么给它配置各种东西呢？怎么去配数据库、配这个配那个？就拿 RAG 来说吧，它对文字的处理、对各种不同 format 的处理，尤其是当 source 非常复杂的时候，起码得先清理一下才能进去啊，不然你做 chunk、之后做 semantic matching，一定会出问题，一定会配不上的。

可是我发现 Copilot Studio 真的是全都包圆了。Copilot Studio 应该跟 AWS 那边的 Amazon Q Business 是站在同样的生态位上的，就是非常之无脑，纯点。那些乱七八糟的来源、预处理完全不用人去干，就是点，这个 website 可以作为来源，那个也可以作为来源。

还有，当我在 JD 里看到各种 workflow、各种 agentic 的时候，我当时想的是，这玩意儿是不是得用一下 PydanticAI，或者得自己给它搞一套 harness 什么的。但没准人家的意思就只是单纯在 copilotstudio.microsoft.com 里边，在 Power Automate 还有可视化的 workflow 配置里边点点就行，是我想多了。

我跟你说，这个我实在是懂了。为什么面试的时候，当我说我的文字来源是自动更新的时候，对面面试官一副"你为什么在说这么无聊的东西"的表情。有可能在他们眼里，这个根本都不用配置，不是一个需要额外配置的东西，因为你把网址作为来源一上，这个服务平台本身就会自动给你做。但是我这边真的是做了一个定时的 cron job，真的是定时去拿最新的文档，塞到 S3 里边，然后再做 embedding，走的是这么一个 workflow。

反正总之，在一些招这个职位的人眼里，他们其实只是想要一个点点点的人。讲道理，点点点真的需要人干吗？让 Claude Code 自己点不好吗？各种 computer use 的东西其实已经挺好的了。但它确实也就只配 6 万，确实只配 6 万加币一年。那我倒是懂他们什么意思了：他们是不是从一开始就没打算做那种深度定制？不管是对内还是对外的，他们一开始就没打算招写代码的人。

但是当时的我不知道这一点。当时的我会觉得他们想要一个比较专业的人，我就奔着这个标准去预测这个工作的复杂度和工作量，然后会觉得你给我 6 万刀，这个工作量、难度、以及需要持续学习的量实在是有点匹配不上。总之就是大家理解的不一样，大家的 expectation 也不一样。


## 学习笔记 1：Copilot Studio 纯点，唯一的卡点是权限

Copilot Studio 纯点，真的纯点。里边基本上没有什么 embedding、什么 matching、什么语义这个那个的问题，完全跟这个没有任何关系。我做的过程中基本上 10 分钟就可以来，都不用 10 分钟，纯粹 3 分钟一个 agent，3 分钟一个 agent。

我做的过程中遇到的最大问题就是权限问题。我虽然有 Azure 账号，但是我之前没有开过 Copilot Studio 的 user license，所以光在这个上面就捣鼓了比较长的时间。还有各种权限问题，你这个权限只能是哪个，是单个 environment 的还是整个 tenant 的，这个那个。基本上唯一的卡点就是这儿。

## 学习笔记 2：Copilot Studio 可以直接用 Foundry 里的 agent

Copilot Studio 是可以直接用 Foundry 里面的 agent 的。其实 Foundry 里边的 agent 也不难，也是点点点的事儿。

给它加 knowledge 来源就这么点：

`Knowledge → + Add knowledge → Public websites`

再吐槽一下：这个东西手工做真的是很大的工作量啊。那我确实懂了，为什么另外一位面试官对这个事情一点兴趣都没有了。他对不同 format 来源的 data processing 和 cleaning up 一点兴趣都没有。确实，如果云平台都给包圆了，那它也不是一个需要 worker 去手动做的东西了。

### 注意：Public websites 这个来源靠的是 Bing 索引

稍微注意一下，如果是把一个网站作为它的 source，它其实依靠的是微软 Bing 的索引。如果 Bing 没有收录这个网站，那它就搜不到内容，就只能说不知道。反正就是在线搜的，它的本质还就是一个在线搜。

## 学习笔记 3：Publish 和 Channel

Publish 的话就是右上角有个 **Publish**，然后去选一个 **Channel**。可以选 **Teams and Microsoft 365 Copilot**，也可以把它做成内嵌在自己另外一个网页上的东西。

在 Teams 上的话，有点像 Telegram 的 bot，就是把它当成一个联系人。放在 Microsoft 365 Copilot 的话，它就在 Copilot 的侧边栏上，可以直接去用它。

反正就是：

> The strength of Copilot Studio is distribution: the agents show up right in Teams and Copilot, which employees already use every day. So there is no separate front end needed, and it also inherits AAD (Azure Active Directory, now Microsoft Entra ID) sign-in.

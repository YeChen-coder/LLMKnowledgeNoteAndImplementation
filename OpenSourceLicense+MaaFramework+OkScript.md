最近沉迷星布谷地，在解放双手、节约人类时间的过程中，探索了一些辅助软件，主要是基于 MaaFramework 和 ok-script 的。中间涉及到自己改代码、做 customize，就顺带对 license 产生了一些好奇。

# License

| License | 能不能闭源 | 发布时要做什么 | 例子 |
|---|---|---|---|
| MIT | 能 | 保留版权声明和许可原文 | |
| BSD 2-Clause | 能 | 同 MIT | |
| BSD 3-Clause | 能 | 同 MIT，另外不能用原作者的名字做宣传 | pywinauto |
| Apache 2.0 | 能 | 保留声明，标明改过的文件，有 NOTICE 就带上。有明确的专利授权 | |
| LGPL | 自己的程序能，库本身不能 | 改了库要公开改的部分，并允许用户替换这个库 | MaaFramework |
| GPL | 不能 | 程序发出去，整个程序都要按 GPL 提供源码 | ok-nte |
| AGPL | 不能 | 同 GPL，另外改过之后给别人联网使用，也要提供源码 | MaaPetit |

GPL 和 AGPL 可以收费，只是不能闭源。

仓库里没有 license 文件，默认是作者保留所有权利，不能直接拿来用。

ok-script 是 Apache 2.0 加了附加条款：可以用在商业项目里，不能转卖框架本身，要注明用了它。所以要打开 LICENSE 看全文，不能只看名字。

## GPL 和 AGPL 的区别

| | GPL | AGPL |
|---|---|---|
| 改了自己用 | 不用提供源码 | 不用提供源码 |
| 改了，把 exe 发给别人 | 要 | 要 |
| 改了，放在服务器上做成网站 | 一般不用 | 要 |

做成网站的话，用户拿到的只是网页，没有拿到程序，不算分发，所以 GPL 管不到。AGPL 补的就是这个。

## 基于 MIT 项目改

不用通知作者。只要还留着原版的代码，就要保留声明，跟改了多少没关系。新写的部分可以闭源。

一般是建一个 THIRD_PARTY_NOTICES 文件，把用到的项目和许可原文放进去。它依赖的库也要查，MIT 项目里可能用了 GPL 的库。

## 让 AI 读完 repo 再重写

版权保护的是具体的代码，一般不保护思路。功能、架构可以参考，照着代码翻译或者换变量名不行。

同一个 session 读完代码再重写，代码还在 context 里，写出来可能很像。Clean room 的做法是分两个 session：一个读代码写需求说明，另一个只看说明来写。

模型训练时可能见过这个 repo，AI 重写在法律上也还没有定论。MIT 项目直接保留声明就行，不需要这么做。

# MaaFramework 和 ok-script

流程都是：截图 → 识别（OCR、模板匹配、AI 模型）→ 判断 → 模拟键鼠。

| | MaaFramework | ok-script |
|---|---|---|
| 实现 | C++，有 Python 等语言的 binding | Python |
| 写任务 | JSON pipeline，复杂逻辑用 Python | Python |
| 平台 | Windows、macOS、Linux、Android 等 | Windows、Android |
| 其他 | | 自带 MCP，AI agent 可以直接截图、跑任务、调试 |
| 项目 | MaaPetit（星布谷地） | ok-nte（异环） |

键鼠输入有两种：一种是模拟全局输入，光标会动，会占用鼠标；另一种是直接给窗口发消息，光标不动，可以后台，但有些程序不响应。两种都是软件模拟。

普通桌面软件大多能直接读到控件，不需要识图。优先级：API / 命令行 > Playwright（网页）> pywinauto（桌面软件）> MaaFramework / ok-script。

# 链接

- https://github.com/MaaXYZ/MaaFramework
- https://github.com/architect9331/MaaPetit
- https://github.com/ok-oldking/ok-script
- https://github.com/BnanZ0/ok-nte
- https://github.com/pywinauto/pywinauto

[**English**](README.md) | **简体中文** | [Español](README.es.md)

<div align="center">
<img src="assets/banner.svg" alt="Sebastián · 智能体系统 · 智能体基础设施 · 评测" width="100%">
</div>

我构建围绕大模型的系统：运行时、记忆、沙箱，以及判断这些东西到底有没有用的基准。三个由我独自写成的程序，从零目录做到我敢拿它们跟人争论的程度。C/C++ 与逆向工程那些年留下一个习惯：在源码之下读软件，给一切加插桩，并且不信任任何指不出对应代码行的主张。

## 我一直在做的三个

### [Tacit](https://github.com/SebSilent/Tacit) · 读得懂的编码智能体

一个 Python 程序，直接提供普通网页。没有构建步骤、没有数据库、没有账号、没有遥测；请求只发往你配置的模型服务商。多数框架藏起来的部分，恰恰是 Tacit 当作一等公民处理的部分：每个回合运行在自己**可终止的子进程**里，常驻提示词是**由测试锁定的 1,266 个字符**，MCP 工具 schema 只在首次使用时进入提示词，而每条沙箱判定、记忆写入与审批都会追加进一份你读得到的日志。基准表把适用范围印在数字旁边，包括 Windows：那里操作系统不提供隔离原语，框架就照实说，而不是假装存在并不存在的墙。

<div align="center"><img src="assets/tacit-turn.svg" alt="Tacit 的一次回合：常驻提示词与 schema、可终止的 worker 子进程、按端点选择的缓存策略、压缩与审计日志" width="680"></div>

[文档](https://sebsilent.github.io/Tacit/) · [脚本化演示](https://sebsilent.github.io/Tacit/demo.html) · [源码](https://github.com/SebSilent/Tacit)

### [Bonsai Harness](https://github.com/SebSilent/Bonsai-Harness) · 上下文是重新编译的，从不累积

面向小上下文模型的独立框架，建立在一条不变量上：**绝不重放对话记录**。持久知识存放在带版本、含内容寻址 blob 的 SQLite 存储里；每个回合，desk 编译器用那份状态加当前感知产出一条有界的 system 消息，相同输入逐字节一致，超出预算时选择拒绝而不是静默截断。模型输出是一套带类型的指令语法，严格与宽松两种解析同时执行；之所以这样设计，是因为一个实测发现：原始模型语义理解没问题，却在十次里有十次破坏线上格式。SAVE 与 PIN 只能通过**证据裁决的提交管线**落库，因此记忆变更应当像外键变更那样发生：带着证据。

<div align="center"><img src="assets/desk-cycle.svg" alt="desk 循环：mind 存储、确定性编译器、一条 system 消息、证据裁决的提交管线" width="680"></div>

[源码与基准](https://github.com/SebSilent/Bonsai-Harness)

### [Droso](https://github.com/SebSilent/Droso) · 决策运行在果蝇连接组上的智能体

在真实果蝇连接组一个被测量出的子图上做的发放率仿真（**12,867 个神经元、173,294 个突触**，由测试计数），语言、记忆与程序合成作为器官叠在其上，通过多巴胺调制的三因子可塑性学习，而不是梯度下降。这一项是研究，也照研究的样子呈现：**24 个留出提问中 19 个仅靠器官解出**，八份守卫脚本在热启动与冷启动下都是 1.00；然后是诚实的那部分：十代变异从未超过对照基因组，一个确实有效的修复因为会打破受保护的不变量而被撤回，四个被否证的修复以惰性状态留在代码里，旁边记着否证结论。

<div align="center"><img src="assets/droso-cycle.svg" alt="Droso 在连接组底层上的决策与学习循环" width="680"></div>

[项目笔记](https://sebsilent.github.io/Droso/) · [源码](https://github.com/SebSilent/Droso) · 实验文件在 `docs/evidence/`

## 工作准则

- **数字要经得起被点开。** 产出它的产物就放在旁边，否则这个数字不发布。
- **守卫就是守卫。** 当修复会破坏不变量时，不变量优先，而两者都会被公开。
- **没有你点头，什么都不动。** 记忆只接受提案，学习等待批准，而拒绝回答有时才是正确答案。
- **该朴素的地方朴素，该讲究的地方讲究。** 每回合一个进程，因为线程杀不掉；文件格式冻结在一个哈希之后，因为漂移应当大声失败。

## 现在

把 Bonsai 的 desk 协议加固到比契约更小的模型上，同时设计 Droso 一直要求的那个实验：一种表示“不存在”的方法，让一次拒绝背后是一份清单，而不是一个比值。在智利圣地亚哥（UTC-3）独立工作，完全远程。

[sebsilent.dev](https://sebsilent.dev/) · ssilent@protonmail.com · [English](README.md)

---

如果这些有用，可以在 Ko-fi 上支持：https://ko-fi.com/sebsilent

[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/sebsilent)

> 中文内容由翻译工具协助编写。我的主要技术沟通语言是英语。

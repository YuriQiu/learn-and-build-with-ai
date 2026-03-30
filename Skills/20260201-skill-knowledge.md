
# Agent Skill 学习笔记

## 什么是 agent skill

### 定义

Anthropic 对 Agent SKills 的定义：
> A skill is a folder containing:
> - SKILL.md (required): Instructions in Markdown with YAML frontmatter
> - scripts(optional): Executable code (Python, Bash, etc.)
> - references(optional): Documentation loaded as needed
> - assets(optional): Templates, fonts, icons used in output 


Agent Skill = AI 可以调用的可复用能力模块（大模型随时可以翻阅的说明文档）。


### 核心机制
渐进式披露机制(progressive disclosure)
- 元数据层：SKill的名称和描述，以YAML frontmatter呈现，处于始终加载的状态。根据context来决定用哪个skill。
- 指令层：SKILL.md主体部分，包含所有指示。按需加载，与某个用户的问题相匹配时才会加载
- 资源层：包含reference和script两方面的内容，在按需加载上又做了一层按需加载。reference是被读取的，script是被执行的

这种机制能够在保持输出结果的质量下，最小化token使用。大模型自己不用在去figure out every step。

![alt text](image-1.png)
### SKill vs MCP
> MCP connects Claude to data while SKills teach Claude what to do with that data
MCP本质上是独立运行的程序，SKill是一份文档

![alt text](image.png)

MCP和SKills的功能有重叠，



### 常见的Skills类型
Anthropic提供的3种分类：
- Document & Asset Creation
- Workflow AUtomation
- MCP Enhancement

除此之外，也可以按以下分类：
- 工具类skill: 让AI能调用外部能力，比如查天气、查股票价格等，本质是function calling/tool use
- 业务流程skill: 封装一段完整任务流程，例如写一份投研报告、做竞品分析等，本质上是workflow+prompt+tool的组合
- 知识类skill：让AI基于私有知识回答，例如查询企业知识库，本质是检索和生成
- 多模态skill：处理特定输入输出，包括图片识别、语音转文字


也可以分类：
- 弥补模型能力的不足。比如模型不知道某个TTS服务的API怎么调用。但这类SKill本身会随着模型能力的提升而递减。
- 固化经验和流程知识。

## 如何设计 Agent SKill

设计一个Skill，需要思考：
- 目标：需要完成的最终目标是什么
- 流程：需要什么样的工作流
- 工作：完成目标需要哪些工具
- 背景：需要什么样的专业知识或者最佳实践

### 如何评估SKill
Skill的评估可以拆分为3层：
- 触发trigger：触发是否正确（触发率；自动触发率；误触发率）
- 执行execution：执行是否高效（工具调用次数、token成本、响应时间、错误率、路径效率）
- 结果outcome： 结果是否有效（任务成功率、一致性、用户满意度、一次成功率）

A/B test：有无Skill


## Use Case

### 画PRD原型



## References

[Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)


https://www.bilibili.com/video/BV1cGigBQE6n/?spm_id_from=333.337.search-card.all.click

https://github.com/anthropics/skills

[The Complete Guide to Building SKills for Claude](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf)
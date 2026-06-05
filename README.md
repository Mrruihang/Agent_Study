# Agent 源码学习四阶段路线与源码阅读方法论
## 一、学习四阶段规划
### 第一阶段：Tool 与 MCP
先掌握 Agent 如何调用外部能力

**参考开源仓库**
- modelcontextprotocol/servers
- modelcontextprotocol/python-sdk
- openai/openai-agents-python

**重点学习内容**
- tool schema
- tool registration（工具注册）
- tool execution（工具执行）
- MCP server
- MCP client
- function calling 和 MCP 的关联关系

### 第二阶段：Memory 与 State
学习 Agent 上下文保存、恢复机制

**参考开源仓库**
- mem0ai/mem0
- langchain-ai/langgraph

**重点学习内容**
- short-term memory（短期记忆）
- long-term memory（长期记忆）
- vector memory（向量记忆）
- graph memory（图记忆）
- checkpoint（状态快照）
- state graph（状态图）
- memory injection（记忆注入）

### 第三阶段：Skills 与自主执行
完整 Agent 系统的能力编排逻辑

**参考开源仓库**
- Significant-Gravitas/AutoGPT
- OpenInterpreter/open-interpreter

**重点学习内容**
- agent loop（智能体循环）
- planning（任务规划）
- skills / commands（技能与指令）
- workspace（运行工作空间）
- code execution（代码执行）
- autonomous task solving（自主任务求解）

### 第四阶段：Multi-Agent 编排
多智能体协作原理

**参考开源仓库**
- microsoft/autogen
- crewAIInc/crewAI

**重点学习内容**
- role-based agent（角色化智能体）
- message passing（消息通信）
- group chat（群组对话）
- delegation（任务委派）
- termination（终止条件）
- human-in-the-loop（人机介入）

## 二、Agent 项目高效源码阅读指南
读 Agent 项目，最容易犯的错误是从 README 一路乱点。更高效的方式是**带着问题读源码**。

### 7.1 先找四个代码入口
| 入口目录/文件夹 | 查找目标 |
| ---- | ---- |
| examples / demos | 最小可运行案例 |
| agent / core | Agent 主体抽象定义 |
| tools / integrations | 工具注册、调用实现逻辑 |
| memory / state | 上下文存储、检索、注入逻辑 |

> 实操原则：不要一开始通读全量代码，优先跑通单个示例，再从示例代码反向追踪调用链路。

### 7.2 重点追踪单次完整执行链路
带着以下问题梳理代码：
1. 用户输入从哪里接入系统？
2. Prompt/系统指令在何处组装？
3. 工具在何处完成注册？
4. LLM 模型调用代码位置？
5. 模型返回的工具调用指令如何解析？
6. 工具实体逻辑在哪执行？
7. 工具结果如何回传给大模型？
8. 记忆数据读取逻辑位置？
9. Agent 运行状态在哪里更新落地？
10. 最终回复输出生成位置？

> 能梳理画出完整调用链路，代表项目源码吃透一半。

### 7.3 落地实操：复刻迷你 Agent 项目
**项目名称：Personal Research Agent**
#### 项目功能
1. 联网网页搜索
2. 本地 Markdown 文件读取
3. 用户偏好长期记忆存储
4. 基于 MCP 对接本地文件系统
5. 调研数据自动生成报告文档
6. 任务运行状态持久化存储

#### 技术选型方案
| 模块 | 推荐技术选型 |
| ---- | ---- |
| Agent SDK | OpenAI Agents SDK / LangGraph |
| Memory | mem0 / 自研向量记忆 |
| MCP | modelcontextprotocol python-sdk |
| Tools | 网页搜索、本地文件、GitHub API |
| Storage | SQLite + 向量数据库 |
| UI | 起步使用 CLI 命令行 |

## 三、五大必学核心开源项目（优先级排序）
| 优先级 | 项目仓库 | 核心学习价值 |
| :---: | ---- | ---- |
| 1 | modelcontextprotocol/servers | 吃透MCP协议、外部工具通信标准 |
| 2 | openai/openai-agents-python | 现代Agent SDK框架核心架构 |
| 3 | langchain-ai/langgraph | 状态机、工作流、记忆管理实现 |
| 4 | mem0ai/mem0 | 长效记忆系统底层原理 |
| 5 | microsoft/autogen | 多智能体协同编排机制 |

> 五个项目组合覆盖Agent工程全栈核心：Tool、MCP、Memory、State、Workflow、Multi-Agent、Human-in-the-loop。

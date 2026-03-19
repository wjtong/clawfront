# Clawfront 项目概览

## 1. 项目定位

Clawfront 是面向企业场景的 AI Agent 管理应用，也是 OpenClaw 的业务前端和控制台。

OpenClaw 负责 agent runtime、模型调用、工具执行、会话运行等执行面能力；Clawfront 负责企业级管理、配置、运营和用户入口。

一句话定义：

> Clawfront 是企业级 OpenClaw 控制台，核心管理对象是用户、Agent、模型以及面向用户的 Discover 工作台。

## 2. 产品目标

Clawfront 需要解决四类问题：

1. 企业用户管理
2. 用户与 OpenClaw Agent 的绑定与管理
3. OpenClaw 模型的定义、分配和治理
4. 为普通用户提供以 Discover 为核心的 AI 工作首页

## 3. 系统边界

### Clawfront 负责

- 用户认证与登录
- 组织、用户、角色管理
- Agent 管理与 OpenClaw Agent 绑定
- 模型定义与模型权限分配
- Discover 生成规则和调度配置
- Dashboard 展示、审计、运营与状态查看

### OpenClaw 负责

- Agent runtime
- Prompt / session 执行
- 工具调用
- 模型推理请求
- 事件、日志、运行时能力暴露

### 设计原则

Clawfront 不替代 OpenClaw 的运行时能力，而是在其之上提供企业管理层和用户交互层。

## 4. 用户角色

当前阶段仅定义两类角色。

### 4.1 Admin

Admin 负责整个系统的配置与治理，主要能力包括：

- 创建和管理用户
- 管理 Agent
- 管理模型
- 配置用户与 Agent 的绑定关系
- 管理 Discover 生成规则
- 查看系统运行状态、日志和审计信息

### 4.2 User

普通用户的核心入口是个人 Agent 对应的聊天主页。其主要能力包括：

- 登录并访问自己的工作区
- 与个人 Agent 直接对话
- 查看由个人 Agent 预先生成的 Discover dashboard
- 基于 dashboard 继续提问和分析
- 查看个人最近会话，并切换到被授权的其他 Agent

## 5. 核心业务对象

### 5.1 User

Clawfront 的业务用户实体，拥有登录身份、角色和组织归属。

### 5.2 Agent

OpenClaw 中实际运行的 agent 实体。Clawfront 需要管理其业务属性以及与 OpenClaw 的映射关系。

### 5.3 User-Agent Binding

用户与 Agent 的绑定关系。当前产品形态建议为：

- 每个用户默认绑定一个主 Agent

数据设计上不应将用户和 Agent 强绑定为完全等价对象，以便后续支持：

- 一个用户多个 Agent
- 多用户共享一个 Agent
- 不同 Agent 负责不同任务域

### 5.4 Model

模型不是单一字符串，而是一套可治理的模型配置，至少包含：

- Provider
- Model definition
- 参数策略
- 可见范围
- 默认分配规则
- 降级 / fallback 策略

### 5.5 Discover Brief

Discover Brief 是用户每天上班前由个人 Agent 预先生成的一份 AI 工作面板，用于帮助用户快速掌握当天最重要的信息、变化和建议动作。

## 6. Discover 产品定义

### 6.1 Discover 的定位

Discover 是普通用户工作区中的核心功能页面之一，但不是登录后的默认首屏。

它不是传统 BI dashboard，而是一个由 AI Agent 预先生成的“企业情报与工作建议首页”。

其内容由用户对应的 OpenClaw Agent 在每天上班前自动完成生成，用户打开系统时即可直接消费。

### 6.2 Discover 的目标

Discover 需要帮助用户在最短时间内回答以下问题：

- 今天最需要关注什么
- 哪些事项发生了变化
- 哪些风险需要优先处理
- 哪些机会值得行动
- 如果继续追问，应该从哪里展开

### 6.3 首页与 Discover 的关系

Clawfront 的默认首页应与 Perplexity 一样，进入系统后直接落到当前用户主 Agent 的 chatbot 页面。

也就是说：

- 首页默认是 Chat
- Discover 是左侧菜单中的一个重要功能入口
- 用户可以在 Chat 与 Discover 之间自然切换
- Discover 中的内容应支持继续追问，并回到当前 Agent 的对话上下文

### 6.4 Discover 的交互风格

Discover 页面整体结构参考 [Perplexity](https://www.perplexity.ai/)，但目标不是做搜索引擎，而是做企业场景的 AI 工作首页。

页面设计应体现以下特征：

- 左侧固定导航
- 中间为主要内容流
- 内容以“结论 + 证据 + 来源 + 后续问题”的形式组织
- 支持引用来源和进一步追问
- 首屏是预生成内容，而不是空白输入框

## 7. Discover 页面结构

## 7.1 普通用户左侧导航

普通用户左侧栏应分为上下两个区域。

### 上半部分：功能菜单

功能菜单建议包含：

- New Thread
- History
- Discover
- 当前用户被允许使用的其他 Agent

其中：

- `New Thread` 用于开启当前 Agent 的新会话
- `History` 用于查看完整历史会话列表
- `Discover` 用于进入当前用户的每日工作情报页面
- `其他 Agent` 用于切换到当前用户有权限访问的其他 Agent 工作区

### 下半部分：Recent Chat

左侧栏下半部分用于展示最近会话列表，形态上应接近 Perplexity 的 recent chats。

建议每条 recent chat 至少展示：

- 会话标题
- 最近更新时间
- 所属 Agent（当用户可访问多个 Agent 时）

默认点击后进入对应会话上下文。

### 首页默认行为

用户登录并打开 Clawfront 首页时，应直接进入当前用户主 Agent 的聊天页面，而不是先进入 Discover 或管理页。

## 7.2 Discover 主页面结构

### 顶部区域

- 搜索 / 提问输入框
- 当前日期
- 最近更新时间
- “由你的 Agent 于 xx:xx 生成”的状态提示

### 主内容区域

建议至少包含以下模块：

- Today Overview
- Priority Alerts
- Projects / Deals / Tickets
- Recommended Actions
- Trends and Changes
- Sources

### 单个模块的内容结构

每个内容模块不应只是长文本，而应尽量结构化，至少包括：

- 标题
- 摘要
- 关键发现
- 证据或来源
- 建议动作
- 可继续追问的问题

## 8. Discover 生成机制

### 8.1 生成流程

1. 系统识别用户的关注事项和上下文
2. 在每日固定时间触发该用户的 Discover job
3. Clawfront 调用 OpenClaw API，驱动对应 Agent 执行生成任务
4. Agent 收集相关信息并生成结构化 Discover Brief
5. 结果持久化后，用户登录即可直接查看

### 8.2 关注事项来源

第一阶段建议采用以下策略：

- Admin 提供默认模板
- 用户可在模板基础上微调个人关注事项

### 8.3 时间规则

第一阶段建议：

- 按用户时区调度
- 在工作日早上 8:00 前完成生成

### 8.4 内容策略

第一阶段建议采用混合模式：

- 首屏内容为预生成
- 用户打开后可手动触发刷新
- 用户在页面上继续追问时采用实时交互

## 9. 页面产出格式建议

为了支撑接近 Perplexity 的前端体验，Agent 产出不应只有 Markdown 长文，而应是结构化结果加富文本解释。

建议输出结构至少包含：

- `summary`
- `sections`
- `cards`
- `citations`
- `suggested_questions`
- `recommended_actions`

这样前端可以更稳定地渲染卡片、摘要、引用和交互入口。

## 10. 管理后台信息架构

Admin 登录后可见的主导航建议包括：

- Overview
- Users
- Agents
- Models
- Discover Jobs
- Audit Logs
- Settings

### 10.1 Users

用于管理：

- 用户创建
- 用户角色
- 用户状态
- 用户与 Agent 绑定关系

### 10.2 Agents

用于管理：

- OpenClaw Agent 创建
- Agent 基本信息
- Agent 状态
- Agent 配置
- Agent 与用户的关系

### 10.3 Models

用于管理：

- Provider
- 模型定义
- 参数策略
- 权限分配
- 默认模型与 fallback 规则

### 10.4 Discover Jobs

用于管理：

- 定时生成任务
- 执行时间
- 执行状态
- 失败重试
- 最近结果

## 10.5 用户侧工作区补充说明

用户侧工作区采用接近 Perplexity 的布局模式：

- 左侧为导航与 recent chats
- 主区域为当前 Agent 的聊天内容或 Discover 内容

当用户位于默认首页时：

- 主区域展示当前用户主 Agent 的聊天界面
- 聊天输入框是页面核心交互入口
- 历史线程可从左侧 recent chats 和 history 进入

当用户切换到其他被授权 Agent 时：

- 页面主体切换为该 Agent 的聊天工作区
- recent chat 可按当前 Agent 或全局授权范围展示，具体交互可在后续设计中确定

## 11. 建议的数据模型

MVP 阶段建议包含以下核心实体：

- `organizations`
- `users`
- `roles`
- `agents`
- `user_agent_bindings`
- `model_providers`
- `model_definitions`
- `agent_model_policies`
- `user_interest_profiles`
- `discover_jobs`
- `discover_briefs`
- `discover_sections`
- `discover_sources`
- `openclaw_connections`
- `audit_logs`

### 11.1 关键数据关系

- User 属于 Organization
- User 拥有一个主 Agent 绑定
- Agent 映射到一个 OpenClaw Agent ID
- Model 可分配给 Agent 或组织范围
- Discover Brief 属于某个 User 与某次生成任务

## 12. 系统架构建议

建议采用三层结构：

1. Clawfront Web
2. Clawfront Backend / BFF
3. OpenClaw

## 12.1 技术选型基线

当前阶段的技术基线明确如下：

- 前端页面使用 React 实现
- 服务端使用 TypeScript 实现
- 数据库使用 PostgreSQL

这意味着 Clawfront 的整体实现方向是：

- Web UI：React
- Backend / BFF：TypeScript
- Primary Database：PostgreSQL

### 12.2 Clawfront Web

负责：

- 用户界面
- Discover 展示
- 管理后台交互

建议定位：

- 使用 React 构建用户侧和管理侧页面
- 承载 Discover、Chat、Profile 以及 Admin 后台
- 通过 Clawfront Backend / BFF 访问业务数据和 OpenClaw 能力

### 12.3 Clawfront Backend / BFF

负责：

- 认证与鉴权
- 业务数据库
- 用户、角色、组织管理
- 调用 OpenClaw API
- 调度 Discover job
- 审计、日志聚合和权限控制

建议定位：

- 使用 TypeScript 构建服务端能力
- 对外提供 Web 所需的业务 API
- 作为 Clawfront 与 OpenClaw 之间的受控中间层

### 12.4 Database

数据库采用 PostgreSQL，作为 Clawfront 的主业务数据库。

建议由 PostgreSQL 持久化以下核心数据：

- 用户、组织、角色
- Agent 映射关系
- 模型定义与分配策略
- 用户关注事项
- Discover 生成任务与产出结果
- 审计日志与关键操作记录

### 12.5 OpenClaw

负责：

- Agent 运行
- 模型调用
- 工具执行
- 会话与运行时事件

### 12.6 为什么不建议纯前端直连 OpenClaw

如果 Clawfront 直接从浏览器访问 OpenClaw API，会带来以下问题：

- OpenClaw 凭据和访问控制难以保护
- 企业权限边界不清晰
- 审计与聚合逻辑无法稳定落地
- 用户、组织、模型治理能力会变弱

因此建议 Clawfront 拥有自己的业务后端。

## 13. MVP 范围

第一阶段建议只覆盖最核心闭环。

### 13.1 包含内容

- 登录与基础认证
- 用户管理
- 角色区分：admin / user
- 用户与 OpenClaw Agent 绑定
- 模型定义与分配
- 用户关注事项配置
- 首页默认进入主 Agent 聊天页
- 左侧功能菜单与 recent chats
- 用户切换被授权 Agent
- 每日 Discover 预生成
- Perplexity 风格的 Discover 首页
- 基于 Discover 的继续追问

### 13.2 暂不包含

- 多 Agent 协同编排
- 复杂工作流系统
- 高级权限矩阵
- 成本结算系统
- 多集群 OpenClaw 调度
- 高度复杂的个性化推荐

## 14. 当前产品结论

当前阶段，Clawfront 应被定义为：

> 一个面向企业的 OpenClaw 管理与使用门户。

其中：

- Admin 负责治理用户、Agent、模型和生成规则
- User 默认进入个人 Agent 的聊天主页
- Discover 是用户侧最重要的功能页面之一，由个人 Agent 每日预生成
- 用户侧整体交互风格应接近 Perplexity，包括左侧菜单和 recent chats

## 15. 下一步建议

在本项目文档基础上，下一步可以继续细化以下内容：

1. 信息架构与页面清单
2. Discover 页面线框稿
3. 数据库 ER 草图
4. Clawfront Backend 与 OpenClaw 的 API 边界
5. 基于 React + TypeScript + PostgreSQL 的 MVP 技术方案与目录结构

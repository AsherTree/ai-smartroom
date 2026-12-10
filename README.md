# 🤖 AI SmartRoom（ai-smartroom）

基于 Spring Boot 3.5、Java 21、LangChain4j 与 Vue 3 构建的 AI 应用工程项目，由 [AsherTree](https://github.com/AsherTree) 维护与二次开发（初始底座基于开源项目 [liyupi/ai-code-helper](https://github.com/liyupi/ai-code-helper)）。

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.3-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Vue.js](https://img.shields.io/badge/Vue.js-3.3.4-4FC08D.svg)](https://vuejs.org/)
[![LangChain4j](https://img.shields.io/badge/LangChain4j-1.1.0-blue.svg)](https://github.com/langchain4j/langchain4j)
[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)

[项目介绍](#-项目介绍) · [核心特性](#-核心特性) · [快速开始](#-快速开始) · [技术架构与核心模块](#-技术架构与核心模块) · [致谢](#-致谢)

---

## ✨ 项目介绍

`ai-smartroom` 聚焦企业级 AI 应用工程落地,抱着学习态度，集成了对话记忆、结构化输出、RAG 知识库检索增强、Tool Calling 工具调用、MCP 模型上下文协议、安全护轨（Guardrail）、可观测性监听以及前端 SSE 流式交互等核心能力。

当前仓库已完成基础工程底座搭建，后续将围绕 SmartRoom 业务场景持续演进与定制改造。

## 🌟 核心特性

| 能力维度 | 核心特性与技术实现 |
| --- | --- |
| AI 声明式服务与大模型 | 集成 LangChain4j AI Service 声明式开发模式，接入阿里云通义千问（Qwen）等大语言模型，支持多轮上下文对话记忆与结构化结果输出 |
| 实时流式交互体验 | 后端通过 SSE（Server-Sent Events）协议推送增量内容，搭配 Vue 3 聊天界面与 Markdown 渲染实现流式打字机效果 |
| 输入安全护轨机制 | 内置自定义 Guardrail 输入安全护轨，在请求送往大模型之前自动校验敏感词与越权风险 |
| RAG 知识库检索增强 | 结合本地知识库文档构建向量索引，在问答前动态检索相关片段注入上下文，提升领域回答准确度 |
| 工具调用与网页检索 | 通过 Tool Calling 机制封装外部工具能力，支持大模型按需触发检索与外部接口调用 |
| MCP 协议与可观测性 | 接入 MCP（Model Context Protocol）扩展外部工具生态，并通过监听器记录模型调用生命周期 |

## 🚀 快速开始

### 环境要求

* JDK 21 及以上版本
* Node.js 16.0 及以上版本
* Maven 3.6 及以上版本
* 阿里云百炼通义千问 API Key（[DashScope](https://dashscope.aliyun.com/)）与智谱 BigModel API Key

### 1. 启动后端服务

克隆本仓库到本地后，打开 `src/main/resources/application.yml` 填入你的 API Key，然后通过 Maven 启动 Spring Boot 后端服务：

```bash
# 克隆项目代码
git clone https://github.com/AsherTree/ai-smartroom.git
cd ai-smartroom

# 编辑 src/main/resources/application.yml 填入 API Key

# 启动后端服务
mvn spring-boot:run
```

### 2. 启动前端服务

新开一个终端窗口进入前端目录，安装依赖并启动 Vue 3 本地开发服务器：

```bash
cd ai-smartroom-frontend
npm install
npm run dev
```

### 3. 访问应用

前后端启动后，访问前端开发地址（默认端口见前端输出），后端 RESTful 与 SSE 接口默认运行在 `http://localhost:8081/api`。

## 📐 技术架构与核心模块

```text
┌─────────────────┐    ┌─────────────────┐
│   Vue.js 前端    │────│  Spring Boot   │
│   - 聊天界面     │    │    后端服务      │
│   - 实时流式     │    │   - RESTful API │
│   - Markdown    │    │   - SSE 推送     │
└─────────────────┘    └─────────────────┘
                              │
                    ┌─────────────────┐
                    │   LangChain4j   │
                    │   - AI服务层    │
                    │   - 工具集成    │
                    │   - 安全防护    │
                    └─────────────────┘
                              │
                    ┌─────────────────┐
                    │   大模型 / MCP   │
                    │   - 对话模型    │
                    │   - 嵌入模型    │
                    │   - 流式输出    │
                    └─────────────────┘
```

### 后端核心类

| 模块或类名 | 核心职责说明 |
| --- | --- |
| `AiCodeHelperService` | 基于 LangChain4j AI Service 封装的核心对话服务接口，编排对话记忆、流式输出与结构化响应 |
| `QwenChatModelConfig` | 管理通义千问对话模型与参数配置 |
| `RagConfig` | 负责本地知识库文档加载、分块向量化以及 RAG 检索增强器装配 |
| `McpConfig` | 配置 MCP 模型上下文协议客户端，接入外部标准化工具服务 |
| `InterviewQuestionTool` | 工具调用示例实现，供大模型按需触发检索 |
| `SafeInputGuardrail` | 自定义输入安全护轨拦截器，用于校验输入并阻断违规请求 |
| `ChatModelListener` | 模型调用生命周期监听器，负责日志追踪与可观测性采集 |

## 👤 作者

* **AsherTree** — [GitHub](https://github.com/AsherTree) · `bayern.bear.lava@gmail.com`

## 🙏 致谢

* [LangChain4j](https://github.com/langchain4j/langchain4j)
* [Spring Boot](https://spring.io/projects/spring-boot)
* [Vue.js](https://vuejs.org/)
* [liyupi/ai-code-helper](https://github.com/liyupi/ai-code-helper)（初始开源底座）

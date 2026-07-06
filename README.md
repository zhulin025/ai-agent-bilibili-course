# AI Agent Bilibili Course

一个面向初学者的 AI Agent 学习课表网页，整理了 B 站公开公开视频，按“基础概念 -> Agent Loop -> 工具调用 -> 框架实践 -> MCP 生态 -> 多智能体落地”的路径组织成 6 章课程。

## 内容

- `ai_agent_bilibili_schedule.html`：多巴胺配色的静态网页课表，可直接用浏览器打开。
- `ai_agent_bilibili_schedule.xlsx`：原始 Excel 课表。
- `ai_agent_bilibili_assets/`：网页使用的视频封面资源。

## 课程结构

1. 认识 AI Agent 与学习地图
2. Agent Loop 与 ReAct 核心机制
3. 工具调用、Function Calling 与 Skill
4. LangChain、LangGraph 与 RAG Agent
5. MCP 与 Agent 工具生态
6. 多智能体与项目落地

每章包含 3 个公开视频，每个视频包含标题、UP 主、链接、推荐理由、播放量、收藏数和观看顺序。

## 使用方式

直接打开：

```text
ai_agent_bilibili_schedule.html
```

页面是纯静态文件，不需要后端服务。为了确保封面显示正常，请保持 HTML 文件和 `ai_agent_bilibili_assets` 文件夹在同一目录。

## 数据来源

数据来自 Bilibili 公开搜索与公开视频详情接口，采集日期为 2026-07-06。整理过程未登录账号，也未使用非公开信息。

本项目只是课程导航与学习路径整理，不托管视频内容。视频版权归原 UP 主及 Bilibili 所有。

## 说明

这个项目由本地 Excel 课表改造成网页版本，目标是让课程路径更适合阅读、筛选和快速打开视频。

# InsightFlow-AI

跨境电商 ChatBI 智能数据分析平台

## 项目简介

InsightFlow-AI 是一个面向跨境电商场景的智能数据分析项目，
旨在帮助业务人员通过自然语言查询和分析销售数据，
降低数据分析的技术门槛。

项目目前处于开发阶段。

## 目标功能

- 上传 CSV、Excel 电商销售数据
- 自动识别字段并进行数据清洗
- 使用自然语言生成 SQL 查询语句
- 支持中英文数据问答
- 展示 SQL 查询过程与分析依据
- 生成交互式数据可视化图表
- 支持多轮对话与连续追问
- 生成中英文业务分析报告

## 技术选型

| 模块 | 技术 |
| --- | --- |
| 前端 | Vue 3、ECharts |
| 后端 | Python、FastAPI |
| 数据处理 | Pandas |
| 数据库 | SQLite |
| 大语言模型 | DeepSeek API |
| 版本管理 | Git、GitHub |

## 项目结构

```text
InsightFlow-AI/
├── backend/       # 后端服务
├── frontend/      # 前端页面
├── data/          # 数据集
├── docs/          # 项目文档
├── .gitignore
└── README.md
```

## 开发进度

- [x] 项目初始化
- [x] Python 虚拟环境搭建
- [x] 后端依赖管理
- [ ] 电商数据探索与分析
- [ ] 数据清洗与预处理
- [ ] SQLite 数据库存储
- [ ] FastAPI 后端开发
- [ ] DeepSeek API 接入
- [ ] Text-to-SQL 功能
- [ ] SQL 安全校验
- [ ] 前端页面开发
- [ ] 数据可视化
- [ ] 多轮对话
- [ ] 中英文分析报告
- [ ] 准确率评估
- [ ] 项目部署

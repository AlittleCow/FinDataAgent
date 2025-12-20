# FinDataAgent: 基于 DeepSeek 的智能金融数据助手

## 项目简介：
本项目是《软件过程与项目管理》课程作业。通过集成 DeepSeek 大模型、LangChain 框架与 Tushare 财经数据接口，实现了一个能够通过自然语言指令自动获取金融数据、生成分析报表并绘制统计图表的 AI Agent。

## 核心特性：
自然语言交互：无需编写代码，通过对话即可完成数据抓取。
自动代码生成：Agent 根据需求检索 API 文档并生成 Python 执行脚本。
本地知识库：内置 Tushare API Schema，确保接口调用的准确性。
可视化输出：自动生成 Excel 报表与 Matplotlib 折线图。

## 技术栈：
LLM: DeepSeek-V3 (OpenAI 兼容接口)
Orchestration: LangChain
Data Source: Tushare Pro
GUI: Python Tkinter
包管理: uv

## 快速开始

### 前置要求
- Python >= 3.10（推荐使用 Python 3.12+）
- [uv](https://github.com/astral-sh/uv) 包管理器

**注意**：uv 会自动下载并安装所需的 Python 版本，无需手动安装。

### 安装依赖
```bash
# 使用 uv 同步依赖（会自动创建虚拟环境）
uv sync
```

### 配置环境变量
在项目根目录创建 `.env` 文件：
```bash
# DeepSeek API 配置
DEEPSEEK_API_KEY=your_deepseek_api_key_here
DEEPSEEK_BASE_URL=https://api.deepseek.com/v1  # 可选
DEEPSEEK_MODEL=deepseek-chat  # 可选

# Tushare Token
TUSHARE_TOKEN=your_tushare_token_here
```

### 运行测试
```bash
# 使用 uv 运行测试脚本
uv run python min_test.py
```

### 运行主程序
```bash
# 使用 uv 运行主程序
uv run python main.py
```

## 数据流：
用户意图 -> 知识检索 -> 代码生成 -> 外部调用 -> 结果固化

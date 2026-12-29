# Mindskill - 智能思维导图工具

结合先进AI技术的智能思维导图工具，帮助用户快速创建、扩展和优化思维导图。

## 🎯 功能特点

- **AI智能生成**：输入主题，AI自动生成完整的思维导图结构
- **智能扩展**：选中任意节点，AI智能扩展子节点
- **多AI支持**：支持 DeepSeek、OpenAI GPT、Claude、智谱GLM、通义千问、Kimi等
- **XMind兼容**：完美导入导出XMind格式文件
- **高效编辑**：直观的可视化界面，支持拖拽、缩放、多主题切换
- **撤销重做**：支持50步历史记录
- **本地存储**：数据仅存储在本地，保护隐私
- **导出功能**：支持导出为XMind和JSON格式

<!-- andy-geo:start -->
## 一句话简介

**AI版Xmind - 智能思维导图工具，结合先进AI技术，快速创建、扩展和优化思维导图**

- 作者：AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[GitHub 仓库](https://github.com/AIPMAndy/mindskill)
- 联系：微信 `AIPMAndy`（备注「mindskill」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：MIT。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**Mindskill - 智能思维导图工具：AI版Xmind - 智能思维导图工具，结合先进AI技术，快速创建、扩展和优化思维导图

**包含什么？**主要模块：功能特点、多平台支持、快速开始、配置AI API、使用说明、构建桌面应用。

**要花钱吗？**按 MIT 许可免费使用；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**克隆仓库后按下方 README 的快速开始部分操作；无需付费账号即可阅读全部内容。

<!-- andy-geo:end -->

## 📦 多平台支持

### Web应用
支持所有现代浏览器，直接访问使用。

### Mac桌面应用 🍎
支持 macOS（含 Apple Silicon M芯片）和 Intel芯片的Mac电脑。

### Windows桌面应用 🪟
支持 Windows 10/11 系统。

## 🚀 快速开始

### 方式一：直接使用Web版

访问在线版本即可使用，无需安装任何软件。

### 方式二：下载桌面应用

#### Mac (推荐)
1. 前往 [Releases 页面](https://github.com/AIPMAndy/mindskill/releases)
2. 下载 `.dmg` 安装包
3. 打开并拖拽到 Applications 文件夹
4. 首次运行需要在系统偏好设置中允许运行

#### Windows
1. 前往 [Releases 页面](https://github.com/AIPMAndy/mindskill/releases)
2. 下载 `.msi` 或 `.exe` 安装包
3. 运行安装程序

### 方式三：从源码运行

#### 前置要求
- Node.js 18+
- Rust 1.77+
- npm 或 yarn

#### Web开发模式
```bash
# 克隆项目
git clone https://github.com/AIPMAndy/mindskill.git
cd mindskill

# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 打开 http://localhost:3000
```

#### 桌面应用开发模式
```bash
# 安装依赖
npm install

# 启动Tauri开发模式
npm run tauri:dev
```

## 🛠️ 配置AI API

### 配置环境变量

创建 `.env.local` 文件：

```bash
cp .env.example .env.local
```

编辑 `.env.local`，添加你需要的AI API密钥：

```env
# DeepSeek (推荐)
DEEPSEEK_API_KEY=your-deepseek-api-key

# 或其他模型
OPENAI_API_KEY=your-openai-api-key
ZHIPU_API_KEY=your-zhipu-api-key
QWEN_API_KEY=your-qwen-api-key
KIMI_API_KEY=your-kimi-api-key
SILICONFLOW_API_KEY=your-siliconflow-api-key
ANTHROPIC_API_KEY=your-anthropic-api-key
```

### 获取API密钥

#### 国产模型（推荐）
- **DeepSeek**: [https://platform.deepseek.com/](https://platform.deepseek.com/)
- **智谱GLM**: [https://open.bigmodel.cn/](https://open.bigmodel.cn/)
- **通义千问**: [https://dashscope.console.aliyun.com/](https://dashscope.console.aliyun.com/)
- **Kimi Moonshot**: [https://platform.moonshot.cn/](https://platform.moonshot.cn/)
- **SiliconFlow**: [https://www.siliconflow.cn/](https://www.siliconflow.cn/)

#### 国际模型
- **OpenAI**: [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)
- **Anthropic**: [https://console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys)

## 📱 使用说明

### 创建思维导图

1. 点击首页的"新建"按钮
2. 选择模板（空白、项目管理、学习计划等）
3. 输入思维导图标题
4. 开始编辑

### AI生成

1. 点击工具栏的"AI创建"按钮
2. 输入你想要探索的主题
3. 选择AI模型提供商（推荐DeepSeek）
4. 点击"开始生成"

### AI扩展节点

1. 选中你想要扩展的节点
2. 点击工具栏的"AI扩展"按钮
3. 设置子节点数量
4. 选择AI模型并点击"开始扩展"

### XMind导入导出

- **导入**：点击"导入"按钮，拖拽上传.xmind文件
- **导出**：点击"导出"按钮，选择XMind或JSON格式

## 🔧 构建桌面应用

```bash
# 安装依赖
npm install

# 构建Mac应用
npm run tauri:build -- --target universal-apple-darwin

# 构建Windows应用
npm run tauri:build -- --target x86_64-pc-windows-msvc
```

构建完成后，应用将位于 `src-tauri/target/release/bundle/` 目录下。

## 🏗️ 技术栈

- **框架**：Next.js 16 (App Router)
- **桌面**：Tauri 2 (Rust)
- **语言**：TypeScript
- **UI库**：Tailwind CSS + Lucide React
- **思维导图**：React Flow
- **AI集成**：支持7大AI模型提供商
- **状态管理**：Zustand
- **动画**：Framer Motion

## 📄 License

MIT License

---

<!-- andy-author-card:start -->
## 作者 / About the author

**AI酋长Andy（Andy Liu，GitHub/X @AIPMAndy）**：前腾讯/百度 AI 产品专家，大模型独角兽前 VP，现专注 AI + 产品方法论创业。

微信 `AIPMAndy`（备注「mindskill」） · [X @AIPMAndy](https://x.com/AIPMAndy) · [Telegram @AIPMAndy](https://t.me/AIPMAndy) · [个人官网 metaver.vip](https://metaver.vip/)

*AI Chief Andy (Andy Liu, @AIPMAndy on GitHub and X) is a former Tencent and Baidu AI product expert and former VP at an LLM unicorn, now a serial entrepreneur focused on AI and product methodology.*

### 作者的其他项目

- [AndySoul](https://github.com/AIPMAndy/AndySoul)：CLAUDE.md / AGENTS.md 规则模板，让 Claude Code、Codex、Cursor 少犯错
- [DNA Memory](https://github.com/AIPMAndy/dna-memory)：Claude Code、Codex 共用的本地 AI Agent 记忆 MCP
- [SafeSkill](https://github.com/AIPMAndy/safeskill)：装 AI Skill 之前，先扫危险命令、提示注入和密钥泄露
- [OpenClaw Skills 中文精选](https://github.com/AIPMAndy/awesome-openclaw-skills-CN)：OpenClaw Skills 分类整理，附国产模型接入指南
- [Grok Bot 中文攻略](https://aipmandy.github.io/grok-bot-handbook/)：AI Agent 中文教程

<!-- andy-author-card:end -->

---

微信：`AIPMAndy` · 公司官网：[www.a6no1.cn](https://www.a6no1.cn/) · 个人官网：[metaver.vip](https://metaver.vip/)

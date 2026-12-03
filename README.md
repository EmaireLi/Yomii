<div align="center">

<img src="./public/icon/yomii-logo-white.png" alt="Yomii Logo" width="144" />

# Yomii（よみい）

**集多维查词、间隔重复背诵、JLPT 分频测评与双模型 AI 作文批改于一体的日语学习桌面应用**

[![Vue 3](https://img.shields.io/badge/Vue-3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Electron](https://img.shields.io/badge/Electron-42-47848F?style=flat-square&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python_3.11+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Database](https://img.shields.io/badge/Database-SQLite_%2B_MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white)](./docs/DATABASE_DESIGN.md)
[![AI Model](https://img.shields.io/badge/LLM-Qwen3--1.7B_QLoRA_%2B_DeepSeek-7C3AED?style=flat-square)](./backend/training/README.md)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](./docker/compose.yaml)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](./LICENSE)

[界面预览](#-界面预览) · [核心特性](#-核心特性) · [系统架构](#️-系统架构) · [AI 作文引擎](#-ai-作文评测引擎) · [快速开始](#-快速开始) · [Docker 部署](#-docker-容器化部署) · [文档索引](#-文档索引)

</div>

---

## 📖 项目简介

**Yomii** 是一个面向日语学习场景的全栈桌面化学习系统，将**「查词 → 背诵 → 测评 → 写作批改」**四条核心学习链路整合在同一套闭环工作流中。

项目采用前后端分离与双数据库架构：前端基于 **Vue 3 + TypeScript + Element Plus** 构建，支持 Web 端运行与 **Electron** 跨平台桌面打包；后端基于 **FastAPI + SQLModel** 统一管理词库检索、间隔重复（SRS）学习调度、分级能力评估以及异步 AI 作文评测任务，并内置 **Qwen3-1.7B 本地双模型（评分 + 修订）与 DeepSeek API 多路复评择优机制**。

---

## 📸 界面预览

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/assets/screenshots/search.png" alt="智能查词" />
      <br />
      <sub><b>🔍 多维智能查词</b>：支持汉字 / 假名 / 中日释义检索，联动历史记录与生词收藏</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/assets/screenshots/recite.png" alt="闪卡背单词" />
      <br />
      <sub><b>📚 间隔重复闪卡背诵</b>：全键盘快捷交互，支持三级掌握度反馈与薄弱词动态强化</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/assets/screenshots/quiz.png" alt="JLPT 分级测试" />
      <br />
      <sub><b>📝 JLPT 分频智能测试</b>：覆盖 N5–N1 八档词频难度，提供即时解析与能力趋势报告</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/assets/screenshots/essay-report.png" alt="AI 作文评测报告" />
      <br />
      <sub><b>✍️ 双模型 AI 作文批改</b>：JLPT 六维量化评分、修改前后分数对比与逐句润色建议</sub>
    </td>
  </tr>
</table>

---

## ✨ 核心特性

- **🔍 万词级 JLPT 分频词典检索**
  - 内置 **10,171 条**日语核心词汇，按 `N4+N5`、`N3 高频/中低频`、`N2 高频/中低频`、`N1 高频/中频/低频` 精细划分为 **8 档词表**。
  - 支持日语汉字、假名读音、中文释义、日文原义多字段优先级检索，支持一键收藏生词与搜索历史跨端同步。
- **📚 科学的间隔重复（SRS）背词闭环**
  - 支持按目标辞书创建个性化学习计划，支持全键盘操作（`Space` 翻转释义，`←/→` 切换卡片，`1/2/3` 标记「不认识 / 模糊 / 认识」）。
  - 后端实时维护每个词条的复习间隔（`interval`）、难度系数（`ease`）与遗忘次数（`lapse_count`），自动编排今日待复习队列、加量学习与随机强化练习。
- **📝 分频题库与动态能力画像**
  - 基于词库标签动态生成多梯度测试卷，支持倒计时作答与逐题详解。
  - 综合历史测试得分、时间衰减权重、答题速度与发挥稳定性，自动计算 **综合能力分**、**JLPT 等级估算** 与薄弱层级复习建议。
- **✍️ 异步双模型日语作文批改**
  - 提交作文后由后端异步调度评分与修订流水线，前端实时追踪评测进度（待评测 / 评分中 / 修改中 / 已完成）。
  - 从 **任务完成度、语法、词汇、连贯性、自然度、等级匹配度** 六个维度生成结构化报告，包含重点语病定位、逐句修改理由、全文修正稿及修改前后复评分对比。
- **🔌 多形态运行与渐进式降级**
  - 支持 **纯前端 Mock 演示**、**轻量前后端联调**、**本地双模型 + DeepSeek 混合推理** 以及 **Docker Compose 一键全栈容器化部署**，桌面端支持打包为 Windows（NSIS 安装包 / Portable 便携版）与 macOS（DMG / ZIP）应用。

---

## 🏗️ 系统架构

```mermaid
flowchart TB
    subgraph Client["客户端层 (Web & Desktop)"]
        UI["Vue 3 + TypeScript + Element Plus"]
        Desktop["Electron 桌面容器 (Windows / macOS)"]
        Mock["前端 Mock 数据层 (可选离线预览)"]
    end

    subgraph Server["服务端层 (FastAPI)"]
        Auth["JWT 认证与用户中心"]
        Study["词库检索 / 学习计划 / SRS 复习服务"]
        Quiz["分级题库生成与能力评估引擎"]
        EssayOrch["异步作文评测编排器 (ai_evaluation)"]
    end

    subgraph Storage["双数据库存储层"]
        SQLite[("SQLite 静态词典库\nwords / word_tags / quiz_questions")]
        MySQL[("MySQL 8 用户行为库\nusers / word_progress / study_plans\nquiz_sessions / essays / essay_jobs")]
    end

    subgraph AIEngine["AI 作文推理层"]
        ScoreModel["本地评分模型 (:8011)\nqwen3-1.7b-score-merged"]
        RevModel["本地修订模型 (:8012)\nqwen3-1.7b-revision-merged"]
        DeepSeek["DeepSeek API\n在线补充候选与兜底"]
    end

    Desktop --> UI
    UI -. "VITE_USE_MOCK=true" .-> Mock
    UI -- "RESTful API (/api)" --> Auth & Study & Quiz & EssayOrch

    Study & Quiz --> SQLite
    Auth & Study & Quiz & EssayOrch --> MySQL

    EssayOrch --> ScoreModel
    EssayOrch --> RevModel
    EssayOrch --> DeepSeek
```

### 核心设计决策：SQLite + MySQL 双数据库拆分

| 数据库 | 存储引擎 | 承载数据 | 设计考量 |
| :--- | :--- | :--- | :--- |
| **词典与题库库** | `SQLite` | `words`、`word_tags`、`quiz_questions` | 词库体量固定（~1 万词）、读多写少，独立文件便于随项目或镜像直接分发与热替换 |
| **用户与业务库** | `MySQL 8` | 用户账户、收藏、搜索历史、单词 SRS 进度、学习计划、测试会话、作文及异步任务状态 | 高频读写与多表事务更新场景，保障学习流水与异步评测任务状态的一致性与可扩展性 |

### 技术栈一览

| 层级 | 核心技术 | 说明 |
| :--- | :--- | :--- |
| **前端框架** | Vue 3.5, TypeScript 5.9, Vue Router 4, Vite 7 | 组合式 API、路由懒加载、Web / Electron 双路由历史模式适配 |
| **UI 与交互** | Element Plus 2.13, Scoped CSS, Canvas-Nest | 响应式双栏工作台布局、快捷键交互、可视化评分卡片 |
| **桌面应用** | Electron 42, electron-builder 26 | 跨平台窗口管理、NSIS 自定义安装/卸载清理脚本、macOS DMG 打包 |
| **后端服务** | Python 3.11+, FastAPI, SQLModel, AsyncIO | 异步 ORM 会话管理、JWT 鉴权、启动期自动表结构校验与轻量迁移 |
| **AI 与训练** | Qwen/Qwen3-1.7B, PyTorch, Transformers, BitsAndBytes | 4-bit QLoRA 双任务微调、LoRA 权重合并、`BNB 4-bit NF4` 独立量化推理 |
| **部署运维** | Docker, Docker Compose, Nginx, Pytest | CUDA GPU 容器编排、Nginx 反向代理、14 套后端单元与集成测试套件 |

---

## 🧠 AI 作文评测引擎

作文批改模块并非简单的单次 Prompt 调用，而是采用 **「领域微调小模型 + 规则增强 + 在线大模型多路比选」** 的混合编排架构：

1. **双任务 QLoRA 微调与独立量化**
   - 基座模型选用 `Qwen/Qwen3-1.7B`，基于 N5–N1 分级日语学习者语料与高质量标注样本，通过 `4-bit QLoRA` 分别训练 **评分适配器（`score-lora`）** 与 **修订适配器（`revision-lora`）**。
   - 训练完成后将 LoRA 权重合并回基座并执行 **`BNB 4-bit NF4` 量化**，产出两个约 `1.3 GB` 的独立部署模型（`qwen3-1.7b-score-merged` / `qwen3-1.7b-revision-merged`），**推理阶段无需依赖 PEFT**，单张 8 GB 显存显卡或纯 CPU 即可运行。
2. **多候选并行与二次复评择优（Re-scoring Selection）**
   - **原文评分阶段**：本地评分模型与 `DeepSeek` 评分候选共同参与，后端校验结构完整性与分项一致性后择优采纳。
   - **作文修订阶段**：同时生成「本地修订模型候选」、「规则增强候选」与「DeepSeek 修订候选」，通过评分器对各候选修正稿进行**二次复评**，自动选出质量提升最显著且贴合目标 JLPT 等级的版本返回前端。

```mermaid
flowchart LR
    Submit["用户提交日语作文\n(话题 + 目标等级 N5~N1)"] --> Job["创建异步评测任务\nessay_jobs"]
    Job --> ScoreStage["多路评分比较\n本地 Qwen3 Score + DeepSeek"]
    ScoreStage --> ScoreOut["择优生成原文六维报告\nscoreReport"]
    ScoreOut --> RevStage["多路修订候选生成\n本地 Qwen3 Revision / 规则增强 / DeepSeek"]
    RevStage --> Rescore["候选修正稿二次复评比选\n校验分数提升与等级匹配"]
    Rescore --> FinalReport["持久化完整批改报告\n问题定位 + 逐句建议 + 修正版"]
```

<details>
<summary><b>📊 点击展开：N5–N3 真实日语作文批改与提分示例</b></summary>

<br />

**示例一：天気（目标等级 N5）**

| 维度 | 内容 |
| :--- | :--- |
| **学习者原文** | 今日はいい天気です。空が青いです。温かいです。散歩に行きます。友達を誘います。一緒に公園に行きます。楽しいです。 |
| **原文评分** | **Overall 28**（语法 24 / 词汇 34 / 连贯性 26 / 自然度 28） |
| **核心诊断** | 短句机械堆砌，缺乏并列与顺接连接；「いい天気です。空が青いです。温かいです。」可自然合并。 |
| **模型修正版** | 今日は天気が良く、空が青くて温かいです。友達を誘って一緒に公園に行きます。楽しいです。 |
| **复评分数** | **Overall 42（+14）**（语法 38 / 词汇 45 / 连贯性 40 / 自然度 41） |

**示例二：買い物（目标等级 N4）**

| 维度 | 内容 |
| :--- | :--- |
| **学习者原文** | 昨日、友達と駅前のショッピングモールに行きました。セールをやっていて、服が安くなっていました。私は青いセーターを買いました。友達は靴を買いました。その後、カフェでお茶をしました。抹茶ラテが美味しかったです。値段はちょっと高かったですが、楽しい一日でした。 |
| **原文评分** | **Overall 44**（语法 40 / 词汇 46 / 连贯性 42 / 自然度 41） |
| **核心诊断** | 「私は〜を買いました。友達は〜を買いました。」句式重复；「お茶をしました」与后文「抹茶ラテ」衔接可更具体紧凑。 |
| **模型修正版** | 昨日、友達と駅前のショッピングモールに行きました。セールをやっていて服が安くなっていました。私は青いセーターを、友達は靴を買いました。その後、カフェで抹茶ラテを飲みました。値段はちょっと高かったですが、とても楽しい一日でした。 |
| **复评分数** | **Overall 58（+14）**（语法 54 / 词汇 58 / 连贯性 56 / 自然度 55） |

**示例三：スキー（目标等级 N3）**

| 维度 | 内容 |
| :--- | :--- |
| **学习者原文** | 先月、友達と長野にスキーに行きました。初めてのスキーで、最初は立つことすらできませんでしたが、インストラクターが丁寧に教えてくれて、最終日にはなんとか滑れるようになりました。日本のスキー場は設備が整っていて、初心者でも安心です。滑り終えた後の温泉も最高でした。 |
| **原文评分** | **Overall 65**（语法 61 / 词汇 66 / 连贯性 64 / 自然度 62） |
| **核心诊断** | 「教えてくれて」可升级为更得体的授受敬语表达「指導してくださり」；结尾口语化「最高でした」可润色以增强 N3 书面表现力。 |
| **模型修正版** | 先月、友達と長野にスキーに行きました。初めてのスキーで当初は立つことすらできませんでしたが、インストラクターが丁寧に指導してくださり、最終日にはなんとか滑れるようになりました。日本のスキー場は設備が整っており初心者でも安心です。滑走後の温泉も格別で、至福のひとときでした。 |
| **复评分数** | **Overall 78（+13）**（语法 74 / 词汇 78 / 连贯性 76 / 自然度 75） |

</details>

---

## 🚀 快速开始

### 环境要求

- **Node.js**：`20.19+` 或 `22.12+`（含 npm 10+）
- **Python**：`3.11+`
- **MySQL**：`8.0+`（仅在连接真实后端时需要）
- **GPU（可选）**：支持 CUDA 的 NVIDIA 显卡（8 GB+ 显存推荐，用于本地 4-bit 作文模型加速推理；无独显亦可使用 CPU 模式或 Mock 模式）

### 1. 克隆项目与安装前端依赖

```bash
git clone https://github.com/EmaireLi/Yomii.git
cd Yomii
npm install
```

### 2. 配置环境变量

前后端共用项目根目录下的 `.env` 文件，复制模板并按需修改：

```bash
cp .env.example .env
```

核心配置项说明：

```env
# 前端接口与运行模式
VITE_API_URL=http://127.0.0.1:8000/api
VITE_USE_MOCK=false

# MySQL 用户行为数据库
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=password
MYSQL_DATABASE=yomii

# 本地双模型推理服务（留空则自动降级为内置保守/Mock 评测结果）
ESSAY_SCORE_MODEL_URL=http://127.0.0.1:8011/infer
ESSAY_SCORE_MODEL_NAME=qwen3-1.7b-score-merged
ESSAY_REVISION_MODEL_URL=http://127.0.0.1:8012/infer
ESSAY_REVISION_MODEL_NAME=qwen3-1.7b-revision-merged

# DeepSeek 在线候选与兜底（可选）
DEEPSEEK_API_KEY=your_deepseek_api_key
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-v4-flash
```

### 3. 选择运行方式

#### 方式一：纯前端快速预览（Mock 模式，零后端依赖）

适合快速浏览 UI 页面与基础交互，无需配置 Python 与数据库：

```bash
VITE_USE_MOCK=true npm run dev
```

浏览器访问 `http://127.0.0.1:5173` 即可体验。

#### 方式二：前后端标准联调（轻量后端 + Web / Electron）

不启用本地大模型推理时，只需安装轻量级运行时依赖 `requirements.runtime.txt`：

```bash
# 终端 1：安装轻量后端依赖并启动 FastAPI
cd backend
pip install -r requirements.runtime.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

> **提示**：请确保本地已创建名为 `yomii` 的 MySQL 数据库（后端启动时会自动建表与补齐字段），且 `backend/data/dictionary.db` 词典文件已就绪（可通过 `python backend/scripts/import.py` 从词表语料导入生成）。若暂未启动本地模型服务，可将 `.env` 中的 `ESSAY_SCORE_MODEL_URL` 与 `ESSAY_REVISION_MODEL_URL` 留空。

```bash
# 终端 2：启动 Web 前端开发服务器
npm run dev

# 或者启动 Electron 桌面开发窗口
npm run electron
```

- **Web 前端地址**：`http://localhost:5173`
- **后端 Swagger 文档**：`http://127.0.0.1:8000/api/docs`

#### 方式三：完整双模型 AI 作文评测模式

安装包含模型推理与量化组件的完整依赖 `requirements.txt`，并分别启动评分模型与修订模型服务（详细模型准备与微调步骤见 [训练与部署说明](./backend/training/README.md)）：

```bash
cd backend
pip install -r requirements.txt

# 终端 3：启动评分模型服务（CUDA 4-bit 量化）
python training/serve_qwen_adapter.py \
  --task score \
  --model models/qwen3-1.7b-score-merged \
  --model-version qwen3-1.7b-score-merged \
  --port 8011 --device-map auto --quantize bnb-nf4

# 终端 4：启动修订模型服务（CUDA 4-bit 量化）
python training/serve_qwen_adapter.py \
  --task revision \
  --model models/qwen3-1.7b-revision-merged \
  --model-version qwen3-1.7b-revision-merged \
  --port 8012 --device-map auto --quantize bnb-nf4
```

<details>
<summary>💻 无 NVIDIA 显卡 / macOS CPU 推理启动命令</summary>

```bash
cd backend

# 评分模型（CPU 模式）
python training/serve_qwen_adapter.py \
  --task score \
  --model models/qwen3-1.7b-score-merged \
  --model-version qwen3-1.7b-score-merged \
  --port 8011 --device-map cpu

# 修订模型（CPU 模式）
python training/serve_qwen_adapter.py \
  --task revision \
  --model models/qwen3-1.7b-revision-merged \
  --model-version qwen3-1.7b-revision-merged \
  --port 8012 --device-map cpu
```

</details>

---

## 🐳 Docker 容器化部署

仓库内置 `docker/compose.yaml`，可一键编排 `mysql`、`score-model`、`revision-model`、`api` 与 `frontend`（Nginx）五个服务容器：

1. **前置条件**：宿主机已安装 Docker、Docker Compose 与 **NVIDIA Container Toolkit**，且本地已准备好 `backend/data/dictionary.db` 与 `backend/models/` 模型权重目录。
2. **创建容器环境变量并启动服务**：

```bash
cp docker/.env.docker.example .env.docker
docker compose -f docker/compose.yaml up -d --build
```

启动完成后访问 `http://localhost:8080` 即可使用完整 Web 服务（Nginx 自动将 `/api` 反向代理至后端容器）。

---

## 📦 常用脚本与桌面端打包

```bash
# 前端 Web 开发热重载
npm run dev

# Electron 桌面端开发调试
npm run electron

# TypeScript 全量类型检查
npm run type-check

# 构建 Web 前端生产产物
npm run build

# 打包 Windows 桌面安装包（NSIS + Portable）
npm run build:win

# 打包 macOS 桌面应用（DMG + ZIP）
npm run build:mac

# 运行后端自动化测试套件
cd backend && pytest
```

---

## 📂 目录结构

```text
Yomii/
├── backend/                     # FastAPI 后端、数据脚本与模型工程
│   ├── app/                     # 核心业务代码（api / core / db / models / schemas / services）
│   ├── scripts/                 # SQLite 词库导入、数据集构造与兜底测试脚本
│   ├── tests/                   # Pytest 单元与集成测试套件
│   ├── training/                # Qwen3-1.7B QLoRA 训练、合并量化与推理服务脚本
│   ├── requirements.runtime.txt # 纯后端 API 轻量运行依赖
│   └── requirements.txt         # 含本地大模型训练/推理的完整依赖
├── build/                       # Electron NSIS 安装器自定义脚本
├── docker/                      # Docker 多阶段构建文件、Nginx 配置与 Compose 编排
├── docs/                        # 项目核心技术文档与界面截图资源
├── electron/                    # Electron 主进程、Preload 预加载与开发启动脚本
├── public/                      # 应用图标与静态公共资源
├── src/                         # Vue 3 + TypeScript 前端源码
│   ├── api/                     # 统一 API 客户端（支持真实后端与 Mock 切换）
│   ├── composables/             # 本地缓存与状态复用 Hooks
│   ├── router/                  # 路由配置（自动适配 Web History / Electron Memory 模式）
│   ├── types/                   # 全局 TypeScript 接口与数据结构定义
│   ├── utils/                   # 辞书常量与本地演示数据
│   └── views/                   # 六大核心业务视图（首页 / 查词 / 背词 / 收藏 / 测试 / 作文）
├── .env.example                 # 前后端统一环境变量模板
├── package.json                 # 前端工程与 Electron 打包配置
└── README.md                    # 项目主文档
```

---

## 📖 文档索引

| 文档 | 说明 |
| :--- | :--- |
| **[文档总索引](./docs/README.md)** | 仓库文档维护结构与推荐阅读顺序 |
| **[项目总览](./docs/00-PROJECT/PROJECT_OVERVIEW.md)** | 系统定位、功能边界与核心架构摘要 |
| **[快速开始指南](./docs/01-GETTING_STARTED/QUICK_START.md)** | 页面交互说明、快捷键列表与日常使用技巧 |
| **[API 接口参考](./docs/02-REFERENCE/API_REFERENCE.md)** | 前后端 RESTful 接口契约与请求响应示例 |
| **[数据库设计文档](./docs/DATABASE_DESIGN.md)** | SQLite 词典库与 MySQL 业务库 ER 结构详解 |
| **[开发维护指南](./docs/03-DEVELOPMENT/DEVELOPER_GUIDE.md)** | 前后端开发规范与模块扩展指引 |
| **[后端服务说明](./backend/README.md)** | FastAPI 目录职责、依赖拆分与服务启动说明 |
| **[双模型训练与部署](./backend/training/README.md)** | Qwen3-1.7B 数据生成、QLoRA 微调、NF4 量化与推理说明 |

---

## 📄 许可证

本项目基于 [MIT License](./LICENSE) 开源。

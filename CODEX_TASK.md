# Codex Task：为 IP Lab 创建 GitHub 项目仓库

你是我的工程助手。请帮我在本地创建一个适合提交到 GitHub 的项目仓库，项目名为：

IP-Lab-AI-Video-Analysis-Agent

## 重要原则

1. 不要夸大项目进度。
2. 不要写虚假的学校、专业、身份或履历。
3. 不要上传未授权视频素材、用户隐私数据、API Key、Cookie、Token。
4. 仓库重点展示项目方向、方法论、Prompt、MVP 计划和示例输出结构。
5. 文风要专业、清晰、适合黑客松评委快速理解。

## 项目定位

IP Lab 是一个面向个人 IP、企业创始人 IP、教育知识类团队和品牌内容团队的 AI 视频拉片与内容增长 Agent。它帮助用户把爆款视频从「看过」变成可复用的内容资产，并进一步生成选题、脚本、账号策略和商业转化建议。

## 请创建以下目录结构

```text
IP-Lab-AI-Video-Analysis-Agent/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── PROJECT_BRIEF.md
│   ├── NINE_STEP_ANALYSIS.md
│   └── MVP_PLAN.md
├── prompts/
│   ├── nine_step_analysis_prompt.md
│   └── asset_card_prompt.md
└── examples/
    ├── sample_input.md
    └── sample_output_structure.md
```

## README.md 要包含

1. 项目名称
2. 一句话介绍
3. 项目背景
4. 目标用户
5. 当前进展
6. 核心工作流
7. 九步拉片分析模块
8. 核心输出
9. 与普通 AI 文案工具的区别
10. 黑客松 MVP 计划
11. 希望验证的核心假设
12. 希望寻找的伙伴
13. 项目长期愿景
14. 项目状态说明
15. Founder 信息：Himmel，AI 应用型 Builder / 内容 IP 实践者 / Prompt 与 Agent 工作流设计者

## docs/PROJECT_BRIEF.md 要包含

- 项目名称
- 项目定位
- 解决的问题
- 目标用户
- 核心价值

## docs/NINE_STEP_ANALYSIS.md 要包含九个模块

1. 基本信息识别
2. 内容结构拆解
3. 人物 / IP 设定分析
4. 用户痛点识别
5. 情绪节奏分析
6. 金句与表达方式提取
7. 传播机制分析
8. 商业转化逻辑分析
9. 可复制打法生成

## docs/MVP_PLAN.md 要包含

- MVP 目标
- MVP 核心功能
- Day 1-2、Day 3-4、Day 5-6、Day 7-9、Day 10-12、Day 13-14 阶段计划

## prompts/nine_step_analysis_prompt.md 要包含

一个可直接用于 AI Agent 的九步拉片分析 Prompt，要求输出结构化报告，并强调不要泛泛总结，必须解释为什么有效，必须区分可以复制和不能照搬。

## prompts/asset_card_prompt.md 要包含

一个内容资产卡片生成 Prompt，输出标题资产、开头钩子资产、人设资产、情绪资产、转化资产、选题资产和脚本资产。

## examples/sample_input.md 要包含

一份示例输入结构，包括视频基本信息、视频文案/字幕、画面描述/抽帧信息、用户自身信息。

## examples/sample_output_structure.md 要包含

以下输出结构说明：

```text
01_九步拉片分析报告.md
02_内容资产复利卡片.md
03_快速回看与行动建议.md
04_企业适配策略报告.md
05_选题与脚本生成.md
06_质量检查.md
```

## 完成后请执行

1. 检查所有 Markdown 是否能正常显示。
2. 检查是否有虚假身份、API Key、隐私数据。
3. 输出本地文件路径。
4. 告诉我下一步如何上传到 GitHub。

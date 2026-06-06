# igocan-yewu-luopan · 业务罗盘

> 作者 igocan，更多 skill 欢迎访问我的 GitHub，好用欢迎给星星 [igocan-AI](https://github.com/igocan-AI)

[![Stars](https://img.shields.io/github/stars/igocan-AI/igocan-yewu-luopan?style=social)](https://github.com/igocan-AI/igocan-yewu-luopan/stargazers)
[![Forks](https://img.shields.io/github/forks/igocan-AI/igocan-yewu-luopan?style=social)](https://github.com/igocan-AI/igocan-yewu-luopan/network/members)
[![Release](https://img.shields.io/github/v/release/igocan-AI/igocan-yewu-luopan?label=version)](https://github.com/igocan-AI/igocan-yewu-luopan/releases)
[![Downloads](https://img.shields.io/github/downloads/igocan-AI/igocan-yewu-luopan/total?label=downloads)](https://github.com/igocan-AI/igocan-yewu-luopan/releases)
[![Visitors](https://visitor-badge.laobi.icu/badge?page_id=igocan-AI.igocan-yewu-luopan)](https://github.com/igocan-AI/igocan-yewu-luopan)

## Skill标签

`igocan-ai` `igocan-automation` `igocan-tools`

## 触发提示词

安装后在对话中输入以下任一关键词即可唤起本 Skill：

| 类型 | 提示词示例 |
|------|----------|
| 标准命令 | `/igocan-yewu-luopan` |
| 核心关键词 | 「业务罗盘」「业务周报」「国际站询盘分析启用」 |
| 业务场景 | 「国际站分析」「询盘质检」「买家画像提取」 |
| 自然语言 | 「生成上周周报」「客服绩效周报」「分析上周聊天数据」「抓取询盘及 TM 沟通内容做客户分析」「店铺接待诊断跟询盘分析」 |

> 触发后 Skill 会按 4 步流程执行：确定时间范围 → MCP 诊断数据采集 → 会话数据采集 → 数据汇总分析（绩效表 / 对标表 / 质检表 / 客户表）。

## 技术栈

- AI Agent Prompt Engineering (Skill Markdown)
- MCP 接口数据采集（询盘/会话/质检）
- Python 脚本翻页采集与去重
- 结构化业务周报生成

## 快速运行

1. 将 `SKILL.md` 安装到支持 Skill 加载的 AI Agent 平台（如 QoderWork）
2. 唤起命令：对话中输入「业务罗盘」「业务周报」「国际站询盘分析启用」或 `/igocan-yewu-luopan`
3. 按引导完成询盘分析与业务周报生成

## 项目说明

业务罗盘是面向阿里国际站 B 端商家的**询盘分析与客服业务周报生成工具**，以 AI Skill 形式实现自动化数据采集与洞察输出，为业务决策提供"罗盘"级方向指引。

核心能力覆盖：

- **整体接待数据**：店铺核心指标与行业对比
- **业务员接待分析**：绩效指标与质检改进方向
- **询盘买家分析**：询盘总揽、客户意向画像、产品热度分析

严守数据真实性铁律：所有数字均来自 MCP 接口真实返回或采集的实际会话内容，绝不虚构。

## 目录结构

```
igocan-yewu-luopan/
├── SKILL.md           # 核心Skill源码（安装文件）
├── igocan-tags.md     # 品牌Skill标签清单
├── .gitignore         # Git忽略文件
└── README.md          # 项目说明（本文件）
```

## 版权声明

作者 igocan，更多 skill 欢迎访问我的 GitHub，好用欢迎给星星

GitHub: [igocan-AI](https://github.com/igocan-AI)

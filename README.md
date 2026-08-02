# 灵蟹螃蟹正文配图

一个面向 Codex 的中文正文配图 Skill。它把文章中的关键判断、流程、状态和隐喻，转成纯白背景、黑色手绘线稿、少量红橙蓝批注的 16:9 横版插图。

默认视觉 IP 是“灵蟹创作”的红色几何螃蟹。螃蟹会参与画面的核心动作，而不是作为角落里的装饰。

## 适合做什么

- 为公众号文章、博客、活动公告和方法论内容设计配图
- 先分析正文并输出 4–8 张 shot list
- 生成单张或成组的 16:9 正文配图
- 去除错误标题、减少文字、增强螃蟹参与感

## 安装

```bash
git clone https://github.com/Sandrasslc/lingxie-crab-illustrations.git
cp -R lingxie-crab-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后可以这样调用：

```text
Use $lingxie-crab-illustrations 为这篇中文内容设计并生成 5 张灵蟹螃蟹手绘正文配图。
```

## 仓库结构

```text
SKILL.md                      # 工作流与调用规则
agents/openai.yaml            # Codex 展示与默认提示
assets/crab_logo_reference.png
references/                   # 画风、角色、构图、提示词与 QA 规则
```

## 视觉原则

- 16:9 横版、纯白背景、大量留白
- 黑色手绘线稿，少量红色、橙色、蓝色中文批注
- 一张图只表达一个核心动作、结构、状态或隐喻
- 螃蟹必须参与核心动作
- 避免 PPT 信息图、商业插画、幼稚卡通和旧案例复刻

## 致谢与许可

本项目基于 Ian 的 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) 改编，保留原项目署名。代码与文档按 [MIT License](LICENSE) 发布。

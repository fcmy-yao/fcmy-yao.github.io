---
title: Google Antigravity（反重力）完整配置攻略：汉化、思考翻译与效率插件
date: 2026-12-21 16:25:00
categories:
  - AI 教程
tags:
  - Antigravity
  - AI 编程
  - 工具配置
  - 转载
---

> 本文内容整理自 [赛博鸡蛋 · Google Antigravity 完整配置攻略](https://docs.saibodan.com/antigravity/)（已去除站内推广链接），原文版权归原作者所有。

Google Antigravity（反重力）默认是全英文界面，AI 的思考过程也是英文。本文整理了从基础登录准备、中文界面与思考翻译，到效率插件和 Codex 后台协作的完整配置思路。

> **防封提醒**：不要将谷歌账号或 Antigravity 接入第三方反代、协议转发或本地网关调用接口，容易触发账号封禁（`disabled`）。日常请直接使用官方桌面客户端。

## 一、登录前准备

1. **固定网络节点**：建议固定在美国、日本、新加坡或台湾，避免频繁切区。Windows 登录若一直转圈，可在代理软件中开启 TUN 模式排查。
2. **完成 18+ 年龄验证**：若登录后发现高阶模型置灰不可选，访问 `myaccount.google.com/age-verification` 完成年龄验证，通过后彻底退出客户端重新登录。

## 二、中文界面、皮肤与思考过程免费翻译（Obsidian Prism）

通过开源项目 [RMvdesi/obsidian-prism](https://github.com/RMvdesi/obsidian-prism)（黑曜棱镜）可以实现：

- **全简体中文界面且更新不掉**：走本地实时加载，不直接修改原版安装包 `app.asar`；
- **四套深浅皮肤**：深空黑曜、暖炭玄岩、白昼冷晶、暖白画册，附带 512K 上下文进度提示；
- **思考过程翻译**：支持免费机器翻译或 AI 流式翻译，可选仅中文或中英双语对照。

前置依赖为 **Git** 和 **Node.js 22+**。安装完成后，在客户端左下角 **设置 → 外观 → Obsidian Prism** 中即可切换配色、翻译模式和纯聊天（Chat）模式。

**Windows 常见小坑：**
- 若此前装过旧版改包汉化导致底栏文字重叠，先卸载还原旧汉化包（或重装客户端）再装黑曜棱镜。
- 若侧栏插件报错 `'ELECTRON_RUN_AS_NODE' is not recognized` 或 `exit status 1`，把 `plugins/obsidian-prism/sidecars/daemon/sidecar.json` 里的 `"node"` 改为本机 `node.exe` 的完整绝对路径即可。

## 三、两个推荐的效率插件（按需选装）

### 1. agy-fast：提速、省额度

将多次零碎的文件搜索、修改、检查合并为本地批量调用，减少对话轮次、降低额度消耗。项目地址：[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)。

Windows 用户可在 PowerShell 中运行：

```powershell
irm https://raw.githubusercontent.com/INK-Q/agy-fast/main/install.ps1 | iex
```

> 若此前装过 `agy-dart` 等同类插件，保留一个即可避免冲突。

### 2. Sidecar Studio：右侧栏直接预览文档

支持在右侧栏直接预览 Word、Excel、PPT、PDF、Markdown 及图片视频，并可划词引用发给 AI 修改。项目地址：[burnerous/antigravity-sidecar-studio](https://github.com/burnerous/antigravity-sidecar-studio)。

同样注意在 Windows 下检查 `sidecars/studio/sidecar.json` 中的 `command`，建议使用 `node.exe` 的绝对路径。

## 四、日常使用小技巧

- **工程模式 ↔ Chat 模式**：在黑曜棱镜 Beta 中开启 Chat 模式后，写长文或理思路时可切到 Chat 模式，避免 AI 误改项目文件。
- **轻活、重活分开选模型**：简单查资料、改几行字用轻量模型，复杂规划与大改动再切高阶模型。

## 五、进阶玩法：后台指挥 Codex 干重活

如果你同时有 ChatGPT Plus/Pro 订阅并在本地登录了 Codex CLI，可以借助开源项目 [keli-wen/cospan](https://github.com/keli-wen/cospan) 打通 Antigravity 与 Codex：

- 让 Antigravity 负责理需求、看全局与中文沟通；
- 把大范围查代码、多文件重构或代码审查（只读模式）派给后台 Codex 执行，再由 Antigravity 核对结果。

这样既能充分利用已有订阅额度，又能为 Antigravity 节省配额。

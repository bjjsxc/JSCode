<p align="center">
  <img src="docs/assets/cover-wechat-public-beta.png" alt="久胜 Code 公测版 — 我们做了一个工作台，把多个 AI 编程助手放在了一起" width="100%" />
</p>

<h1 align="center">久胜 Code 公测版</h1>

<p align="center">
  <strong>我们做了一个工作台，把多个 AI 编程助手放在了一起</strong><br/>
  保留你原有的 Codex、Cursor 等原生工具与套餐，在一个本地工作台里管理多个 AI 编程助手、历史对话与开发任务。
</p>

<p align="center">
  <a href="https://jscode.bjjsxc.com.cn/"><strong>官网免费下载</strong></a> ·
  <a href="#九项日常体验">九项核心体验</a> ·
  <a href="#支持平台与公测入口">支持平台</a> ·
  <a href="#公测反馈群">公测微信群</a> ·
  <a href="https://github.com/bjjsxc/JSCode/issues">提交 Issue</a> ·
  <a href="#仓库目录与说明">仓库目录</a>
</p>

---

你现在同时在用几个 AI 编程助手？

一个在帮你重构代码，一个在排查 Bug，还有一个正在补充测试用例。它们分散在不同的窗口里，各自保留着不同的对话记录。你需要来回切换，确认任务进度，寻找昨天没有完成的工作。

AI 能帮你同时处理越来越多的任务，管理这些任务却开始占用你的时间。这也是我们开发久胜 Code 的原因。

**久胜 Code，一款本地多 Agent 编程工作台。** 为中国本土 AI 开发者提供本地 AI Coding 交互界面——让你继续享受各家 Coding 套餐的价格优惠，尽可能保留各家原生工具的性能优化，在一个地方管理多个 AI 编程助手、历史对话与开发任务。

**久胜 Code 公测版**现已开放免费公测。

---

## 九项日常体验

### 01 一键安装

内置适配 Antigravity、OpenAI Codex、Cursor Agent、OpenCode、TRAE、Kimi Code 等十余款原生 harness（同时支持自定义 ACP 及自带 Key 的久胜原生 harness），缺项可直接在软件内通过官方源一键安装、更新与授权，省去繁琐的环境配置。

<p align="center">
  <img src="docs/assets/demo-01-install.gif" alt="01 一键安装：内置适配十余款原生 harness，支持官方源一键安装与更新" width="860" />
</p>

### 02 一键适配

自动识别本机已配置的原生工具与模型目录，直接沿用你原有的订阅套餐与原厂优化。

<p align="center">
  <img src="docs/assets/demo-02-adapt.gif" alt="02 一键适配：自动识别本机已有原生工具、模型目录与订阅套餐" width="860" />
</p>

### 03 一键导入

支持将 Antigravity、Codex、OpenCode、TRAE、Kimi Code、Qoder 等工具中最近 30 天的历史对话一键导入，自动按代码仓库归属至对应项目，直接继续手头任务。

<p align="center">
  <img src="docs/assets/demo-03-import.gif" alt="03 一键导入：一键导入近 30 天历史对话并按仓库自动归属项目" width="860" />
</p>

### 04 对话中随时切模型与思考强度

无需新建会话，在输入框右下角就能直接切换不同原生 harness 下的模型或自定义 API 模型，并按任务难易用侧边滑块实时调节思考强度；高频使用的模型点一下星标即可收入「收藏模型」置顶分组（支持拖拽排序与快捷键直选），写代码时切模型更顺手。

<p align="center">
  <img src="docs/assets/demo-04-model-switch.gif" alt="04 对话中随时切模型与思考强度：支持收藏模型置顶与侧边滑块调节" width="860" />
</p>

### 05 专注眼前的事（邮箱式对话列表）

面对并行运行的多个 Agent，侧栏采用类似收件箱的待办管理方式——已处理对话随手收起（支持 5 秒内撤销），暂不紧急的任务可设为「稍后出现」按时回浮，让界面只保留当下需要关注的事项。

<p align="center">
  <img src="docs/assets/demo-05-inbox.gif" alt="05 邮箱式对话列表：随手收起、5 秒撤销与稍后出现按时回浮" width="860" />
</p>

### 06 跨线程协作

不同项目、不同设备、不同原生 harness 下的独立对话可以直接互通协作，按分工向其他会话派发任务、自动唤醒执行并回传结果；输入框中键入 `@` 即可快速引用任意会话，点击协作回执还可在右侧分栏并排对照查看，前后端联调或跨仓库排查更连贯。

<p align="center">
  <img src="docs/assets/demo-06-cross-thread.gif" alt="06 跨线程协作：跨项目、跨设备、跨原生 harness 互通派发与分栏对照" width="860" />
</p>

### 07 多风格、多配色界面

提供经典、磨砂玻璃、简约三种界面风格，内置经典浅色、经典深色、纸墨、雾林、极夜、暮紫六套主题配色，并支持全局强调色、背景与消息气泡样式自定义，长期编码也能调出顺眼的工作台。

<p align="center">
  <img src="docs/assets/demo-07-appearance.gif" alt="07 多风格多配色界面：3 种界面风格与 6 套主题配色自由定制" width="860" />
</p>

### 08 项目独立配色（防止项目串台）

支持为不同项目分别设置专属颜色（内置多款主题色并支持自定义），侧栏项目卡片与对话画布会同步染上对应色系；同时在多个代码库之间来回切换时，扫一眼就能确认当前所在项目，避免发错指令、改错仓库。

<p align="center">
  <img src="docs/assets/demo-08-project-colors.gif" alt="08 项目独立配色：侧栏卡片与对话画布同步染色，防止项目串台" width="860" />
</p>

### 09 真实 Token 用量统计

本机汇总 Antigravity、Codex、OpenCode、Qoder 等来源的真实 Token 消耗，一屏查看每日多模型趋势、7×24 分时活跃与 API 等值费用，并自动按运行时、模型和项目归因拆分，同时用多家套餐也账目清晰。

<p align="center">
  <img src="docs/assets/demo-09-usage.gif" alt="09 真实 Token 用量统计：多模型趋势、分时热力与按项目归因拆分" width="860" />
</p>

---

## 支持平台与公测入口

- **支持平台**：Windows 10/11（x64）、macOS 13+ Apple Silicon（暂不支持 Intel Mac）、Ubuntu 24.04 LTS（x64）
- **官网下载**：<https://jscode.bjjsxc.com.cn/>
- **问题与建议反馈**：[GitHub Issues](https://github.com/bjjsxc/JSCode/issues)

**久胜 Code 公测版**现已免费开放下载。它不会改动你原有的工具与订阅，装好即可自动识别本机环境、导入近 30 天对话，几分钟就能在真实项目里验证顺不顺手；公测期间提交 Issue 或加入微信群可直接与研发团队沟通，真实场景中的兼容问题与工作流需求会优先进入后续迭代。

### 公测反馈群

<p align="center">
  <img src="docs/assets/qrcode-public-beta-group.png" alt="久胜 Code 公测反馈群二维码" width="220" /><br/>
  <sub>微信 / 企业微信扫码加入「久胜 Code 公测反馈群」（当前二维码有效期至 1 月 4 日，定期更换维护；如过期可通过官网或 Issue 获取最新入口）</sub>
</p>

---

## 仓库目录与说明

久胜 Code 目前免费使用，客户端闭源。本仓库提供公开发行资源、插件接口协议和可供改造的测试插件，第三方资源的署名与许可随包保留：

- [技能与专家目录](market/README.md)
- [插件开发与发行协议](plugins/README.md)
- [测试插件示例](plugins/distribution-check)

---

*久胜 Code 公测版由北京久胜云数科技有限公司独立开发和提供。文中提及的第三方产品名称及商标归各自权利人所有，仅用于客观说明本地兼容性，与相关厂商无官方合作、隶属或背书关系。*

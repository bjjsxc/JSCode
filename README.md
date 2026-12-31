<p align="center">
  <img src="docs/assets/cover-wechat-public-beta.png" alt="久胜 Code 公测版 — 把多个 AI 编程助手放进同一个本地工作台" width="100%" />
</p>

<h1 align="center">久胜 Code 公测版</h1>

<p align="center">
  <strong>把多个 AI 编程助手，放进同一个本地工作台</strong><br/>
  免账号登录，免费开放下载。沿用你原有的 Codex、Cursor 等原生工具与订阅套餐，在一个本地工作台里管理多个 AI 编程助手、历史对话与开发任务，电脑端多项目并行，手机扫码随身接续。
</p>

<p align="center">
  <a href="https://jscode.bjjsxc.com.cn/?utm_source=github&amp;utm_medium=repo&amp;utm_campaign=public_beta_202612&amp;utm_content=p027"><strong>官网免费下载</strong></a> ·
  <a href="https://jscode.bjjsxc.com.cn/help/?utm_source=github&amp;utm_medium=repo&amp;utm_campaign=public_beta_202612&amp;utm_content=p027">在线用户手册</a> ·
  <a href="#九项核心体验">九项核心体验</a> ·
  <a href="#手机随身接续">手机随身接续</a> ·
  <a href="#支持平台与公测入口">支持平台</a> ·
  <a href="#常见问答">常见问答</a> ·
  <a href="#公测反馈群">公测微信群</a> ·
  <a href="https://github.com/bjjsxc/JSCode/issues">提交 Issue</a> ·
  <a href="#仓库目录与说明">仓库目录</a>
</p>

---

你现在同时在用几个 AI 编程助手？

一个在帮你重构代码，一个在排查 Bug，还有一个正在补充测试用例。它们分散在不同的窗口里，各自保留着不同的对话记录。你需要来回切换，确认任务进度，寻找昨天没有完成的工作。

AI 能帮你同时处理越来越多的任务，管理这些任务却开始占用你的时间。这也是我们开发久胜 Code 的原因。

**久胜 Code（JiushengCode）是一款本地多 Agent AI 编程工作台**，面向中国本土开发者与编程新手打造——让你继续享受各家 Coding 套餐的价格优惠，尽可能保留各家原生工具的性能优化，在一个地方统一指挥多个 AI 编程助手协同开发。

- **三栏多 Agent 主工作台**：左栏管理多项目与收件箱任务队列，中栏与多个原生工具并行对话，右栏直接预览文档、代码与网页效果。
- **沿用原有工具与订阅**：内置适配 Antigravity、OpenAI Codex、Cursor Agent、OpenCode、TRAE、Kimi Code、Qoder 等十余款原生编程工具，同时支持自定义 ACP 与自带 API Key。
- **免登录、免费、本地优先（Local First）**：公测版免账号登录、免费开放下载使用；项目代码、密钥、会话记录与偏好配置均保存在你自己的开发设备上。
- **桌面与手机随身协同**：支持 Windows / macOS / Ubuntu 桌面端，并支持手机浏览器扫码直连本机工作台（PWA），离开工位也能继续推进。

---

## 九项核心体验

### 01 一键安装

内置适配 Antigravity、OpenAI Codex、Cursor Agent、OpenCode、TRAE、Kimi Code、Qoder 等十余款原生编程工具（同时支持自定义 ACP 与自带 API Key），缺项可直接在软件内通过官方源一键安装、更新与授权，实时查看安装进度，省去繁琐的环境配置。[查看智能体安装指南 ↗](https://jscode.bjjsxc.com.cn/help/?article=agents-1)

<p align="center">
  <img src="docs/assets/demo-01-install.gif" alt="01 一键安装：内置适配十余款原生编程工具，支持官方源一键安装、更新与授权" width="860" />
</p>

### 02 一键适配

开启开关即可自动探测本机已配置的原生工具与模型目录，直接沿用你原有的订阅额度与原厂性能优化，并支持从官方 ACP 目录一键扩展。[查看模型与授权适配 ↗](https://jscode.bjjsxc.com.cn/help/?article=agents-2)

<p align="center">
  <img src="docs/assets/demo-02-adapt.gif" alt="02 一键适配：自动识别本机已有原生工具、模型目录与订阅套餐" width="860" />
</p>

### 03 一键导入

通过全新「导入第三方会话」统一面板，按需勾选 Antigravity、Codex、OpenCode、TRAE、Kimi Code、Qoder 等多工具来源，一键导入近 30 天历史对话并自动按代码仓库归属至对应项目，直接接续手头任务。[查看历史对话导入 ↗](https://jscode.bjjsxc.com.cn/help/?article=workspace-5)

<p align="center">
  <img src="docs/assets/demo-03-import.gif" alt="03 一键导入：一键导入近 30 天多工具历史对话并按仓库自动归属项目" width="860" />
</p>

### 04 对话中随时切模型与思考强度

无需新建会话，在输入框右下角即可直接切换不同原生工具下的模型或自定义 API 模型，并用侧边滑块按任务难易实时调节思考强度；高频使用的模型点一下星标即可收入「收藏模型」置顶分组（支持拖拽排序与快捷键直选），写代码时切模型更顺手。[查看模型与思考强度 ↗](https://jscode.bjjsxc.com.cn/help/?article=agents-2)

<p align="center">
  <img src="docs/assets/demo-04-model-switch.gif" alt="04 对话中随时切模型与思考强度：支持收藏模型置顶与侧边滑块调节" width="860" />
</p>

### 05 专注眼前的事（邮箱式对话列表）

面对并行运行的多个 Agent，侧栏采用邮箱式任务队列：回复后自动转入「工作中」，已完成对话随手收起（支持 5 秒内撤销），暂不紧急的事项可设为「稍后出现」按时回浮；运行中遇到需要你拍板的节点会自动弹回顶部，提交即续跑，让界面只保留当下需要关注的事项。[查看对话列表与分区 ↗](https://jscode.bjjsxc.com.cn/help/?article=conversation-partitions)

<p align="center">
  <img src="docs/assets/demo-05-inbox.gif" alt="05 邮箱式对话列表：随手收起、5 秒撤销、稍后出现与待决策置顶提醒" width="860" />
</p>

### 06 跨线程协作

不同项目、不同设备、不同原生工具下的独立会话可以直接互通协作，按分工向其他会话派发任务、自动唤醒执行并回传结果；输入框中键入 `@` 即可快速引用任意会话，点击协作回执可在右侧分栏并排对照查看，前后端联调或跨仓库排查更连贯。[查看多会话协作指南 ↗](https://jscode.bjjsxc.com.cn/help/?article=orchestration-1)

<p align="center">
  <img src="docs/assets/demo-06-cross-thread.gif" alt="06 跨线程协作：跨项目、跨设备、跨原生工具互通派发与分栏对照" width="860" />
</p>

### 07 多风格、多配色界面

提供**立体拟物、流光玻璃、素雅扁平**三种界面风格，内置经典浅色、经典深色、纸墨、雾林、极夜、暮紫六套主题配色，并支持全局强调色、背景与消息气泡样式自定义，长期编码也能调出顺眼的工作台。[查看主题与外观定制 ↗](https://jscode.bjjsxc.com.cn/help/?article=getting-started-4)

<p align="center">
  <img src="docs/assets/demo-07-appearance.gif" alt="07 多风格多配色界面：立体拟物、流光玻璃、素雅扁平 3 种风格与 6 套主题配色自由定制" width="860" />
</p>

### 08 项目独立配色（防止项目串台）

为每个代码仓库分别绑定专属色系（内置多款主题色并支持自定义），侧栏项目卡片与对话画布会同步染上对应颜色；在多个代码库之间来回切换时，扫一眼就能确认当前所在项目，避免发错指令、改错仓库。[查看项目配色设置 ↗](https://jscode.bjjsxc.com.cn/help/?article=getting-started-4)

<p align="center">
  <img src="docs/assets/demo-08-project-colors.gif" alt="08 项目独立配色：侧栏卡片与对话画布同步染色，防止项目串台" width="860" />
</p>

### 09 真实 Token 用量统计

本机汇总 Antigravity、Codex、OpenCode、Qoder 等多工具来源的真实 Token 消耗，一屏看清每日多模型趋势、7×24 分时热力图与 API 等值费用，并自动按运行时、模型和项目归因拆分，同时用多家套餐也账目清晰（下方演示画面采用示例项目与模拟用量数据）。[查看 Token 用量统计 ↗](https://jscode.bjjsxc.com.cn/help/?article=account-3)

<p align="center">
  <img src="docs/assets/demo-09-usage.gif" alt="09 真实 Token 用量统计：多模型趋势、7×24 分时热力图与按项目归因拆分（示例项目与模拟数据）" width="860" />
</p>

---

## 手机随身接续

离开工位，也能继续推进电脑上的开发任务。手机浏览器扫码即可直连本机工作台（PWA），无需另装 App：

- **看任务**：打开手机按任务查看运行状态与执行电脑，点开即可接续原有对话。
- **接着聊**：完整上下文都在，阅读已有结果并直接补充文字或图片，不必重新交代背景。
- **定下一步**：回应待确认节点或追加新要求，本地电脑按新指引继续推进。

---

## 支持平台与公测入口

- **桌面端**：Windows 10/11（x64）、macOS 13+ Apple Silicon（暂不支持 Intel Mac）、Ubuntu 24.04 LTS（x64）
- **移动端**：手机浏览器扫码直连本机工作台（PWA）
- **官网免费下载**：[https://jscode.bjjsxc.com.cn/](https://jscode.bjjsxc.com.cn/?utm_source=github&utm_medium=repo&utm_campaign=public_beta_202612&utm_content=p027)（提供各平台安装包、更新日志与 SHA-256 校验）
- **完整用户手册**：[41 篇在线使用指南](https://jscode.bjjsxc.com.cn/help/) · [安装指南](https://jscode.bjjsxc.com.cn/help/?article=getting-started-2) · [使用说明](https://jscode.bjjsxc.com.cn/help/account-2.html) · [隐私政策](https://jscode.bjjsxc.com.cn/privacy/)
- **问题与建议反馈**：[GitHub Issues](https://github.com/bjjsxc/JSCode/issues)

**久胜 Code 公测版**免账号登录、免费开放下载。它不会改动你原有的工具与订阅，装好即可自动识别本机环境、导入近 30 天对话，几分钟就能在真实项目里验证顺不顺手；公测期间提交 Issue 或加入微信群可直接与研发团队沟通，真实场景中的兼容问题与工作流需求会优先进入后续迭代。

### 公测反馈群

<p align="center">
  <img src="docs/assets/qrcode-public-beta-group.png" alt="久胜 Code 公测反馈群二维码" width="220" /><br/>
  <sub>微信 / 企业微信扫码加入「久胜 Code 公测反馈群」（二维码定期更新维护；如失效可前往<a href="https://jscode.bjjsxc.com.cn/?utm_source=github&amp;utm_medium=repo&amp;utm_campaign=public_beta_202612&amp;utm_content=p027">官网页底</a>或通过 Issue 获取最新入口）</sub>
</p>

---

## 常见问答

**安装久胜 Code 会改动我原有的 Codex、Cursor 等工具或订阅吗？**  
不会。久胜 Code 自动识别本机已配置的原生工具与模型目录，直接沿用你原有的订阅套餐与原厂性能优化，同时支持一键导入近 30 天历史对话并按代码仓库自动归属。

**公测版需要注册账号或付费吗？数据保存在哪里？**  
不需要注册账号，也不收费。久胜 Code 公测版免账号登录、免费开放下载使用，项目代码、密钥、会话记录与偏好配置均保存在你自己的开发设备上。

**支持哪些操作系统、原生编程工具与模型线路？**  
桌面端支持 Windows 10/11（x64）、macOS 13+ Apple Silicon（暂不支持 Intel Mac）与 Ubuntu 24.04 LTS（x64），手机端支持浏览器扫码直连本地工作台（PWA）。内置适配 Antigravity、OpenAI Codex、Cursor Agent、OpenCode、TRAE、Kimi Code、Qoder 等十余款原生工具，同时支持自定义 ACP 与自带 API Key。

**遇到兼容问题或有功能建议怎么反馈？**  
可先查阅 [41 篇在线用户手册](https://jscode.bjjsxc.com.cn/help/)，或在 [GitHub Issues](https://github.com/bjjsxc/JSCode/issues) 提交公开反馈，也可以用微信或企业微信扫描上方二维码加入「久胜 Code 公测反馈群」直接交流。

---

## 仓库目录与说明

久胜 Code 目前免费使用，客户端闭源。本仓库提供公开发行资源、插件接口协议和可供改造的测试插件，第三方资源的署名与许可随包保留：

- [技能与专家目录](market/README.md)
- [插件开发与发行协议](plugins/README.md)
- [测试插件示例](plugins/distribution-check)

---

*久胜 Code 公测版由北京久胜云数科技有限公司独立开发和提供。文中提及的第三方产品名称及商标归各自权利人所有，仅用于客观说明本地兼容性，与相关厂商无官方合作、隶属或背书关系。*

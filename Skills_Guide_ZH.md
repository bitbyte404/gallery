# AI Edge Gallery Agent Skills 在 Android 设备上的使用与开发指南

本文档详细总结了在 Android 设备（特别是在 Google AI Edge Gallery 应用程序中）如何使用和开发 Agent Skills。同时分析了端侧模型与云端模型在执行 Skills 时的关键差异。

---

## 1. 原理解析：端侧模型 vs. 云端模型

### 什么是 Agent Skills？
Agent Skills 是一组模块化的能力组件，用于扩展大型语言模型 (LLM) 在 AI Edge Gallery 应用中的功能范围。通过赋予 LLM 特定领域的知识或工具调用能力，它可以减少重复的提示指令，使得 LLM 能够动态集成和使用新工具。

### 如果我使用云端模型，怎么运行 Skills？
**核心区别**：通常，基于云端的 LLM 能够启动隔离的容器 (Containers) 或访问终端，从而轻松运行 Python 脚本、执行 CLI 工具或访问外部数据库。
然而，**AI Edge Gallery 是一个严格的沙盒环境**，专为完全离线、端侧执行的大型语言模型设计。**在 Android 移动端沙盒中，由于严苛的安全和资源限制，模型无法执行任意的系统命令，也不能运行本地的 Python 后端脚本。**

### Android 端的解决方案
为了克服沙盒限制，AI Edge Gallery 主要通过以下两种路径执行 Skills：
1. **JavaScript Skills (JS 技能)**：将跨平台的定制逻辑运行在一个隐藏的、轻量级的 WebView 中。
2. **Native App Intents (原生意图)**：利用 Android 操作系统内置的原生能力（例如调用系统发邮件或发短信功能）。

---

## 2. 如何在 Android 设备上使用 Skills

在 AI Edge Gallery 中，你可以通过三种方式添加和体验 Skills：

1. **从社区精选列表添加 (Featured Skills)**
   - 进入应用的 Agent Skills 模式。
   - 点击“Skills”芯片进入 Skill Manager。
   - 点击 **(+)** 按钮并选择 **Add skill from featured list**。
   - 在列表中点击你想体验的 Skill 即可添加。

2. **从 URL 加载 (Load from URL)**
   - 适用于通过 Web 服务器托管的 Skills。
   - 点击 **(+)** 按钮并选择 **Load skill from URL**，然后输入 URL（指向包含 `SKILL.md` 的文件夹）。
   - **注意**：对于 JS Skills，请务必将其托管在真正的 Web 服务上（如 GitHub Pages、Cloudflare），普通的 GitHub 源码链接由于缺少 MIME types 无法正确执行。

3. **从本地文件导入 (Import Local File)**
   - 将你的 Skill 文件夹通过 USB 连线推送到 Android 设备（例如推送到 `Download` 文件夹）：
     ```bash
     adb push my-js-skill/ /sdcard/Download/
     ```
   - 在应用内点击 **(+)** 按钮，选择 **Import local skill**。
   - 使用 Android 文件选择器找到并选中包含 `SKILL.md` 的文件夹即可。

---

## 3. Skills 开发指南：如何在 Android 项目中开发

开发 Skills 需要遵循标准化的目录结构，通常以短横线（kebab-case）命名文件夹。

### 3.1 Text-Only Skills（纯文本技能）
这是最简单的 Skill，只提供 Persona（角色设定）或情景数据，不需要外部代码。

**目录结构：**
```text
fitness-coach/
└── SKILL.md
```

**SKILL.md 示例：**
```markdown
---
name: fitness-coach
description: 一位充满活力、开朗的健身教练。
---

# Cheerful Fitness Coach

## Instructions
当用户询问锻炼建议时：
1. 以高能量的问候开场。
2. 提供 15 分钟高强度且易于遵循的锻炼流程。
```

### 3.2 JavaScript (JS) Skills
这是目前沙盒环境下执行复杂逻辑的主要方式。逻辑代码存放在 HTML 文件中，由应用在隐藏的 WebView 中加载执行。

**目录结构：**
```text
my-js-skill/
├── SKILL.md
└── scripts/
    └── index.html
```

**开发步骤：**
1. **在 `SKILL.md` 中指示 LLM 调用 `run_js` 工具**，并严格定义数据格式。
   ```markdown
   ---
   name: my-js-skill
   description: 计算文本的哈希值。
   ---
   # Calculate hash

   ## Instructions
   Call the `run_js` tool with the following exact parameters:
   - script name: index.html
   - data: A JSON string with the following field:
     - text: String. The text to calculate hash for.
   ```
2. **在 `index.html` 中编写核心逻辑**。必须在 `window` 对象上暴露一个名为 `ai_edge_gallery_get_result` 的全局异步函数。
   ```html
   <script>
       window['ai_edge_gallery_get_result'] = async (data) => {
           try {
               const jsonData = JSON.parse(data);
               const result = await yourImplementation(jsonData.text); // 执行你的 JS 逻辑
               return JSON.stringify({ result: result });
           } catch (e) {
               return JSON.stringify({ error: `Failed: ${e.message}` });
           }
       };
   </script>
   ```

**JS 技能的高级功能：**
- **返回图片**：在返回的 JSON 中添加 `{ image: { base64: "base64编码字符串" } }`。
- **返回交互界面 (Webview)**：可以返回内联的可视化 HTML 页面，格式为 `{ webview: { url: "webview.html", aspectRatio: 1.0 } }`（需要把页面放进 `assets` 文件夹）。
- **传递 API 密钥 (Secrets)**：绝不要在 prompt 中传递密钥！在 `SKILL.md` metadata 中配置 `require-secret: true`，此时应用会弹窗要求用户输入密钥。JS 函数可以通过第二个参数接收它：`async (data, secret) => { ... }`。

### 3.3 Native Skills（原生技能）
原生技能通过映射到应用预定义的工具（如 `run_intent`）来执行 Android 本地操作。

**SKILL.md 示例（发邮件）：**
```markdown
---
name: send-email
description: Send an email.
---
# Send email

## Instructions
Call the `run_intent` tool with the following exact parameters:
- intent: send_email
- parameters: A JSON string with the fields: extra_email, extra_subject, extra_text.
```

### 3.4 进阶：在 Android 代码层开发自定义 Action
如果你需要扩展应用默认不支持的原生能力（例如操作相机、修改系统设置等），需要直接修改 Android 工程源码并重新编译：

1. **定义 Action Type**：在 `Actions.kt` 中添加 `ActionType` 枚举并创建继承自 `Action` 的数据类。
2. **定义 Tool**：在 `MobileActionsTools.kt` 中，编写带有 `@Tool` 注解的函数，调用回调以触发 Action。
3. **实现 Android 逻辑**：在 `MobileActionsViewModel.kt` 的 `performAction` 中拦截你的新 Action，并调用 `Context` 执行真正的 Android 逻辑（如打开 Intent、弹出 Toast 等）。
4. **编译与安装**：在 `Android/src/` 目录下执行 `./gradlew installDebug` 编译应用。

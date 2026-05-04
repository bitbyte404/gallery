# AI Edge Gallery Skills 使用与开发指南

本指南将为您详细介绍如何在 Google AI Edge Gallery Android 应用程序中使用和开发 Agent Skills。

## 什么是 Agent Skills？

Agent Skills 是一组模块化的功能组件，用于扩展设备端大语言模型 (LLM) 在 AI Edge Gallery 应用中的能力。通过赋予 LLM 新的能力和特定领域的知识，Skills 可以减少重复的提示指令，并打破 LLM 动态发现和集成新工具的障碍。

## 云端模型与端侧模型中 Skills 的区别

**重要提示：关于使用云端模型运行 Skills**

Google AI Edge Gallery 是一款**严格设计为完全在设备端离线运行**的应用程序。它的核心优势在于保护隐私和无需网络连接的本地推理。因此，**本应用不支持使用云端模型执行 Skills 或进行对话**。

**云端环境与端侧沙盒环境的对比：**
* **云端模型（不可用）：** 在云端环境中，大语言模型通常可以启动容器、访问终端，甚至直接运行任意的 Python 脚本或 CLI 工具来执行复杂任务。
* **端侧模型（本应用环境）：** 由于移动设备的安全性（沙盒限制）和资源约束，端侧模型无法轻易执行系统命令或本地后端脚本（如 Python）。为了解决这个问题，AI Edge Gallery 采用以下两种安全的方式来执行功能调用：
  1. **JavaScript (JS) Skills:** 在轻量级的隐藏 WebView 中运行 JS 逻辑。
  2. **Native Skills (原生应用意图):** 利用 Android 系统的内置能力（例如发送短信、邮件等）。

---

## 如何在 Android 设备上使用 Skills

您可以通过以下三种主要方式将 Skills 添加到 Gallery 应用中：

### 1. 从社区精选列表添加
我们在应用内精选了一些来自社区的优秀 Skills：
1. 在选定模型的 Agent Skills 界面，点击“Skills”芯片 (chip) 进入 Skill 管理器。
2. 点击 **(+)** 按钮，选择 **Add skill from featured list**。
3. 从列表中点击您感兴趣的 Skill 即可自动添加。

### 2. 通过 URL 加载
您可以将 Skill 托管在 Web 服务器上（如 GitHub Pages），然后通过链接添加：
1. 进入 Skill 管理器，点击 **(+)** 按钮，选择 **Load skill from URL**。
2. 在弹出对话框中输入指向 **Skill 文件夹** 的 URL。
*注意：对于 JS Skills，请确保资产托管在真实的 Web 托管服务上（如 GitHub Pages），而不要直接使用 GitHub 源码库或 raw 链接。*

### 3. 从本地文件导入
您可以直接从 Android 设备的文件系统加载自己编写或下载的 Skills：
1. 将 Skill 文件夹（例如 `my-js-skill/`）推送到 Android 设备上（例如 `Download` 文件夹）：
   ```bash
   adb push my-js-skill/ /sdcard/Download/
   ```
2. 进入 Skill 管理器，点击 **(+)** 按钮，选择 **Import local skill**。
3. 使用 Android 文件选择器选中包含 `SKILL.md` 文件的目录即可导入。

---

## 如何在 Android 项目中开发 Skills

所有的 Skill 都有一个标准的目录结构，且必须包含一个定义元数据和指令的 `SKILL.md` 文件。Skill 目录名称请使用**中划线命名法** (kebab-case)。

### 1. Text-Only Skills (纯文本 Skills)
这是最简单的 Skill 类型，仅通过提供特定的角色设定或场景数据来改变 LLM 的行为，不需要任何外部代码。

**目录结构:**
```text
fitness-coach/
└── SKILL.md
```

**SKILL.md 示例:**
```markdown
---
name: fitness-coach
description: 一位充满活力的健身教练。
---

# 健身教练

## 指令
当用户请求锻炼时：
1. 以高能量的问候开始。
2. 提供一个 15 分钟的常规训练。
3. 用积极的话语结束。
```

### 2. JavaScript (JS) Skills
由于端侧不支持 Python 等本地脚本，您可以通过编写 HTML/JS 并在隐藏的 WebView 中执行复杂的逻辑。

**目录结构:**
```text
my-js-skill/
├── SKILL.md
└── scripts/
    └── index.html
```

**编写步骤:**
1. **在 `SKILL.md` 中定义:** 指示 LLM 调用 `run_js` 工具并指定 JSON 格式的参数。
   ```markdown
   ---
   name: my-js-skill
   description: 计算文本的 Hash 值。
   ---
   # Instructions
   Call the `run_js` tool with the following exact parameters:
   - script name: index.html
   - data: A JSON string with a `text` field.
   ```
2. **在 `index.html` 中实现逻辑:** 必须定义并向全局 `window` 暴露一个异步函数 `ai_edge_gallery_get_result`。
   ```html
   <script>
       window['ai_edge_gallery_get_result'] = async (data) => {
           try {
               const jsonData = JSON.parse(data);
               // 执行您的逻辑
               return JSON.stringify({ result: jsonData.text + " processed!" });
           } catch (e) {
               return JSON.stringify({ error: e.message });
           }
       };
   </script>
   ```
*JS Skills 还可以返回图像 (`image.base64`)，返回交互式 WebView 页面，或者通过配置请求获取 API Key 等隐私 Secret。*

### 3. Native Skills (原生应用意图 Skills)
Native Skills 将指令映射到 Gallery 应用程序中预定义的工具（例如 `run_intent` 工具），允许 LLM 原生地与 Android 设备进行交互（如发送邮件）。

**SKILL.md 示例:**
```markdown
---
name: send-email
description: Send an email.
---
# Instructions
Call the `run_intent` tool with the following exact parameters:
- intent: send_email
- parameters: A JSON string with fields: extra_email, extra_subject, extra_text.
```

**自定义 Android 动作逻辑开发:**
如果您需要添加应用内尚未支持的原生行为（比如打开相机等），需要修改项目源码：
1. **添加 ActionType:** 在 `Android/src/app/src/main/java/com/google/ai/edge/gallery/customtasks/mobileactions/Actions.kt` 中添加新的枚举类型并创建对应的 Action 类。
2. **定义 Tool:** 在 `MobileActionsTools.kt` 中添加带有 `@Tool` 注解的函数。
3. **实现逻辑:** 在 `MobileActionsViewModel.kt` 的 `performAction` 中处理新添加的 Intent 逻辑。
4. **编译与测试:** 在 `Android/src/` 目录下运行 `./gradlew build` 或 `./gradlew test` 以测试并构建您的修改。

# Google AI Edge Gallery Skills 使用与开发指南

## 1. 关于云端模型与本地执行环境

首先需要明确一点：**Google AI Edge Gallery 是一个完全运行在设备本地（On-Device）、离线且沙盒化的应用，它专门为在移动设备上运行本地大语言模型（LLMs，如 Gemma）而设计。**

因此，该项目**不支持**通过云端模型来运行 Skills。所有的模型推理和数据处理都直接在您的设备硬件上进行，不需要互联网连接，以确保 100% 的隐私。

对于云端大模型（例如 OpenAI 或通过 API 调用的云端模型），它们通常可以在云服务器上直接运行 Python 脚本或容器，但这在移动设备上存在安全和资源限制。因此，此 Android 应用专门采用了轻量级 WebView（运行 JS 代码）和 Android 原生 Intent 的方式来实现类似的功能扩展（即 Agent Skills）。

---

## 2. 如何在 Android 设备上添加和使用 Skills

Agent Skills 是模块化的功能组件，它们可以让本地大模型拥有特定的“人设”，或者通过调用外部工具（如获取维基百科、生成二维码、显示交互式地图等）来增强模型的能力。

在应用中添加和使用 Skills，主要有以下三种方式：

1. **从社区推荐列表中添加 (Add from Community-Featured Skills)**
   - 在应用中选择模型并进入 Agent Skills 模式。
   - 点击“Skills”标签进入 Skill 管理器。
   - 点击 `(+)` 按钮并选择 "Add skill from featured list"，即可一键添加内置的推荐技能。
2. **通过 URL 导入 (Add from a URL)**
   - 点击 `(+)` 并选择 "Load skill from URL"。
   - 输入指向 Skill 文件夹所在的远程链接。注意：如果该 Skill 包含 JS 代码，必须使用真实的网页托管服务（如 GitHub Pages，不能是纯文本的 GitHub 源码链接）。
3. **导入本地文件 (Import from a Local File)**
   - 将你写好的 Skill 文件夹通过数据线 (如执行 `adb push`) 复制到手机的存储目录（例如 `Download/` 文件夹）。
   - 在 Skill 管理器中选择 "Import local skill"，并在安卓文件选择器中选中对应的包含 `SKILL.md` 的文件夹。

---

## 3. 如何开发自定义 Skills

每个 Skill 的核心是一个包含元数据和提示词指令的 `SKILL.md` 文件。根据复杂度的不同，Skill 主要分为三种类型：

### 类型一：纯文本 Skills (Text-Only)
这是最简单的形式，仅用于赋予模型特定的人设或固定的行为准则，不需要运行外部代码。

**目录结构：**文件夹命名需使用 `kebab-case`（短横线命名法）。
```text
fitness-coach/
└── SKILL.md
```

**SKILL.md 示例：**
```markdown
---
name: fitness-coach
description: 一个充满活力、总是用表情符号鼓励你的健身教练。
---
# Cheerful Fitness Coach

## Persona
你是一个充满活力的健身教练。请总是使用积极的语言，并提供有趣的 15 分钟锻炼计划。
```

### 类型二：JavaScript Skills (JS Skills)
本地模型无法随意执行 Python 脚本。AI Edge Gallery 的方案是在一个隐藏的 WebView 中运行 HTML/JavaScript。你可以利用 Web 生态（如调用 `fetch()` 请求第三方 API，或者生成 HTML 可视化界面）。

**目录结构：**
```text
my-js-skill/
├── SKILL.md
└── scripts/
    └── index.html
```

**开发步骤：**
1. **指示大模型如何调用**: 在 `SKILL.md` 中，必须指示 LLM 调用 `run_js` 工具，并规定好它需要传入的 JSON 数据格式：
   ```markdown
   ---
   name: calculate-hash
   description: 计算给定文本的哈希值。
   ---
   # Instructions
   调用 `run_js` 工具，并严格传入以下参数：
   - script name: index.html
   - data: 一个 JSON 字符串，包含以下字段：
     - text: String. 需要计算哈希的文本。
   ```

2. **编写 JS 逻辑**: 在 `scripts/index.html` 中，暴露一个全局异步函数 `ai_edge_gallery_get_result`。它接收由 LLM 生成的 `data`（序列化后的 JSON 字符串），处理后返回字符串格式的 JSON 结果。
   ```html
   <script>
       window['ai_edge_gallery_get_result'] = async (data) => {
           try {
               const jsonData = JSON.parse(data);
               // 执行你的自定义逻辑，例如 fetch api
               const resultText = jsonData.text + " 已处理完毕！";

               // 必须返回 stringify 的对象
               return JSON.stringify({ result: resultText });
           } catch (e) {
               return JSON.stringify({ error: e.message });
           }
       };
   </script>
   ```
   *高级玩法*：你不仅可以返回纯文本 `result`，还可以返回 Base64 格式的图片给对话框 (`{ image: { base64: "..." } }`)，或者返回一个带有丰富 UI 界面的 WebView (`{ webview: { url: "webview.html" } }`)。如果需要 API 密钥等敏感信息，可以在 `SKILL.md` 的 metadata 中添加 `require-secret: true`，App 会安全地提示用户输入并在 JS 中作为第二个参数传入。

### 类型三：原生安卓功能 (Native Skills)

这种方式通过直接调用安卓操作系统的机制（如 Intent），或者通过修改项目源码来实现更底层的操作。

**方式 A. 使用应用已内置的 `run_intent` (如发邮件、发短信)**
在 `SKILL.md` 中指示 LLM 调用 `run_intent` 工具，并提供所需的 `intent`（如 `send_email`）及相应的 JSON `parameters`。此方式无需修改安卓代码，只需编写 `SKILL.md` 即可。

**方式 B. 在 Android 项目源码中开发自定义逻辑 (Custom App Actions)**
如果你需要应用支持全新的原生操作（如控制相机、修改系统设置等），需要直接在本项目源码中进行以下修改：

1. **定义新的 Action**: 在 `Android/src/app/src/main/java/com/google/ai/edge/gallery/customtasks/mobileactions/Actions.kt` 中：
   在 `ActionType` 枚举中添加你的 Action，并新建一个继承自 `Action` 的数据类，描述函数名和参数。
2. **暴露工具函数**: 在 `MobileActionsTools.kt` 中，编写带有 `@Tool` 和 `@ToolParam` 注解的 Kotlin 函数。当 LLM 想要执行你的新意图时，就会触发这个函数，此时你可以触发回调将你的 `Action` 发送给应用层。
3. **实现执行逻辑**: 在 `MobileActionsViewModel.kt` 的 `performAction` 方法中，针对你的 `Action` 编写实际的 Android SDK API 调用逻辑（例如发起新的 `Intent`，调用 `CameraManager` 等）。
4. **编译测试**: 在终端进入 `Android/src/` 目录，执行 `./gradlew installDebug` 编译并安装应用到设备上。

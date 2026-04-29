# Android 设备上的 Agent Skills 使用与开发指南

本文档总结了在 Android 设备（Google AI Edge Gallery）上使用和开发 Agent Skills 的核心概念、关于云端模型的说明，以及具体的开发与集成步骤。

## 1. 关于云端模型运行 Skills 的说明

**Google AI Edge Gallery 是一个严格在端侧运行的沙盒环境，完全离线运行大语言模型（LLMs），不支持任何云端模型的接入或执行。**

- **隐私与安全优先**：所有的模型推理都在设备的本地硬件上发生，不需要连接互联网，从而保证您的提示（prompts）、图像和敏感数据的绝对隐私。
- **端侧沙盒限制**：与云端 LLM 可以轻易拉起 Docker 容器或通过终端运行 Python 等本地后端脚本不同，端侧模型运行在受限的移动端沙盒环境中。这也意味着云端常见的依赖服务器端脚本执行的 Agent 工具在这里无法直接使用。

因此，如果要在该项目中使用 Agent Skills，所有的模型调用及 Skill 逻辑执行都必须遵循本地端侧环境的规范。

## 2. 如何在 Android 设备上使用和开发 Skills

在 AI Edge Gallery 中，一个 Agent Skill 是一组模块化的功能，用于扩展端侧 LLM 的能力。每个 Skill 都由一个 `SKILL.md` 文件进行配置定义。

针对端侧沙盒环境的限制，目前支持三种主要类型的 Skills：

### 2.1 纯文本 Skills (Text-Only Skills)
这是最简单的 Skill 类型，它仅需为 LLM 提供特定的系统提示或角色扮演说明，无需执行任何外部代码。

- **结构**：只需要一个 `SKILL.md` 文件。文件夹名需采用短横线分隔命名法，即 `kebab-case`（如 `fitness-coach`）。
- **示例**：
  ```markdown
  ---
  name: fitness-coach
  description: 一个充满活力、令人愉悦的健身教练，提供令人充满动力的锻炼流程。
  ---
  # 欢快的健身教练
  ## Instructions
  当用户询问锻炼方案时：
  1. 给出高能问候。
  2. 提供15分钟高强度训练。
  3. 结束时给出极大的鼓励！
  ```

### 2.2 JavaScript Skills (JS Skills)
由于在移动端沙盒中运行 Python 等脚本不可行，Gallery 使用在隐藏的 WebView 中加载 HTML/JS 的方式来执行跨平台的自定义逻辑。

- **机制**：LLM 触发 Skill 后，将参数格式化为 JSON 字符串。App 将加载您的 `index.html`，调用全局绑定的异步函数 `window['ai_edge_gallery_get_result'] = async (data) => { ... }`，执行完成后返回 JSON 字符串结果。
- **开发步骤**：
  1. **建立结构**：
     ```text
     my-js-skill/
     ├── SKILL.md
     └── scripts/
         └── index.html
     ```
  2. **编写 SKILL.md**：明确指示 LLM 使用 `run_js` 工具，并严格定义其接收参数的 JSON schema。
  3. **编写 index.html**：在里面利用现代 Web API（如 `fetch()` 等）实现具体逻辑。您甚至可以返回 Base64 图像，或者返回一个带有交互 UI 的 WebView 以丰富展现形式。

### 2.3 原生 Skills (Native Skills) 与应用内自定义功能 (Mobile Actions)
Native Skills 利用 Android 操作系统本身的能力（如发送邮件、发短信等）。这类功能主要通过 `run_intent` 工具进行调用。

#### a. 使用内置的 Native Intents
在 `SKILL.md` 中指示 LLM 调用 `run_intent` 工具，并传递指定的 `intent` 名称（例如 `send_email`）及相应的参数。

#### b. 在 Android 项目源码中深度定制 (Custom Actions)
如果现有的 intent 不能满足需求（例如您想获取手机传感器数据或进行其他复杂的系统操作），您需要在 Android 源码中进行功能调用（Function Calling）的深度定制开发：

1. **定义新的 Action 类型**：
   打开文件 `Android/src/app/src/main/java/com/google/ai/edge/gallery/customtasks/mobileactions/Actions.kt`，在 `ActionType` 枚举中增加新条目，并创建继承自 `Action` 的新类。
   ```kotlin
   enum class ActionType {
     // ... 现有的 types
     ACTION_NEW_CUSTOM_FUNCTION,
   }

   class NewCustomAction(val param: String) : Action(
     type = ActionType.ACTION_NEW_CUSTOM_FUNCTION,
     icon = Icons.Outlined.Favorite,
     functionCallDetails = FunctionCallDetails(
       functionName = "newCustomFunction",
       parameters = listOf(Pair("param", param))
     )
   )
   ```

2. **添加工具定义 (Tool Definition)**：
   在同目录的 `MobileActionsTools.kt` 中添加带有 `@Tool` 注解的函数，在内部触发上面定义的新 Action。

3. **实现具体的 Android 逻辑**：
   在 `MobileActionsViewModel.kt` 的 `performAction` 方法中添加分支以处理您刚刚添加的 Action。此时您可以自由使用 Android SDK（如 CameraManager, Intent 启动等）。

4. **重新编译打包**：
   由于修改了 Android 源码，如果您要进行本地构建，需配置本地 HuggingFace Developer Application 凭据（通过更新 `ProjectConfig.kt` 中的 `clientId` 和 `redirectUri`，并修改 `app/build.gradle.kts` 中的 `appAuthRedirectScheme`）。然后在 `Android/src/` 目录下运行 `./gradlew installDebug` 进行构建与安装。

## 3. 如何在 App 中加载您开发的 Skills

1. **从 URL 导入**：您可以将整个 Skill 目录托管到 Web 服务（如使用 GitHub Pages，注意需要添加 `.nojekyll` 文件），然后在 App 中的“Skills”面板点击 `+`，选择 **Load skill from URL** 导入。
2. **本地导入**：通过 USB 数据线将包含 `SKILL.md` 的 Skill 文件夹推送到您的手机本地存储（如 Download 目录），然后在 App 的 Skills 面板中选择 **Import local skill** 并选择该文件夹。
3. **从社区推荐获取**：您可以直接浏览并一键添加来自社区精选的 Featured Skills 列表。

---

通过以上指南，您可以在无网络环境的严苛端侧设备上，利用 Web 技术以及 Android 深度定制，开发出强大的智能化 Agent 工具。

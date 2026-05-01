# AI Edge Gallery Skills 在 Android 上的使用与开发指南

本指南为您梳理了如何在 Android 设备的 AI Edge Gallery 应用中使用和开发 Agent Skills。本文档是基于英文版文档的整理与中文解释。

## 关于云端模型

首先回答您的疑问：**如果使用云端模型，怎么运行 Skills？**

需要特别澄清的是，**Google AI Edge Gallery 是一个严格针对设备端（On-Device）的离线应用**，它使用 MediaPipe LLM Inference API 在您的移动设备硬件上完全本地运行大型语言模型（LLMs）。由于它的安全性、沙盒化特性和离线设计的初衷，**它不支持也不使用云端的大语言模型**。

所有的推理、数据处理以及 Skills 的调用，都在 Android 设备的本地安全沙箱内进行。因此，本应用不能直接运行基于云端模型的 Skills（如需要调用云端服务器来运行 Python 脚本或容器的云端大模型方案）。

## Skills 在 Android 上如何工作？

Agent Skills 是一组模块化的功能集合，用于为 AI Edge Gallery 中的大语言模型扩展能力。通过为 LLM 提供新的工具和专业知识，Skills 减少了重复的提示词编写，让 LLM 能够动态集成新工具。

因为设备端的 LLM 运行在沙盒化的移动环境中，它们无法像云端模型那样启动容器或访问终端来运行 Python 脚本等任意系统命令。为了解决这一限制，AI Edge Gallery 主要采用了以下两种执行路径：

1.  **JavaScript Skills (JS Skills)**：在一个轻量级的隐藏 WebView 中运行逻辑，这为跨平台的自定义逻辑提供了一个执行环境。
2.  **Native App Intents (原生 Skills)**：利用 Android 操作系统内置的原生能力（例如发送邮件、发送短信、控制设备等）。

---

## 如何在 Android 设备上使用 Skills

有三种方式可以将 Skills 添加到您的 AI Edge Gallery 应用中：

### 1. 从社区精选列表中添加
1.  进入 Agent Skills 模式，选择您的模型，点击“Skills”芯片导航到 Skill 管理器。
2.  点击 **(+)** 按钮，选择 **Add skill from featured list**。
3.  点击列表中的 Skill 即可自动将其添加到系统中。

### 2. 通过 URL 加载
您可以将自己或他人的 Skill 托管在 Web 服务器上（如 GitHub Pages），然后通过 URL 添加。
1.  在 Skill 管理器中点击 **(+)** 按钮，选择 **Load skill from URL**。
2.  在弹出的对话框中输入 Skill 所在文件夹的 URL。
    *   **注意**：对于 JS Skills，由于需要正确的 MIME 类型，您必须将静态文件托管在真正的 Web 服务（如 GitHub Pages、Cloudflare）上，而不能直接使用 GitHub 仓库 URL（如 `raw.githubusercontent.com`）。

### 3. 从本地文件导入
您可以直接从 Android 设备的文件系统中加载 Skills。
1.  将整个 Skill 文件夹（例如 `my-js-skill/`）推送到您的 Android 设备上（例如 `Download` 文件夹）：
    ```bash
    adb push my-js-skill/ /sdcard/Download/
    ```
2.  在 Skill 管理器中点击 **(+)** 按钮，选择 **Import local skill**。
3.  使用 Android 文件选择器找到包含 `SKILL.md` 文件的目录，应用会将其复制到内部存储并生效。

---

## 如何开发一个 Skill？

创建 Skill 必须遵循标准化的目录结构，通常由一个 `SKILL.md` 文件（定义元数据和给 LLM 的指令）和可选的逻辑脚本文件组成。

### 1. 纯文本 Skill (Text-Only Skills)
这是最简单的 Skill 类型，只提供特定的角色设定或场景数据。

*   **目录结构**：使用短横线命名法（kebab-case）创建文件夹。
    ```text
    fitness-coach/
    └── SKILL.md
    ```
*   **SKILL.md 示例**：
    ```markdown
    ---
    name: fitness-coach
    description: 一个开朗、充满活力的健身教练。
    ---
    # 开朗的健身教练
    ## Instructions (指令)
    当用户询问健身计划时，提供一个充满活力的 15 分钟高强度训练...
    ```

### 2. JavaScript Skill (JS Skills)
JS Skill 通过在一个隐藏的 WebView 中加载 HTML 文件来执行逻辑。应用会调用挂载在 `window` 对象上的名为 `ai_edge_gallery_get_result` 的异步函数。

*   **目录结构**：
    ```text
    my-js-skill/
    ├── SKILL.md
    └── scripts/
        └── index.html
    ```
*   **编写 SKILL.md**：
    需要明确指示 LLM 调用 `run_js` 工具，并定义传递的 JSON 格式数据。
    ```markdown
    ---
    name: my-js-skill
    description: 计算文本的哈希值。
    ---
    # Calculate hash
    ## Instructions
    调用 `run_js` 工具，并使用以下确切参数：
    - script name: index.html
    - data: 包含以下字段的 JSON 字符串：
      - text: String. 要计算的文本。
    ```
*   **编写 index.html**：
    在 `scripts/index.html` 中实现逻辑并返回结果（支持返回文本、图片 Base64 或渲染用的 Webview URL）。
    ```html
    <!DOCTYPE html>
    <html lang="en">
    <body>
        <script>
            window['ai_edge_gallery_get_result'] = async (data) => {
                try {
                    const jsonData = JSON.parse(data);
                    // 您的处理逻辑
                    const processedData = jsonData.text + " 处理完毕!";
                    return JSON.stringify({ result: processedData });
                } catch (e) {
                    return JSON.stringify({ error: `Failed: ${e.message}` });
                }
            };
        </script>
    </body>
    </html>
    ```

### 3. Native App Intents (原生 Skills)
原生 Skills 可以让 LLM 触发 Android 设备的系统级操作（如发送邮件、短信）或自定义的 App 操作。它依赖于调用 `run_intent` 工具。

*   **SKILL.md 示例 (发送邮件)**：
    ```markdown
    ---
    name: send-email
    description: 发送电子邮件。
    ---
    # Send email
    ## Instructions
    调用 `run_intent` 工具，并使用以下确切参数：
    - intent: send_email
    - parameters: 包含以下字段的 JSON 字符串：
      - extra_email: 收件人邮箱. String.
      - extra_subject: 邮件主题. String.
      - extra_text: 邮件正文. String.
    ```

#### 自定义原生行为 (Advanced)
目前 Gallery App 默认支持像邮件和短信这样的意图 (Intent)。如果您需要完全自定义的 Android 行为（例如，拍照、设置闹钟或者在您的系统 UI 中做出特殊响应），您需要修改 Android 端的源码：

1.  **定义 Action Type**: 在 `Android/src/app/src/main/java/com/google/ai/edge/gallery/customtasks/mobileactions/Actions.kt` 中添加新的 `ActionType` 和类。
2.  **添加 Tool Definition**: 在 `MobileActionsTools.kt` 中使用 `@Tool` 和 `@ToolParam` 注解创建新函数。
3.  **实现具体逻辑**: 在 `MobileActionsViewModel.kt` 的 `performAction` 方法中处理您的具体逻辑。
4.  **重新编译 App**:
    ```shell
    cd gallery/Android/src/
    ./gradlew installDebug
    ```

通过上述方法，您可以从简单的 prompt 拓展，到前端 JS 交互，再到深度集成的 Android 原生功能，全面释放端侧大模型的威力！
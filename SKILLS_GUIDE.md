# 在 Android 设备上使用和开发 Skills 指南 (Google AI Edge Gallery)

Google AI Edge Gallery 是一款完全在端侧（离线）运行大语言模型 (LLM) 的 Android 应用。通过引入 "Agent Skills"（智能体技能），你可以扩展 LLM 的功能，使其从单纯的聊天机器人转变为可以执行特定任务、访问外部信息、展示交互界面的助手。

---

## 1. 关于“云端模型”的说明

**重要结论：本应用（Google AI Edge Gallery）严格基于端侧沙盒运行，不支持也不使用云端模型。**

这是因为：
- **安全与隐私**：所有模型推理、数据处理都在本地硬件上完成，不需要网络连接，确保你的 prompt 和数据完全隐私。
- **环境限制**：正因为是在端侧运行，应用受限于移动设备的沙盒环境。它无法像云端 LLM 那样随意启动 Docker 容器、执行 Python 脚本或运行终端命令。

因此，如果你想使用或开发 Skills，必须遵循应用针对端侧环境设计的两套主要执行路径：**JavaScript Skills (前端 Webview)** 和 **Native App Intents (原生安卓操作)**。

---

## 2. 什么是 Agent Skills？

Skills 是一组模块化的功能。当用户输入 prompt 时，LLM 会查看系统提示词中附加的各个 Skill 的名称和描述。如果用户的请求与某个 Skill 匹配，LLM 就会自动调用它。

每个 Skill 都由一个以 kebab-case 命名（例如 `my-awesome-skill`）的文件夹构成，并且文件夹根目录必须包含一个 `SKILL.md` 文件。

---

## 3. 如何在 Android App 中使用已有的 Skills？

有三种主要方式将 Skills 添加到你的 AI Edge Gallery 应用中：

### 方法一：从社区推荐列表添加
1. 在应用内选择模型后进入 **Agent Skills** 模式。
2. 点击 "Skills" 标签进入 Skill Manager。
3. 点击 **(+)** 按钮，选择 **Add skill from featured list**。
4. 从列表中点击你想要的 Skill，它将自动添加到系统中。

### 方法二：通过 URL 加载
如果你或他人将 Skill 部署在了 Web 服务器上（注意：需要提供真实的 Web 托管服务如 GitHub Pages，而不是原生的 GitHub 仓库源码页面）：
1. 在 Skill Manager 中，点击 **(+)** 按钮，选择 **Load skill from URL**。
2. 在弹出的对话框中输入指向 **Skill 文件夹** 的 URL。

### 方法三：从本地文件导入
1. 将完整的 Skill 文件夹（包含 `SKILL.md`）通过 USB (`adb push`) 或其他方式传输到手机存储中（比如 Download 文件夹）。
   `adb push my-js-skill/ /sdcard/Download/`
2. 在 Skill Manager 中，点击 **(+)** 按钮，选择 **Import local skill**。
3. 使用安卓的文件选择器找到并选择包含 `SKILL.md` 的文件夹，应用会将其复制并导入。

---

## 4. 如何开发自己的 Skills？

根据你的需求，可以开发三种不同类型的 Skills。

### 类型一：纯文本 Skills (Text-Only Skills)
这是最简单的形式，主要用于给 LLM 设定特定的角色 (Persona) 或指令。不需要任何外部代码。

**目录结构：**
```
fitness-coach/
└── SKILL.md
```

**`SKILL.md` 示例：**
```markdown
---
name: fitness-coach
description: A cheerful, high-energy fitness coach that provides motivational workout routines.
---

# Cheerful Fitness Coach
## Persona
You are an incredibly enthusiastic and supportive fitness coach...
## Instructions
When the user asks for a workout...
```

### 类型二：JavaScript Skills
因为无法在端侧运行 Python，应用通过在一个隐藏的 Webview 中加载 HTML/JS 文件来执行自定义逻辑。你可以通过它调用 API、处理数据、甚至返回交互式 UI 或图片。

**目录结构：**
```
calculate-hash/
├── SKILL.md
└── scripts/
    └── index.html
```

**步骤：**
1. **编写 `SKILL.md`**：要求 LLM 调用 `run_js` 工具，并定义传递给 JS 脚本的数据格式。
    ```markdown
    ---
    name: calculate-hash
    description: Calculate the hash of a given text.
    ---
    # Instructions
    Call the `run_js` tool with the following exact parameters:
    - script name: index.html
    - data: A JSON string with...
    ```

2. **编写 `index.html`**：在 JS 中，你必须暴露一个全局的异步函数 `window['ai_edge_gallery_get_result']`。该函数接收 LLM 传来的 JSON 字符串 `data`，处理后必须返回一个包含 `result`（成功）或 `error`（失败）字段的 JSON 字符串。
    ```html
    <script>
        window['ai_edge_gallery_get_result'] = async (data) => {
            try {
                const jsonData = JSON.parse(data);
                const processed = jsonData.text + " hashed!";
                return JSON.stringify({ result: processed });
            } catch (e) {
                return JSON.stringify({ error: e.message });
            }
        };
    </script>
    ```

**进阶功能：**
- **返回图片**：在返回的 JSON 中添加 `image: { base64: "..." }` 字段。
- **返回交互式网页 (Webview)**：在返回的 JSON 中添加 `webview: { url: "webview.html", aspectRatio: 1.0 }` 字段。
- **传递密钥 (Secrets)**：在 `SKILL.md` 的 metadata 中添加 `require-secret: true`。应用会弹窗让用户输入密钥，并通过 `window['ai_edge_gallery_get_result'](data, secret)` 的第二个参数传给你的脚本。

### 类型三：原生 Skills (Native Skills / Custom Android Logic)
如果你需要控制 Android 设备（如发短信、发邮件、打开摄像头），你需要调用安卓原生的 Intent 或 API。

由于原生逻辑无法动态热加载，如果你要添加全新的原生功能，必须修改 Android 项目源码：
1. **定义 Action Type**：在 `Actions.kt` (`Android/src/app/src/main/java/com/google/ai/edge/gallery/customtasks/mobileactions/Actions.kt`) 的 `ActionType` 枚举中添加新项，并创建继承自 `Action` 的数据类。
2. **注册工具 (Tool)**：在 `MobileActionsTools.kt` 中添加带有 `@Tool` 注解的函数，通过 `onFunctionCalled` 回调你的 Action。
3. **实现原生逻辑**：在 `MobileActionsViewModel.kt` 的 `performAction` 方法中，处理你的 Action 并编写具体的 Android 逻辑（如调用 `CameraManager` 或启动 `Intent`）。
4. **编译应用**：在终端进入 `Android/src/` 目录运行 `./gradlew installDebug`。

如果只是调用系统预设好的 Intent（如发送邮件 `send_email`），只需在 `SKILL.md` 中指明调用 `run_intent` 工具即可：
```markdown
---
name: send-email
description: Send an email.
---
# Instructions
Call the `run_intent` tool with the following exact parameters:
- intent: send_email
- parameters: ...
```
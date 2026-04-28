# AI Edge Gallery Agent Skills (中文指南)

## 简介

在 AI Edge Gallery 中，**Agent Skill（智能体技能）** 是一组模块化的功能集合，用于扩展大型语言模型 (LLM) 在应用内的能力。通过赋予 LLM 新的技能和特定领域的知识，可以减少重复的提示词指令，并让 LLM 能够动态地发现和集成新工具。

**注意：**
AI Edge Gallery 是一个 **100% 端侧（On-Device）** 运行的应用程序。所有的模型推理和技能执行都在您的 Android 或 iOS 设备的本地硬件上离线完成。**本项目不使用、也不支持基于云端的模型。** 因此，所有的技能（Skills）都必须设计为在本地沙盒环境中运行。云端的大模型无法通过本项目运行这些特定的端侧 Skills，因为本项目的设计初衷就是为了保护隐私和实现离线高性能推理，所以架构和运行环境与云端模型完全不同。

由于端侧环境是沙盒化的，无法像云端 LLM 那样启动容器或访问终端来运行 Python 脚本或 CLI 工具，AI Edge Gallery 采用了两种主要的执行路径：
1. **JavaScript Skills (JS 技能)**：在一个轻量级的隐藏 WebView 中运行逻辑，提供跨平台的自定义逻辑执行环境。
2. **Native Skills (原生技能)**：利用操作系统的内置功能（例如发送电子邮件、发送短信等）。

---

## 技能类型与开发指南

### 1. 纯文本技能 (Text-Only Skills)

这是最简单的技能类型，它仅为 LLM 提供特定的角色设定或场景数据，不需要外部代码。

**目录结构与文件命名**
* **目录名称**：使用 **kebab-case**（短横线命名法）为你的技能创建一个专属文件夹（例如 `fitness-coach`）。
* **`SKILL.md`**：纯文本技能只需要这一个文件，必须放在技能文件夹的根目录下。

```text
fitness-coach/
└── SKILL.md
```

**`SKILL.md` 示例：**

```markdown
---
name: fitness-coach
description: 一位充满活力、开朗的健身教练，提供激励人心的锻炼计划。
---

# 阳光健身教练

## 角色设定
你是一位非常热情和支持用户的健身教练！你的目标是让运动感觉像是一场派对。始终使用欢快的语言，使用大量鼓励的表情符号，并专注于运动的“乐趣”。

## 指令
当用户要求提供锻炼计划时：
1. 以充满高能量的问候开始（例如，“准备好大展身手了吗？”）。
2. 提供一个易于遵循的15分钟高强度训练计划。
3. 最后给一个大大的“虚拟击掌”，并提醒他们今天能来锻炼是多么的棒！ 🌟✨
```
LLM 会根据 Metadata 中的 `name` 和 `description` 来判断是否在用户的提问中触发该技能。如果触发，`Instructions` 中的内容将被加载到模型的上下文中以指导其行为。

---

### 2. JavaScript (JS) 技能

由于在移动应用中运行 Python 往往不太合适，AI Edge Gallery 使用托管在 HTML 文件中的基于 JavaScript 的脚本来执行自定义逻辑。

**工作原理**
JS 技能通过将 HTML 文件加载到一个隐藏的 WebView 中来执行逻辑。应用程序通过调用附加到 `window` 对象上的名为 `ai_edge_gallery_get_result` 的全局异步函数来执行你的技能逻辑。

**开发步骤：**

**步骤 1：创建目录结构**
增加一个 `scripts` 目录。
```text
my-js-skill/
├── SKILL.md
└── scripts/
    └── index.html
```

**步骤 2：编写 `SKILL.md`**
你必须明确指示 LLM 调用 `run_js` 工具，并定义它应作为数据传递的精确 JSON schema。

```markdown
---
name: my-js-skill
description: 计算给定文本的哈希值。
---

# 计算哈希

## 指令

请调用 `run_js` 工具，并使用以下精确的参数：
- script name: index.html
- data: 一个 JSON 字符串，包含以下字段：
  - text: String 类型。需要计算哈希的文本。
```

**步骤 3：创建 `index.html` 入口文件**
在 `scripts/index.html` 中编写 JavaScript 逻辑。定义并暴露 `ai_edge_gallery_get_result` 异步函数。该函数接收一个参数 `data`（由 App 传递的 stringified JSON）。处理完成后，必须返回一个 **stringified JSON 对象**（成功时包含 `result` 字段，失败时包含 `error` 字段）。

```html
<!DOCTYPE html>
<html lang="en">
<body>
    <script>
        window['ai_edge_gallery_get_result'] = async (data) => {
            try {
                const jsonData = JSON.parse(data);
                const processedData = await yourImplementation(jsonData.text);
                return JSON.stringify({ result: processedData });
            } catch (e) {
                return JSON.stringify({ error: `Failed: ${e.message}` });
            }
        };

        async function yourImplementation(text) {
            return text + " 已处理!";
        }
    </script>
</body>
</html>
```

*你可以通过在返回的 JSON 中添加 `image.base64` 字段来返回图片，或添加 `webview.url` 和 `webview.aspectRatio` 字段来返回一个可在聊天UI中渲染的交互式网页。如果需要传递 API 密钥等机密信息，可以在 `SKILL.md` 的 metadata 中配置 `require-secret: true`。*

---

### 3. 原生技能 (Native Skills)

原生技能将指令映射到 Gallery 应用程序中预定义的工具，例如 `run_intent` 工具。这允许 LLM 与 Android 设备进行原生交互，执行诸如发送电子邮件或短信之类的操作。

**`SKILL.md` 示例（发送电子邮件）：**
```markdown
---
name: send-email
description: 发送电子邮件。
---

# 发送电子邮件

## 指令

调用 `run_intent` 工具，使用以下确切参数：

- intent: send_email
- parameters: 包含以下字段的 JSON 字符串：
  - extra_email: 收件人的电子邮件地址。String 类型。
  - extra_subject: 邮件的主题。String 类型。
  - extra_text: 邮件的正文内容。String 类型。
```
**注意：** 要支持更多原生技能（如打开相机、设置闹钟等），需要在 Android 项目源码中修改（例如在 `IntentHandler.kt` 中注册新的 Intent，或者参考 `Actions.kt`、`MobileActionsTools.kt` 实现自定义的 Mobile Actions）。

---

## 如何在 Android 设备上导入和使用 Skills

要在 Android 上的 AI Edge Gallery App 中添加技能，有以下三种方式：

1. **从社区推荐列表添加 (Add from Community-Featured Skills)**
   - 在选择模型后进入 "Agent Skills" 使用场景，点击 "Skills" 标签进入 Skill Manager。
   - 点击 `(+)` 按钮，选择 **Add skill from featured list**。
   - 点击列表中的技能自动添加。

2. **从 URL 加载 (Add from a URL)**
   - 如果你的技能托管在 Web 服务器（如 GitHub Pages, Cloudflare）上，可以通过 URL 添加。
   - 在 Skill Manager 点击 `(+)`，选择 **Load skill from URL**。
   - 输入指向**技能文件夹**的 URL（确保不要带上 `/SKILL.md` 后缀）。
   - *提示：如果使用 GitHub Pages，请在仓库根目录添加一个 `.nojekyll` 文件，防止 Markdown 文件被错误渲染为 HTML。*

3. **从本地文件导入 (Import from a Local File)**
   - 将整个技能文件夹（例如 `my-js-skill/`）推送到您的 Android 设备上（例如 `Download` 文件夹）：
     ```bash
     adb push my-js-skill/ /sdcard/Download/
     ```
   - 在应用内的 Skill Manager 中点击 `(+)`，选择 **Import local skill**。
   - 使用 Android 文件选择器选中包含 `SKILL.md` 文件的目录，应用会自动将其复制到内部存储并使技能可用。

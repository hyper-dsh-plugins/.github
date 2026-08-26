<p align="center">
  <img src="https://raw.githubusercontent.com/hyper-dsh-plugins/.github/main/profile/assets/hyper-dsh-plugins-banner.png" width="960" alt="Hyper DSH Plugins — Open Eyes and Open File">
</p>

<h1 align="center">Hyper DSH Plugins</h1>

<p align="center">
  <strong>Independent plugins that extend what DeepSeek Harness can see, read, and work with.</strong><br>
  <strong>让 DeepSeek Harness 看见图片、读取文件，并在完整上下文中处理它们。</strong>
</p>

Hyper DSH Plugins develops open-source extensions for DeepSeek Harness. The current collection focuses on two everyday inputs in agent work: images and files.

Hyper DSH Plugins 是面向 DeepSeek Harness 的开源插件集合。目前的两个项目聚焦 Agent 工作中最常见的两类输入：图片与文件。

## Projects · 项目

### [dsh-open-eyes](https://github.com/hyper-dsh-plugins/dsh-open-eyes) · Open Eyes · 开放视觉

Give a DeepSeek Harness conversation the vision model you choose.

让 DeepSeek Harness 对话使用你选择的视觉模型。

- **Configurable vision providers.** Create multiple provider schemes, choose the active model, and manage them through the DSH plugin settings interface.
  <br>**可配置的视觉服务。** 创建多个 Provider 方案、选择当前模型，并通过 DSH 插件设置界面统一管理。
- **Three independent protocols.** Connect OpenAI Responses, OpenAI Chat Completions, or Anthropic Messages endpoints without tying the plugin to one vendor.
  <br>**三种独立协议。** 接入 OpenAI Responses、OpenAI Chat Completions 或 Anthropic Messages，不受单一服务商限制。
- **Task-aware visual analysis.** The conversation model writes a focused visual question for each image; optional preferences add analysis depth, focus areas, and user guidance.
  <br>**面向任务的图像分析。** 对话模型会针对每张图片提出具体问题；用户可进一步设置分析深度、关注重点与自定义说明。
- **Conversation-native delegation.** Visual evidence returns to the same conversation for the main model to interpret, including when the main model has no native image capability.
  <br>**融入原有对话的视觉委托。** 视觉结果回到同一个会话，由主模型继续理解和作答；主模型无需具备原生图片能力。

[GitHub repository](https://github.com/hyper-dsh-plugins/dsh-open-eyes) · [npm package](https://www.npmjs.com/package/dsh-open-eyes)

### [dsh-open-file](https://github.com/hyper-dsh-plugins/dsh-open-file) · Open File · 开放文件

Bring files into a DeepSeek Harness conversation and turn their contents into traceable working context.

把文件带入 DeepSeek Harness 对话，并将其中的内容转化为可追溯的工作上下文。

- **One attachment flow.** Add multiple files through the system picker, page-wide drag and drop, or clipboard paste, with draft progress and recovery controls.
  <br>**统一的附件流程。** 通过系统选择器、全页面拖放或剪贴板粘贴添加多个文件，并提供草稿进度与恢复操作。
- **Practical document coverage.** Read text, PDF, DOCX, PPTX, XLSX, bounded ZIP archives, common images, and metadata for regular files.
  <br>**覆盖常用文档。** 读取文本、PDF、DOCX、PPTX、XLSX、受资源边界保护的 ZIP、常见图片与普通文件元数据。
- **Four focused Agent tools.** Inspect file structure, read selected content, run local English and Simplified Chinese OCR, or render document pages to images.
  <br>**四个职责明确的 Agent 工具。** 检查文件结构、读取指定内容、执行本地中英文 OCR，或把文档页面渲染为图片。
- **Workspace-scoped and traceable.** Files and derived artifacts stay with the active session workspace; tool results retain source hashes, locators, cursors, and stable references.
  <br>**会话工作区隔离与结果可追溯。** 文件及派生产物保存在当前会话工作区，工具结果保留来源哈希、定位信息、游标与稳定引用。

[GitHub repository](https://github.com/hyper-dsh-plugins/dsh-open-file) · [npm package](https://www.npmjs.com/package/dsh-open-file)

## Shared engineering principles · 共同工程原则

- Integrate through DeepSeek Harness conversations, workspaces, attachments, credentials, tools, and native interface patterns.
  <br>沿用 DeepSeek Harness 的对话、工作区、附件、凭据、工具契约与原生界面模式。
- Keep credentials, uploaded content, provider output, and filesystem access within explicit trust boundaries.
  <br>为凭据、上传内容、Provider 输出与文件系统访问建立明确的信任边界。
- Preserve host behavior outside each plugin's declared scope and verify coexistence where plugins share an integration seam.
  <br>保持插件职责范围之外的宿主行为，并对共享接入点的插件组合进行兼容验证。
- Publish reproducible packages backed by contract tests, artifact inspection, and real installation-path checks.
  <br>通过契约测试、产物检查与真实安装链路验证，发布可复现的软件包。

## Maintainer · 维护者

Created and maintained by [Hyp6666](https://github.com/Hyp6666).

由 [Hyp6666](https://github.com/Hyp6666) 创建并维护。

These are independent community projects and are not affiliated with or endorsed by DeepSeek.

以上项目均为独立社区项目，与 DeepSeek 无隶属或官方背书关系。

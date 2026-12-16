# Oarloom

**Windows 桌面上的多模型 AI 工作台**

把一份会议材料变成可核对的汇报，或者把一个需求变成能实时预览的网页。你可以只用一个模型，也可以让主导模型拆分任务，指定其他模型执行，再决定采用哪些结果。

[使用指南](docs/guide.md) · [版本记录](CHANGELOG.md) · [反馈问题](https://github.com/li1225853161-collab/Oarloom/issues) · [查看发布](https://github.com/li1225853161-collab/Oarloom/releases)

> **当前为内测阶段，暂未提供公开安装包。** 此仓库用于产品介绍、使用说明和反馈。点击 Code → Download ZIP 只能下载这些资料。

![Oarloom 7.0 工作台，可从新对话选择模型、调度方式和工作目录](screenshots/workspace.png)

## 一份会议材料，三种交付方式

在「持续工作」里写下目标和验收条件。让一个模型提取事实，另一个核对数字，再由主导模型整理结论。开始前可以逐项修改指令、检查将发给每个模型的内容，并设置总预算。

| 确认分工和预算 | 整理会议文档 |
| --- | --- |
| [![审核步骤、依赖关系和预算](screenshots/plan.png)](screenshots/plan.png) | [![选择办公文档格式并检查内容](screenshots/office.png)](screenshots/office.png) |

把决议写进 Word，把任务和负责人整理成 Excel，或把提纲排成可编辑的 PowerPoint。导出前请核对数字、署名与排版。上图使用的是示例材料。

## 在项目里工作

- **改网页**　生成 HTML 时打开实时预览，对照页面和代码检查改动。
- **读项目**　选择工作目录，检索相关片段，确认提供给模型的上下文。
- **分阶段推进**　暂停任务，在本机恢复已保存的进度，检查每一步的结果。

## 开始前

适用于 Windows 10 / 11 x64，需 .NET Framework 4.8 和 Microsoft Edge WebView2 Runtime。请自行配置模型服务商的 API Key。调用可能计费，界面金额为估算值。

如需反馈，请提供系统版本、操作步骤和预期结果。这里的 Issue 公开可见，请先移除密钥、私人文件、完整日志及未脱敏截图。

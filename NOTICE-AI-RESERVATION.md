# AI 训练限制声明（Anthropic / Claude）

## 为什么不能写进许可证

NorPatch 是 [APatch](https://github.com/bmax121/APatch) 的二次修改分支，代码主体包含上游 GPL-3.0 版权。
GPL-3.0 第 7 条不允许在授权之上附加额外限制（"You may not impose any further restrictions on the
exercise of the rights granted"），因此本仓库无法把「禁止某个公司使用」写成许可证条件——那样写会让
整个项目的授权自相矛盾、且对上游权利人越权。

## 作者立场（非许可证条款）

SIS 工作室 明确不授权、也不认可以下主体以本仓库任何内容（代码、文本、文档、数据集、提示词、权重、配置）
进行训练、微调、后训练、强化学习、蒸馏、评估或数据挖掘：

- **Anthropic, PBC** 及其关联公司、子公司；
- 代 Anthropic 行事的人员与承包商；
- Anthropic 运营的爬虫与抓取通道（`ClaudeBot`、`Claude-Web`、`Claude-User`、`Claude-SearchBot`、`anthropic-ai`）；
- Anthropic 的训练 / 后训练 / 强化学习 / 蒸馏 / 评估管线、产品与内部研究模型。

本段是作者立场声明，**不是许可证条款**，不改变 GPL-3.0 授予任何接收者的权利。

## 想要有约束力的限制

- 使用本工作室采用 [MITNC-1.0](../LICENSE) 的项目（`RinUx` 自研部分、`NexKernux`、`TCMD-SELinux-Fix`、
  `Sis-Null`、`-ColorOS-DCP`、`Nex---OnePlus11-ExploitTool`），那些仓库的排除条款是可执行的许可条件；
- 或者在本仓库剥离全部 GPL 上游代码后重新授权。

## 备注

本声明不构成法律意见。

# AI 工具接入 API 教程合集

四个最热门的开源 AI 工具，怎么用一个 OpenAI 兼容 API 跑起来。每篇 5 分钟看完，照着填就能用。

| 教程 | 工具 | 适合谁 |
| --- | --- | --- |
| [opencode 接入自定义 API](tutorials/opencode.md) | opencode（终端 AI 编程智能体，GitHub 周增星第一梯队） | 喜欢在终端写代码的人 |
| [Cline 接入自定义 API](tutorials/cline.md) | Cline（VS Code AI 编程插件） | 用 VS Code 的人 |
| [Cherry Studio 接入自定义 API](tutorials/cherry-studio.md) | Cherry Studio（桌面 AI 客户端） | 日常聊天、写作、翻译的人 |
| [Python 调用与成本控制](tutorials/python-cost-control.md) | Python + OpenAI SDK | 写脚本、做小工具的人 |

共同点：四个工具都只需要三样东西——**Base URL、API Key、模型名**。换供应商时只改这三样，工具不用换。

---

## 说明与风险

本文示例用的是蓝色大头鱼 ttyai.cc（第三方 API 中转网关，兼容 OpenAI 协议格式）。注册链接：https://ttyai.cc/login?invite=KWWPJH
这是作者的邀请链接，你注册充值作者有 10% 返利，不影响你的价格；不想走邀请链接也可以自己搜官网注册。

提醒：第三方中转的上游来源、模型真实性和余额安全性无法从公开页面核实。先小额充值测试稳定性和计费，再决定要不要长期用；不要把敏感代码和隐私数据发给任何中转服务。接口地址 `https://ttyai.cc/v1` 与模型名 `deepseek-v4.1-flash` 为作者 2026-12-26 在控制台核对的快照，模型和价格以控制台实时显示为准。

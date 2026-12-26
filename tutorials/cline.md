# Cline 接入自定义 API 教程（5 分钟）

Cline 是 VS Code 里最热门的开源 AI 编程插件，能读代码库、改文件、跑命令（每步经你批准）。它支持接入任意 OpenAI 兼容 API，不用买订阅。

## 第一步：装插件

VS Code 扩展市场搜 `Cline` 安装，左侧边栏会出现 Cline 图标。

## 第二步：选对供应商类型

点 Cline 面板右上角齿轮进设置，**API Provider 选 `OpenAI Compatible`**。

注意：不要选普通的 `OpenAI`，那个写死了官方地址，改不了 Base URL。

## 第三步：填三样东西

| 字段 | 填什么 |
| --- | --- |
| Base URL | `https://ttyai.cc/v1`（必须带 `/v1`，后面不要再加 `/chat/completions`，Cline 会自己拼） |
| API Key | 你在供应商控制台创建的 Key |
| Model ID | `deepseek-v4.1-flash`（以控制台模型列表为准，逐字复制） |

## 第四步：测试

回到聊天框，Plan 模式问一句「这个项目是做什么的」，能正常读文件回答就是通了。确认没问题再切 Act 模式让它改代码。

## 选模型的一个提醒

Cline 是智能体，需要模型支持**工具调用（tool calling）**。选模型时在供应商控制台确认该模型支持工具调用，不支持的模型会聊着聊着卡住或报错。上下文窗口在 Model Configuration 里按模型实际值填，填太小会频繁截断。

## 常见问题

- **404**：Base URL 多写了 `/chat/completions`，或漏了 `/v1`。
- **401**：Key 复制时带了空格，或 Key 已被停用。
- **模型列表刷不出来**：先确认 Key 和 Base URL 填对，Cline 会用这两个去拉 `/models` 列表。

---

## 说明与风险

本文示例用的是蓝色大头鱼 ttyai.cc（第三方 API 中转网关，兼容 OpenAI 协议格式）。注册链接：https://ttyai.cc/login?invite=KWWPJH
这是作者的邀请链接，你注册充值作者有 10% 返利，不影响你的价格；不想走邀请链接也可以自己搜官网注册。

提醒：第三方中转的上游来源、模型真实性和余额安全性无法从公开页面核实。先小额充值测试稳定性和计费，再决定要不要长期用；不要把敏感代码和隐私数据发给任何中转服务。接口地址 `https://ttyai.cc/v1` 与模型名 `deepseek-v4.1-flash` 为作者 2026-12-26 在控制台核对的快照，模型和价格以控制台实时显示为准。

# opencode 接入自定义 API 教程（5 分钟）

opencode 是目前 GitHub 上最火的开源终端 AI 编程智能体。它不绑定任何一家模型，支持接入任意 OpenAI 兼容 API。

## 你需要准备

- 已安装 opencode（`opencode --version` 能输出版本号）
- 一个 API Key（下文示例用 ttyai.cc，换成任何 OpenAI 兼容服务都一样）

## 第一步：把 Key 放进环境变量

不要把 Key 直接写进配置文件，配置文件容易被提交到 Git 泄露。

```bash
export TTYAI_API_KEY="你的Key"
```

Windows PowerShell：

```powershell
$env:TTYAI_API_KEY="你的Key"
```

## 第二步：写配置文件

在项目根目录建 `opencode.json`（只对这个项目生效），或放 `~/.config/opencode/opencode.json`（全局生效）。

opencode 1.x 格式：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ttyai": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "ttyai",
      "options": {
        "baseURL": "https://ttyai.cc/v1",
        "apiKey": "{env:TTYAI_API_KEY}"
      },
      "models": {
        "deepseek-v4.1-flash": { "name": "DeepSeek V4.1 Flash" }
      }
    }
  }
}
```

opencode 2.x 把字段改了名：`provider` 变 `providers`、`npm` 变 `package`（值 `@opencode/ai/providers/openai-compatible`）、`options` 变 `settings`。先跑 `opencode --version` 看自己是几代，再选对应格式。2.x 仍兼容 1.x 写法，旧文件能跑就不用改。

## 第三步：选模型开聊

启动 `opencode`，输入 `/models`，选 `ttyai/deepseek-v4.1-flash`，发一句话测试。

## 常见问题

- **401**：Key 没填对，或环境变量没在启动 opencode 的那个终端里设置。关掉终端重开再试。
- **404 / model not found**：模型名写错。以供应商控制台模型列表里的 ID 为准，逐字复制。
- **想换模型**：在 `models` 里加一行新模型 ID，重启后 `/models` 里就能选。改模型名就能切换，不用换 Key。

---

## 说明与风险

本文示例用的是蓝色大头鱼 ttyai.cc（第三方 API 中转网关，兼容 OpenAI 协议格式）。注册链接：https://ttyai.cc/login?invite=KWWPJH
这是作者的邀请链接，你注册充值作者有 10% 返利，不影响你的价格；不想走邀请链接也可以自己搜官网注册。

提醒：第三方中转的上游来源、模型真实性和余额安全性无法从公开页面核实。先小额充值测试稳定性和计费，再决定要不要长期用；不要把敏感代码和隐私数据发给任何中转服务。接口地址 `https://ttyai.cc/v1` 与模型名 `deepseek-v4.1-flash` 为作者 2026-12-26 在控制台核对的快照，模型和价格以控制台实时显示为准。

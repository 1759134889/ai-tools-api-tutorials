# Python 调用大模型 API + 成本控制（新手向）

写脚本调大模型，最怕两件事：Key 泄露、账单失控。这篇用最简单的方法把两件事都管住。

## 第一步：Key 只放环境变量

```bash
export TTYAI_API_KEY="你的Key"
```

代码里永远不出现 Key 原文，脚本发到 GitHub 也不怕。

## 第二步：最小调用

```bash
pip install openai
```

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://ttyai.cc/v1",
    api_key=os.environ["TTYAI_API_KEY"],
)

resp = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "用一句话介绍你自己"}],
)
print(resp.choices[0].message.content)
print("本次用量:", resp.usage)
```

`base_url` 换成任何 OpenAI 兼容服务的地址，代码不用改——这就是兼容协议的好处。

## 第三步：三条省钱规矩

1. **先查模型列表再写死模型名**：`client.models.list()` 能看到当前 Key 可用的全部模型 ID，避免写错名报错，也能挑便宜的用。
2. **每次打印 usage**：`resp.usage` 里有输入/输出 token 数。跑批量任务前先小批量试 10 条，估算总成本再放量。
3. **给 Key 设额度上限**：在供应商控制台给每个 Key 单独设消费上限和过期时间，脚本跑飞也只烧掉上限那点钱。

## 常见问题

- **401**：环境变量没设，或 Key 已停用。
- **404**：`base_url` 漏了 `/v1`，或模型名不存在（先用 `models.list()` 核对）。
- **超时**：加 `timeout=60` 参数，批量任务加重试时注意别重复扣费——先确认上一次请求到底成没成。

---

## 说明与风险

本文示例用的是蓝色大头鱼 ttyai.cc（第三方 API 中转网关，兼容 OpenAI 协议格式）。注册链接：https://ttyai.cc/login?invite=KWWPJH
这是作者的邀请链接，你注册充值作者有 10% 返利，不影响你的价格；不想走邀请链接也可以自己搜官网注册。

提醒：第三方中转的上游来源、模型真实性和余额安全性无法从公开页面核实。先小额充值测试稳定性和计费，再决定要不要长期用；不要把敏感代码和隐私数据发给任何中转服务。接口地址 `https://ttyai.cc/v1` 与模型名 `deepseek-v4.1-flash` 为作者 2026-12-26 在控制台核对的快照，模型和价格以控制台实时显示为准。

# Claude Code 配置

`settings.json` 是 Claude Code 的用户级配置源，部署到 `~/.claude/settings.json`。

## 部署

```sh
mkdir -p ~/.claude
cp claude/settings.json ~/.claude/settings.json
```

会**覆盖**目标机器上已有的 `~/.claude/settings.json`。如果那里原本配了别的网关，先备份。

## 密钥

`settings.json` 里不含密钥，依赖 shell 导出的环境变量：

```sh
export HUOSHAN_API_KEY='sk-...'
export ANTHROPIC_AUTH_TOKEN="$HUOSHAN_API_KEY"
```

为什么不能写在配置文件里（均已实测）：

- `settings.json` 的 `env` 值**不做 shell 展开**，写 `"${HUOSHAN_API_KEY}"` 会把该字符串原样当 token 发出去 → 401。
- `apiKeyHelper` 能读环境变量，但它的返回值只以 `x-api-key` 头发送，本网关拒绝该头（401 `Consumer authentication failed`）。

## 端点

- Base URL：`https://st8tp3ajl0df3n8b8l8qu.apigateway-cn-beijing.volceapi.com/compatible`
  Claude Code 会自动追加 `/v1/messages`。
- 鉴权：只接受 `Authorization: Bearer`（`ANTHROPIC_AUTH_TOKEN`）。

## 模型映射

三个别名均已端到端验证（真实 `claude -p` 调用）：

| 别名 | 模型 ID | 用途 |
| --- | --- | --- |
| `sonnet`（默认） | `volcengine/deepseek-v4.1-flash` | 日常编码 |
| `opus` | `zhipu/glm-5.4` | Plan Mode / 复杂任务 |
| `haiku` | `qwen3.8-flash` | 后台小任务 |

Anthropic 端点（`/compatible`）的模型目录和 OpenAI 端点（`/v1/models`）**不一致**。`/v1/models` 里的 `dashscope/*`、`baidu/*`、`tencent/*`、`kimi-k3`、`MiniMax-M3.1-Flash`、`volcengine/glm-5.3` 在 Anthropic 端点会报 `model_not_found`。实测可用：

```text
volcengine/deepseek-v4.1-flash   deepseek-v4-flash   deepseek-v4-pro
doubao-seed-2.1-pro              hy3   hy4   hy4-flash
glm-5.2   glm-5.3-flash   zhipu/glm-5.3   zhipu/glm-5.4
kimi-k2.7-code   moonshot/kimi-k3.1-pro   MiniMax-M3
qwen3.7-max   qwen3.7-plus   qwen3.8-flash   qwen3.8-max   qwen4-max
```

加模型前先探一遍：

```sh
curl -s "$ANTHROPIC_BASE_URL/v1/messages" \
  -H "Authorization: Bearer $HUOSHAN_API_KEY" \
  -H 'anthropic-version: 2023-06-01' -H 'content-type: application/json' \
  -d '{"model":"<模型ID>","max_tokens":8,"messages":[{"role":"user","content":"hi"}]}'
```

## 验证

```sh
CLAUDE_CONFIG_DIR=/tmp/cc-test ANTHROPIC_AUTH_TOKEN="$HUOSHAN_API_KEY" \
  claude -p "Reply with exactly: PONG" --settings ~/.claude/settings.json --model sonnet
```

`CLAUDE_CONFIG_DIR` 指到一个空目录，可避免本机已有的 user settings 干扰测试。

Claude Code 会提示不认识这些模型并按 1M 上下文处理；若实际窗口更小，可在 `env` 里加 `"CLAUDE_CODE_MAX_CONTEXT_TOKENS": "<实际窗口>"`。
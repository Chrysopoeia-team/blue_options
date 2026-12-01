# OpenCode 配置

`opencode.jsonc` 是 OpenCode 的全局配置源，部署到 `~/.config/opencode/opencode.jsonc`。

仓库内的 `opencode/` 目录不会被 OpenCode 自动加载（只有 `opencode.jsonc` 或 `.opencode/opencode.jsonc` 才会被发现在当前目录及祖先目录），它纯粹是部署用的源文件。

## 部署

```sh
mkdir -p ~/.config/opencode
cp opencode/opencode.jsonc ~/.config/opencode/opencode.jsonc
```

## 密钥

```sh
export HUOSHAN_API_KEY='sk-...'
```

配置里通过 `"apiKey": "{env:HUOSHAN_API_KEY}"` 引用，文件本身不含密钥，可以安全提交。

## 内容说明

- **provider**：`火山AI网关`，走 OpenAI 兼容协议，`baseURL` 为
  `https://st8tp3ajl0df3n8b8l8qu.apigateway-cn-beijing.volceapi.com/v1`
- **默认模型**：`火山AI网关/dashscope/deepseek-v4.1-flash`
- **模型列表**：同一个网关的不同上游路由，命名规则是 `<上游>/<模型>`，裸名表示网关默认路由。目前收录：

  ```text
  裸名（网关默认路由）
    deepseek-v4-flash  deepseek-v4-pro  glm-5.2  glm-5.3  glm-5.3-flash
    hy3  hy4  hy4-flash  kimi-k2.7-code  kimi-k3  MiniMax-M3  MiniMax-M3.1-Flash
    qwen3.7-plus  qwen3.7-max  qwen3.8-flash  qwen3.8-max  qwen4-max  doubao-seed-2.1-pro

  带上游前缀
    <上游>/deepseek-v4.1-flash   dashscope/ baidu/ tencent/ volcengine/
    <上游>/glm-5.3                dashscope/ volcengine/ baidu/ tencent/ zhipu/
    zhipu/glm-5.4
    <上游>/kimi-k3.1-pro          moonshot/ baidu/ dashscope/
    tencent/kimi-k3
  ```

- **不含插件配置**：原配置里的 `superpowers`、`opencode-model-router`、`./tui-plugins/sesh-panel` 已移除。新机器如需插件，自行在 `plugins` 数组里添加；注意本地路径插件必须随仓库一起带过去，否则会被静默跳过。

## 查看网关真实可用模型

```sh
curl -s 'https://st8tp3ajl0df3n8b8l8qu.apigateway-cn-beijing.volceapi.com/v1/models' \
  -H "Authorization: Bearer $HUOSHAN_API_KEY" |
  node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>JSON.parse(s).data.forEach(m=>console.log(m.id,m.name||"")))'
```

注意 `/v1`（OpenAI 协议）和 `/compatible`（Anthropic 协议，见 `claude/`）的模型目录**不完全一致**，查到的 ID 不能直接跨协议套用。

## 验证

```sh
curl -s 'https://st8tp3ajl0df3n8b8l8qu.apigateway-cn-beijing.volceapi.com/v1/chat/completions' \
  -H "Authorization: Bearer $HUOSHAN_API_KEY" -H 'content-type: application/json' \
  -d '{"model":"deepseek-v4-flash","max_tokens":16,"messages":[{"role":"user","content":"hi"}]}'
```

返回 200 且带 `choices` 即网关与密钥正常。
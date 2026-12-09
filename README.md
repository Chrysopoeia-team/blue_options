# blue_options

各类 CLI / 开发工具的配置文件集合，用于在新机器上快速恢复环境。

原则：**只放配置，不放密钥**；插件、skills 等体积大或与机器绑定的内容不进仓库。

## 目录

```text
.
├── opencode/
│   ├── README.md
│   └── opencode.jsonc      # 部署到 ~/.config/opencode/opencode.jsonc
├── claude/
│   ├── README.md
│   └── settings.json       # 部署到 ~/.claude/settings.json
└── clang-format/
    ├── README.md
    └── .clang-format       # 拷贝到各项目根目录（随项目走）
```

## 部署速查

| 程序 | 源文件 | 目标位置 | 详细说明 |
| --- | --- | --- | --- |
| OpenCode | `opencode/opencode.jsonc` | `~/.config/opencode/opencode.jsonc` | [opencode/README.md](opencode/README.md) |
| Claude Code | `claude/settings.json` | `~/.claude/settings.json` | [claude/README.md](claude/README.md) |
| clang-format | `clang-format/.clang-format` | 各项目根目录 `.clang-format` | [clang-format/README.md](clang-format/README.md) |

```sh
mkdir -p ~/.config/opencode ~/.claude
cp opencode/opencode.jsonc ~/.config/opencode/opencode.jsonc
cp claude/settings.json    ~/.claude/settings.json

# clang-format 随项目走，拷到项目目录而不是家目录
cp clang-format/.clang-format <项目根目录>/.clang-format
```

## 密钥

所有配置共用一把网关密钥 `HUOSHAN_API_KEY`，只放在环境变量里，写进 `~/.zshrc` / `~/.bashrc`：

```sh
export HUOSHAN_API_KEY='sk-...'
export ANTHROPIC_AUTH_TOKEN="$HUOSHAN_API_KEY"   # 仅 Claude Code 需要
```

- OpenCode：配置中 `"apiKey": "{env:HUOSHAN_API_KEY}"`
- Claude Code：`settings.json` 的 `env` 不做变量展开，必须由 shell 导出真实的 `ANTHROPIC_AUTH_TOKEN`

## 注意

- 两个程序连的是同一个网关，但协议不同：OpenCode 走 `/v1`（OpenAI 兼容），Claude Code 走 `/compatible`（Anthropic 协议），**模型 ID 目录不完全一致**，加模型前各自验证。
- 部署 Claude Code 时会**覆盖**已有的 `~/.claude/settings.json`；机器上若有别的网关配置（如 `api.deepseek.com`），它作为 user settings 会压过 shell 环境变量，导致莫名 401。
# 各AI开发工具接入NewAPI

### 在VSCode中使用Continue + New API -> DeepSeek
Continue -> 齿轮⚙️图标 -> Models -> 添加+图标 -> 会显示“Add Chat model”,在最底部有 ‘This will update your config file’, 这里的config file是可以点击的 -> config file -> 会打开 config.yaml配置文件. 将下面的内容配置到 这个文件中:

config.yaml配置文件:

```
# name: Main Config
# version: 1.0.0
# schema: v1
# models: []

name: NEWAPI DeepSeek Config
version: 1.0.0
schema: v1

models:
  - name: DeepSeek Flash via New API
    provider: openai
    model: deepseek-flash
    apiBase: https://xxxxxx.com/v1
    apiKey: sk-mY9......BDmu

    roles:
      - chat
      - edit
      - apply

    defaultCompletionOptions:
      temperature: 0.2
      maxTokens: 4096
```

### 在Claude Code中使用 + New API -> DeepSeek

编辑 Claude Code 中的配置文件 `~/.claude/settings.json`:

* OpenRouter平台:

```
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_AUTH_TOKEN": "sk-or-v1-9df24......0ddf",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek/deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "xiaomi/mimo-v2.5",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek/deepseek-v4-flash-0731"
  },
  "permissions": {
    "allow": [],
    "deny": []
  },
  "theme": "auto"
}
```

* 自建平台:

```
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://xxxxxx.com",
    "ANTHROPIC_AUTH_TOKEN": "sk-mY9......BDmu",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-flash",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-flash",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash"
  },
  "permissions": {
    "allow": [],
    "deny": []
  },
  "theme": "auto"
}
```

### OpenCode接入 + New API -> DeepSeek

Manage Models -> Connect Provider -> Custom OpenAI-compatible provider


需要配置的信息:

* Provider ID: 只能是小写子母,数字等
* Base URL : 如 https://xxxxxx.com/v1
* API Key : 如 sk-mY9******BDmu
* Modes的model id,这里的model id由New API创建并指定


